# Day 31: Keep Your AI App Reliable When Providers Fail

This guide explains Day 31 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Your FastAPI app, database, Redis, and Kubernetes Pods might all be healthy while the outside AI provider is slow or unavailable.

If your app waits too long or retries too many times, the provider problem can spread and overload your own app. This is called a **cascading failure**.

The goal is not to make outside services perfect. The goal is to stop their problems from taking down the whole platform.

Today you will learn:

- timeouts;
- limited retries;
- exponential backoff and jitter;
- circuit breakers;
- concurrency limits;
- fallbacks;
- tests and monitoring for provider failures.

## 1. Five reliability tools

### Timeout

A timeout is the maximum time your app will wait for another service.

Useful timeout types include:

- **Connection timeout:** time allowed to connect;
- **Request timeout:** maximum time for the complete operation;
- **Read timeout:** maximum time waiting for response data.

Choose timeouts based on how long your users can wait and the kind of response you expect.

### Retry

A retry tries an operation again after it fails.

Some errors may be temporary:

| Error | Usually retry? | Why |
|---|---|---|
| Network connection error | Yes, with a limit | Connection may recover |
| Timeout | Yes, with a limit | Service may be slow temporarily |
| HTTP 429 | Carefully | Respect `Retry-After` |
| HTTP 500, 502, 503, 504 | Often, with a limit | Provider or gateway may recover |
| HTTP 400 | No | Request is usually invalid |
| HTTP 401 or 403 | No | Credentials or permission problem |

Never retry forever. Do not retry the same operation independently at several software layers, because retries can multiply.

### Exponential backoff

Wait longer between attempts:

```text
First retry:  about 1 second
Second retry: about 2 seconds
Third retry:  about 4 seconds
```

The delay usually grows like this:

```text
delay = min(maximum delay, base delay x 2^attempt)
```

### Jitter

Jitter adds a random amount to retry delays.

If 1,000 requests all retry at exactly the same moment, they may overload the provider again. Random delays spread out the retries.

```python
import random

delay = random.uniform(0, calculated_delay)
```

### Circuit breaker

A circuit breaker temporarily blocks calls to a failing service.

```text
CLOSED      Normal calls are allowed
    |
    | too many counted failures
    v
OPEN        Calls are blocked temporarily
    |
    | wait for the recovery period
    v
HALF-OPEN   Allow a limited test call
   / \
works  fails
  |     |
CLOSED OPEN again
```

The breaker gives a failing provider time to recover and protects your own resources.

## 2. Configure the OpenAI client

The project already has a synchronous client and an asynchronous client. Keep both if other code needs them.

An async setup can look like:

```python
import os

from dotenv import load_dotenv
from openai import AsyncOpenAI, OpenAI

load_dotenv()

OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
OPENAI_MODEL = os.getenv("OPENAI_MODEL", "your-supported-model")
OPENAI_TIMEOUT = float(os.getenv("OPENAI_TIMEOUT", "30"))

if not OPENAI_API_KEY:
    raise RuntimeError("OPENAI_API_KEY is missing.")

client = OpenAI(
    api_key=OPENAI_API_KEY,
    timeout=OPENAI_TIMEOUT
)

async_client = AsyncOpenAI(
    api_key=OPENAI_API_KEY,
    timeout=OPENAI_TIMEOUT,
    max_retries=0
)
```

The example sets `max_retries=0` because the lesson implements retries itself. If the SDK also retries, retry layers can multiply and make response times much longer.

Use a model name enabled for your API account. Keep `.env` and API keys out of Git.

## 3. Add reliability settings

Add these settings to your existing `.env`:

```dotenv
OPENAI_TIMEOUT=30

LLM_MAX_RETRIES=3
LLM_BASE_DELAY=1
LLM_MAX_DELAY=8

CIRCUIT_FAILURE_THRESHOLD=5
CIRCUIT_RECOVERY_TIMEOUT=30
```

They mean:

- try up to three retries after the first attempt;
- begin backoff around one second, with a configured cap;
- open the breaker after five counted failures;
- wait 30 seconds before testing recovery.

These are learning values, not universal production settings.

## 4. Build retry and circuit-breaker logic

Create `services/resilience_service.py`.

The module should:

1. identify errors that may be temporary;
2. retry only those errors a limited number of times;
3. wait using backoff and jitter;
4. respect provider rate-limit instructions;
5. block new calls when the circuit is open;
6. allow a limited recovery test after the wait.

An illustrative retryable-error check:

