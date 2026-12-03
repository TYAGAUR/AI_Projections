# Day 6: Exception Handling, Debugging, and Logging

This guide explains Day 6 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Real programs fail.

An AI platform may fail because of:

- invalid input;
- missing dictionary values;
- missing files;
- provider errors;
- database errors;
- negative token counts;
- network timeouts.

Reliable code does not pretend these failures cannot happen.

It:

- detects expected errors;
- provides useful messages;
- records what happened;
- avoids leaking secrets;
- fails safely.

## 1. What is an exception?

An exception is an error detected while a program is running.

Example:

```python
number = int("hello")
print(number)
```

This raises:

```text
ValueError: invalid literal for int()
```

The program stops unless the exception is handled.

## 2. try and except

Use `try` around code that might fail.

Use `except` to handle the expected failure.

```python
try:
    number = int("hello")
    print(number)
except ValueError:
    print("Invalid number. Please enter digits.")
```

Output:

```text
Invalid number. Please enter digits.
```

### The four blocks

```python
try:
    tokens = int(input("Enter token count: "))
except ValueError:
    print("Please enter a valid integer.")
else:
    print("Token count:", tokens)
finally:
    print("Program execution completed.")
```

| Block | When it runs |
|---|---|
| `try` | Runs code that might fail |
| `except` | Handles a matching exception |
| `else` | Runs only when `try` succeeds |
| `finally` | Runs whether or not an exception occurs |

`finally` is useful for cleanup, but application logic should not rely on it for normal success.

## 3. Common Python exceptions

| Exception | When it occurs |
|---|---|
| `ValueError` | A value cannot be converted or is invalid |
| `TypeError` | Values have incompatible types |
| `KeyError` | A dictionary key does not exist |
| `IndexError` | A list index does not exist |
| `ZeroDivisionError` | A number is divided by zero |
| `FileNotFoundError` | A requested file does not exist |
| `AttributeError` | An object lacks the requested attribute |

### Missing dictionary key

```python
model = {
    "name": "GPT",
    "provider": "OpenAI",
}

try:
    print(model["version"])
except KeyError:
    print("Version information is unavailable.")
```

Output:

```text
Version information is unavailable.
```

## 4. Raise a custom error

Use `raise` when invalid state is detected in your own code.

```python
def calculate_cost(tokens, price):
    if tokens < 0:
        raise ValueError(
            "Token count cannot be negative."
        )

    if price < 0:
        raise ValueError(
            "Price cannot be negative."
        )

    return (tokens / 1000) * price


try:
    result = calculate_cost(-500, 0.002)
    print("Cost:", result)
except ValueError as error:
    print("Error:", error)
```

Output:

```text
Error: Token count cannot be negative.
```

Use `raise` for invalid:

- token counts;
- API parameters;
- uploaded file sizes;
- model names;
- configuration values.

## 5. Debugging

Debugging means finding and fixing a program error.

This code is wrong:

```python
models = ["GPT", "Claude", "Gemini"]

for i in range(4):
    print(models[i])
```

It causes `IndexError` because the list has only three indexes:

```text
0
1
2
```

Correct version:

```python
models = ["GPT", "Claude", "Gemini"]

for i in range(len(models)):
    print(models[i])
```

Even simpler:

```python
for model in models:
    print(model)
```

### VS Code debugger

A breakpoint pauses a program at a chosen line.

To use it:

1. open the Python file;
2. click next to a line number to add a breakpoint;
3. choose **Run and Debug**;
4. start the program;
5. use **Step Over**;
6. inspect variable values.

Debugging gives evidence about the program's state.

It is more useful than adding many `print()` calls.

## 6. Logging

`print()` is useful for learning, but production applications need logs.

Python includes the `logging` module.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format=(
        "%(asctime)s - "
        "%(levelname)s - "
        "%(message)s"
    ),
)

logging.info("AI application started")
logging.warning(
    "API response is taking longer than expected"
)
logging.error("Model request failed")
```

### Logging levels

| Level | Purpose |
|---|---|
| `DEBUG` | Detailed development information |
| `INFO` | Normal application activity |
| `WARNING` | Something unexpected |
| `ERROR` | An operation failed |
| `CRITICAL` | Serious application failure |

### Logging an exception

```python
import logging

logging.basicConfig(level=logging.INFO)

try:
    tokens = int("invalid")
except ValueError:
    logging.exception("Token conversion failed")
```

`logging.exception()` records:

- the log message;
- the exception;
- the traceback.

## 7. AI Request Service mini-project

Create:

```text
Day6_AI_Request_Service/
|-- main.py
|-- ai_service.py
`-- app.log
```

### `ai_service.py`

```python
import logging

logger = logging.getLogger(__name__)


class AIRequestService:
    def __init__(
        self,
        model_name,
        price_per_1000_tokens,
    ):
        self.model_name = model_name
        self.price_per_1000_tokens = (
            price_per_1000_tokens
        )

    def validate_request(self, tokens):
        if not isinstance(tokens, int):
            raise TypeError(
                "Token count must be an integer."
            )

        if tokens <= 0:
            raise ValueError(
                "Token count must be greater than zero."
            )

        if not self.model_name:
            raise ValueError(
                "Model name is required."
            )

        return True

    def calculate_cost(self, tokens):
        self.validate_request(tokens)

        cost = (
            tokens / 1000
        ) * self.price_per_1000_tokens

        logger.info(
            "Request processed for model %s with %s tokens",
            self.model_name,
            tokens,
        )

        return cost

    def process_request(self, tokens):
        try:
            cost = self.calculate_cost(tokens)

            return {
                "status": "success",
                "model": self.model_name,
                "tokens": tokens,
                "estimated_cost": round(cost, 5),
            }

        except (TypeError, ValueError):
            logger.exception(
                "AI request validation failed"
            )
            raise
```

### `main.py`

```python
import logging

from ai_service import AIRequestService


logging.basicConfig(
    filename="app.log",
    level=logging.INFO,
    format=(
        "%(asctime)s - "
        "%(levelname)s - "
        "%(message)s"
    ),
)


service = AIRequestService(
    model_name="GPT",
    price_per_1000_tokens=0.002,
)


try:
    tokens = int(
        input("Enter token count: ")
    )

    response = service.process_request(tokens)

    print("\nAI Request Response")
    print("-------------------")

    for key, value in response.items():
        print(f"{key}: {value}")

except ValueError as error:
    print("Validation Error:", error)

except TypeError as error:
    print("Type Error:", error)

except Exception:
    logging.exception(
        "Unexpected application error"
    )
    print("An unexpected error occurred.")
```

## 8. Test scenarios

| Input | Expected behavior |
|---|---|
| `500` | Successful request |
| `1000` | Successful request |
| `0` | Validation error |
| `-100` | Validation error |
| `hello` | Integer conversion error |

For 500 tokens:

```text
500 / 1000 = 0.5
0.5 * 0.002 = 0.001
```

Open `app.log` after running the program.

It may contain normal activity and validation failures.

## 9. Logging versus printing

| `print()` | `logging` |
|---|---|
| Simple terminal output | Structured application records |
| No severity level | DEBUG, INFO, WARNING, ERROR, CRITICAL |
| No timestamp by default | Timestamp support |
| Difficult to route in production | Can write to files or monitoring systems |
| Easy to expose information | Still requires careful data handling |

Logging does not automatically make secrets safe.

Do not log API keys, passwords, JWTs, or unnecessary private content.

## 10. Interview questions

### What is exception handling?

It is a mechanism for handling runtime errors instead of allowing the application to crash unexpectedly.

### `raise` versus `except`

- `raise` generates an exception;
- `except` catches and handles an exception.

### `else` versus `finally`

- `else` runs only if `try` succeeds;
- `finally` runs whether or not an exception occurs.

### Logging versus print statements

Logging includes:

- severity levels;
- timestamps;
- persistent output;
- better filtering;
- integration with monitoring systems.

### What is a traceback?

A traceback shows the sequence of function calls leading to an exception.

It helps identify the failure location.

### Why avoid `except Exception` everywhere?

It can hide bugs and make debugging difficult.

Prefer specific exceptions such as:

- `ValueError`;
- `TypeError`;
- `KeyError`;
- `FileNotFoundError`.

Use a broad exception only at a deliberate application boundary.

## 11. Day 6 progress checklist

- [ ] Understand `try`, `except`, `else`, and `finally`
- [ ] Practise `ValueError`
- [ ] Practise `TypeError`
- [ ] Practise `KeyError`
- [ ] Use `raise` for invalid token counts
- [ ] Use a VS Code breakpoint
- [ ] Implement logging
- [ ] Test valid and invalid inputs
- [ ] Explain six interview questions

## 12. Practical assessment

Answer these:

1. What is the difference between `raise` and `except`?
2. Why validate token counts before processing an AI request?
3. What is the difference between `logging.error()` and `logging.exception()`?

**Short answers:**

1. `raise` creates an exception; `except` handles it.
2. Prevent invalid cost or provider requests and fail with clear, safe behavior.
3. `logging.error()` records an error; `logging.exception()` also records the active exception and traceback.

## Final takeaway

Reliable Python applications combine:

- exception handling;
- input validation;
- deliberate `raise` statements;
- breakpoints;
- logging;
- sensitive-data awareness.