```python
import asyncio

from openai import (
    APIConnectionError,
    APIStatusError,
    APITimeoutError,
    RateLimitError
)


def is_retryable_error(exc: Exception) -> bool:
    if isinstance(
        exc,
        (
            APIConnectionError,
            APITimeoutError,
            RateLimitError,
            ConnectionError,
            TimeoutError,
            asyncio.TimeoutError
        )
    ):
        return True

    if isinstance(exc, APIStatusError):
        return exc.status_code == 429 or exc.status_code >= 500

    return False
```

The built-in Python `ConnectionError` is included because the lesson's simulated tests use it. If you omit it, those tests will not retry as expected.

### Respect `Retry-After`

If a provider says to wait a certain amount of time, do not retry sooner than that.

One important pitfall: if the provider asks for a wait longer than your local maximum delay, do not shorten the provider's wait and retry early. Stop retrying this request and return a controlled error instead.

Simplified rule:

```python
retry_after = get_retry_after(exc)

if retry_after is not None:
    if retry_after > MAX_DELAY:
        raise
    delay = max(exponential_delay, retry_after)
else:
    delay = random.uniform(0, exponential_delay)
```

Use the full helper logic from the lesson to parse both numeric and date-form `Retry-After` values.

### Circuit breaker implementation

Create a `CircuitBreaker` class with:

- a failure threshold;
- a recovery timeout;
- a state (`CLOSED`, `OPEN`, or `HALF_OPEN`);
- a lock to protect shared state inside the process;
- permission checks before a call;
- success and failure recording.

Wrap the **whole retry sequence** in the breaker. That way, the breaker counts one failed logical request after its retries finish, not every internal retry as a separate user request.

The complete example in the lesson also avoids counting invalid client errors, such as a bad HTTP 400 request, as provider outages.

## 5. Important limit of an in-memory breaker

The learning circuit breaker stores its state in the Python process.

If Kubernetes runs four API replicas, each has separate memory:

```text
Pod 1: OPEN
Pod 2: CLOSED
Pod 3: CLOSED
Pod 4: HALF-OPEN
```

Some Pods might keep calling the failing provider even after another Pod's breaker opens.

For production, consider:

- a shared Redis-backed breaker state;
- API gateway or service-mesh circuit-breaking;
- provider-specific health checks and routing.

Do not assume a Python variable is shared between Kubernetes replicas.

## 6. Use the resilience wrapper in your async service

In the existing `services/async_llm_service.py`, wrap the provider call instead of calling the provider directly:

```python
from config.llm_config import async_client, OPENAI_MODEL
from services.resilience_service import call_llm_with_resilience


async def generate_ai_response(
    prompt: str,
    max_output_tokens: int = 800
):
    if not prompt or not prompt.strip():
        raise ValueError("Prompt cannot be empty.")

    async def operation():
        response = await async_client.responses.create(
            model=OPENAI_MODEL,
            input=prompt.strip(),
            max_output_tokens=max_output_tokens
        )

        return {
            "response": response.output_text,
            "model": OPENAI_MODEL,
            "input_tokens": response.usage.input_tokens,
            "output_tokens": response.usage.output_tokens,
            "total_tokens": response.usage.total_tokens
        }

    return await call_llm_with_resilience(operation)
```

This shows the idea. Keep the existing service function name and response format if your project already uses a different interface.

## 7. Return clear API errors

When the breaker is open, return a controlled response instead of showing internal Python errors.

Example:

```python
from fastapi import HTTPException
from services.resilience_service import CircuitOpenError


try:
    result = await generate_ai_response(prompt=request.prompt)
    return {"status": "success", "data": result}

except CircuitOpenError:
    raise HTTPException(
        status_code=503,
        detail={
            "code": "LLM_PROVIDER_UNAVAILABLE",
            "message": (
                "The AI provider is temporarily unavailable. "
                "Please retry later."
            )
        },
        headers={"Retry-After": "30"}
    )

except Exception:
    raise HTTPException(
        status_code=502,
        detail="The AI provider request failed."
    )
```

Status codes:

- **503 Service Unavailable:** your circuit breaker is refusing calls for now;
- **502 Bad Gateway:** a request to the upstream provider failed;
- **429 Too Many Requests:** your own API rate limit was exceeded.

`Retry-After` tells the client when it may try again. It cannot guarantee that the provider will be healthy then.

Adapt the request model and route to your project. Do not create a duplicate endpoint if one already exists.

## 8. Test without spending API credits

Create `tests/test_resilience.py` with tests that use fake operations rather than calling OpenAI.

Test these behaviors:

1. successful operation leaves the circuit closed;
2. enough provider failures open the circuit;
3. an open circuit blocks calls;
4. after the wait, a successful test call closes the circuit;
5. a temporary error is retried and can succeed;
6. a permanent error is not retried.

Install async test support if needed:

```powershell
python -m pip install pytest pytest-asyncio
```

Add `pytest.ini` at the project root if the project does not already have suitable configuration:

```ini
[pytest]
asyncio_mode = auto
```

Run:

```powershell
python -m pytest tests/test_resilience.py -v
```

The lesson's sample expects five tests to pass. Keep these tests local and simulated so they do not spend API credits.

## 9. Fallbacks and model routing

If the main provider is unavailable, you may route some requests to an alternative model or provider.

```text
Request
  |
  v
Primary provider
  |
  +-- works --> return answer
  |
  `-- fails --> approved fallback, if suitable
```

A different model on the **same provider** may not help during a provider-wide outage. A real provider fallback needs an independently available provider.

Before switching, check that the fallback:

- meets privacy and data-handling requirements;
- supports the required features;
- follows the same access permissions;
- returns an acceptable output format;
- has suitable answer quality.

Do not silently switch models for a task that requires a particular capability.

## 10. Bulkheads and concurrency limits

A **bulkhead** limits how many operations can use a resource at one time. It is like limiting how many people enter a small room so it does not become overcrowded.

Example limit of 20 concurrent calls in one process:

```python
import asyncio

llm_semaphore = asyncio.Semaphore(20)


async def protected_llm_operation(operation):
    async with llm_semaphore:
        return await operation()
```

This is a per-process limit. If there are four replicas, 20 per process could allow up to 80 calls in total. Choose limits based on the provider quota and total platform capacity.

## 11. Monitor provider reliability

Track:

| Measurement | What it tells you |
|---|---|
| LLM request latency | How long model calls take |
| Timeout count | How often calls take too long |
| HTTP 429 count | How often the provider rate-limits you |
| HTTP 5xx count | Provider-side failures |
| Retry count | How often retries are needed |
| Circuit state | Whether calls are allowed or blocked |
| Fallback count | How often an alternative is used |
| Token use | AI usage and cost |

Never log:

- API keys;
- authorization headers;
- sensitive prompts or private user data.

For Prometheus, use labels such as provider, model, and status. Avoid user IDs, request IDs, or document IDs as metric labels because too many unique labels can overload the monitoring system.

## 12. Interview questions

Try to answer these without looking:

1. What is API resilience?
2. How is a timeout different from a retry?
3. What is exponential backoff?
4. Why add jitter?
5. What does a circuit breaker do?
6. What do CLOSED, OPEN, and HALF-OPEN mean?
7. What should happen when an LLM provider returns HTTP 429?
8. Should HTTP 401 be retried? Why not?
9. What is a cascading failure?
10. What is a bulkhead?
11. Why should retries be limited?
12. How can retries accidentally create a retry storm?
13. What makes a provider fallback real?
14. Why is a local in-memory breaker insufficient for multiple Pods?
15. What should you monitor for LLM reliability?

## 13. Scenario practice

Your gateway has four Kubernetes replicas. The provider starts returning HTTP 503. API latency rises from 2 seconds to 25 seconds, but CPU stays normal.

A strong response would be:

1. Check provider latency and errors before assuming your Pods are the problem.
2. Set appropriate request timeouts.
3. Retry only temporary errors, a limited number of times.
4. Use backoff and jitter, and respect `Retry-After`.
5. Open a circuit when the provider is repeatedly failing.
6. Limit concurrent LLM requests to protect the app.
7. Use shared breaker state or gateway-level controls across replicas.
8. Use an independent fallback only if it meets privacy and quality needs.
9. Monitor latency, retries, 429/5xx errors, breaker state, and recovery.

## 14. Day 31 checklist

- [ ] Added a timeout to the asynchronous OpenAI client.
- [ ] Created `services/resilience_service.py`.
- [ ] Added bounded retries and backoff.
- [ ] Added jitter.
- [ ] Implemented CLOSED, OPEN, and HALF-OPEN states.
- [ ] Used the wrapper in `async_llm_service.py`.
- [ ] Returned HTTP 503 when the circuit is open.
- [ ] Created simulated resilience tests.
- [ ] Ran and checked the tests.
- [ ] Explained how to share breaker state across four replicas.

## Key ideas to remember

| Idea | Simple explanation |
|---|---|
| Timeout | Limits how long to wait |
| Retry | Tries a failed operation again |
| Backoff | Waits longer between retries |
| Jitter | Adds randomness to retry waits |
| Circuit breaker | Temporarily blocks calls to a failing service |
| Bulkhead | Limits how much work can use a resource |
| Fallback | Uses an approved alternative |
| Graceful degradation | Keeps essential features working when something fails |

The most important lesson is that provider failures should be planned for, not treated as surprising exceptions.

## What comes next: Day 32

Day 32 covers production security:

- authentication and authorization;
- tenant isolation;
- API security;
- secret management;
- hardening your AI platform gateway.
