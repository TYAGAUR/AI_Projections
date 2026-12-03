# Day 29: Make Your AI App Faster and Safer with Redis

This guide explains Day 29 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Your AI app may need to search a database, find document passages, and ask an AI model to write an answer. Doing all that again for the same request can be slow and expensive.

Today, you will use **Redis** to:

- save results that are safe to reuse;
- limit how many requests a user can make;
- share request counters across multiple FastAPI servers.

## 1. What is Redis?

Redis is a fast data store that usually keeps data in memory. An app can save a value under a key and look it up later.

Example:

```text
Key:   ai:cache:python-definition
Value: Python is a programming language...
```

Redis can help with:

| Use | Example |
|---|---|
| Caching | Reuse a response instead of generating it again |
| Rate limiting | Count how many requests a user makes |
| Temporary sessions | Store short-lived session data |
| Background work | Help coordinate jobs and queues |
| Coordination | Help multiple app processes share state |

Redis does **not** replace PostgreSQL:

- PostgreSQL is the durable database for important records.
- Redis is useful for fast, temporary data and shared coordination.

## 2. Caching basics

### Cache hit

The requested value is already in Redis and has not expired. The app can reuse it.

### Cache miss

The value is not in Redis. The app must fetch or create it, then may save it for next time.

### TTL

TTL means **Time To Live**. It is how long a value stays in Redis.

For example:

```text
Key: ai:cache:python-definition
TTL: 300 seconds
```

After five minutes, Redis removes the key automatically.

### Cache-aside pattern

This lesson uses **cache-aside**:

1. Check Redis.
2. If the result exists, return it.
3. If not, fetch or generate it from the usual service.
4. Save the result in Redis with a TTL.
5. Return the result.

```text
Request -> Check Redis
             |
       +-----+------+
       |            |
   Cache hit     Cache miss
       |            |
 Return result  Fetch or generate
                    |
               Save in Redis
                    |
                Return result
```

## 3. Cache invalidation and privacy

Suppose a company changes its leave policy. A cached answer with the old policy must not keep being served.

You can handle updates by:

- setting a short TTL;
- deleting affected keys after an update;
- adding a version to the cache key;
- invalidating keys when a document changes.

For RAG, do not build a cache key from only the question. The answer can depend on:

- the user or tenant's permissions;
- which documents are available;
- document versions;
- the model;
- the prompt version;
- retrieval settings.

A cache is **not** an authorization system. Always check permissions in application code. Never return one user's private answer to another user just because their questions are similar.

## 4. Set up Redis in Docker Compose

The Redis server and Python package are different things:

- Redis server stores data.
- Python package `redis` lets FastAPI communicate with Redis.

Install the Python package:

```powershell
python -m pip install redis
```

Add it to `requirements.txt`:

```text
redis
```

Add this service under `services:` in your existing `docker-compose.yml`:

```yaml
  redis:
    image: redis:7-alpine
    container_name: ai-platform-redis
    restart: unless-stopped
    command: redis-server --appendonly yes
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
```

Add the named volume beside your existing volumes:

```yaml
volumes:
  postgres_data:
  redis_data:
```

Keep your existing API and database services. If the API needs Redis when it starts, you can add a Redis health dependency to the API's existing `depends_on` settings:

```yaml
      redis:
        condition: service_healthy
```

Start the services:

```powershell
docker compose up -d
docker compose ps
```

Check Redis:

```powershell
docker exec -it ai-platform-redis redis-cli ping
```

Expected:

```text
PONG
```

## 5. Configure the Redis connection

For FastAPI running directly on your Windows computer, use:

```dotenv
REDIS_URL=redis://localhost:6379/0
REDIS_CACHE_TTL=300
```

For FastAPI running inside Docker Compose, use:

```dotenv
REDIS_URL=redis://redis:6379/0
REDIS_CACHE_TTL=300
```

Inside a container, `localhost` means that same container. The hostname `redis` is the Compose service name.

## 6. Connect FastAPI to Redis

Create `config/redis_config.py`:

```python
import os

from dotenv import load_dotenv
from redis.asyncio import Redis

load_dotenv()

REDIS_URL = os.getenv(
    "REDIS_URL",
    "redis://localhost:6379/0"
)

redis_client = Redis.from_url(
    REDIS_URL,
    decode_responses=True,
    socket_connect_timeout=3,
    socket_timeout=3,
    health_check_interval=30
)


async def check_redis_connection():
    return await redis_client.ping()


async def close_redis_connection():
    await redis_client.aclose()
```

This creates an asynchronous Redis client. The timeouts stop the app from waiting forever if Redis is slow or unreachable.

## 7. Create a reusable cache service

Create `services/cache_service.py`:

```python
import json
import logging

from redis.exceptions import RedisError

from config.redis_config import redis_client

logger = logging.getLogger(__name__)


async def get_cache(key: str):
    try:
        cached_value = await redis_client.get(key)
        if cached_value is None:
            return None
        return json.loads(cached_value)
    except (RedisError, json.JSONDecodeError):
        logger.exception("Redis cache read failed")
        return None


async def set_cache(
    key: str,
    value: dict,
    ttl: int = 300
):
    try:
        serialized_value = json.dumps(value)
        await redis_client.set(key, serialized_value, ex=ttl)
        return True
    except (RedisError, TypeError, ValueError):
        logger.exception("Redis cache write failed")
        return False


async def delete_cache(key: str):
    try:
        await redis_client.delete(key)
        return True
    except RedisError:
        logger.exception("Redis cache deletion failed")
        return False
```

If a cache read fails, `get_cache()` returns `None`, so the app can try its normal data source. This is called a **cache fallback**.

Cache only data that is safe to reuse. Do not silently use fallback behavior for important security checks.

## 8. Try a cache demo endpoint

Create `api/cache.py`:

```python
from fastapi import APIRouter

from services.cache_service import (
    get_cache,
    set_cache,
    delete_cache
)

router = APIRouter(
    prefix="/cache",
    tags=["Redis Cache"]
)


@router.get("/demo/{item_id}")
async def get_demo_item(item_id: int):
    cache_key = f"demo:item:{item_id}"

    cached_data = await get_cache(cache_key)
    if cached_data is not None:
        return {
            "source": "redis_cache",
            "data": cached_data
        }

    item_data = {
        "item_id": item_id,
        "name": f"AI Platform Item {item_id}",
        "description": "Sample cached platform data"
    }

    await set_cache(cache_key, item_data, ttl=300)

    return {
        "source": "database_or_service",
        "data": item_data
    }


@router.delete("/demo/{item_id}")
async def remove_demo_item(item_id: int):
    cache_key = f"demo:item:{item_id}"
    deleted = await delete_cache(cache_key)

    return {
        "message": "Cache deletion attempted",
        "success": deleted
    }
```

This is example data, not a real database endpoint. Add the router to your existing `main.py`:

```python
from api.cache import router as cache_router

app.include_router(cache_router)
```

Keep your existing FastAPI app, routers, database configuration, and lifespan code. Do not create a second app.

In your existing startup/shutdown lifespan, you can check Redis and close its connection:

```python
from config.redis_config import (
    check_redis_connection,
    close_redis_connection
)

# During startup:
try:
    await check_redis_connection()
    print("Redis connection successful")
except Exception as exc:
    print(f"Redis is unavailable: {exc}")

# During shutdown:
await close_redis_connection()
```

This example allows the app to start when Redis is down because caching is optional. The rate limiter below uses a stricter policy because it protects expensive AI calls.

## 9. Test cache hits, misses, and expiry

Start the app:

```powershell
docker compose up --build -d
```

Open Swagger:

```text
http://localhost:8000/docs
```

### First request: cache miss

Call:

```text
GET /cache/demo/101
```

Expected source:

```json
{
  "source": "database_or_service",
  "data": {
    "item_id": 101,
    "name": "AI Platform Item 101",
    "description": "Sample cached platform data"
  }
}
```

### Second request: cache hit

Call the same URL again. The source should now be:

```json
{
  "source": "redis_cache",
  "data": {
    "item_id": 101,
    "name": "AI Platform Item 101",
    "description": "Sample cached platform data"
  }
}
```

### Delete the cached result

Call:

```text
DELETE /cache/demo/101
```

Call GET again. It should be a cache miss and save the demo data again.

### Inspect Redis

Open the Redis command line:

```powershell
docker exec -it ai-platform-redis redis-cli
```

For this small local exercise, list keys:

```text
KEYS *
```

Inspect the key:

```text
GET demo:item:101
TTL demo:item:101
```

Exit:

```text
EXIT
```

Do not use `KEYS *` on a large production Redis database because it can block Redis while scanning many keys. Use `SCAN` for safer incremental inspection.

## 10. Distributed rate limiting

Caching makes repeated work faster. **Rate limiting** restricts how many requests a user can send in a certain amount of time.

Without a limit, one user could send hundreds of requests and:

- spend lots of money on AI tokens;
- use too many database connections;
- slow the service for everyone;
- cause provider rate limits.

Example learning limits:

| Action | Example limit |
|---|---:|
| General AI requests | 20 per minute |
| RAG questions | 10 per minute |
| Document uploads | 5 per minute |
| Login attempts | 5 per minute |

These are examples, not universal production settings.

### Why use Redis for a distributed limit?

Suppose Kubernetes has three API Pods. If each Pod counts requests in its own Python dictionary, a user can receive a separate allowance on each Pod.

Redis stores one shared counter that all API Pods can use.

### Fixed-window rate limiting

This lesson uses a fixed window:

- set a request limit, such as 20;
- set a time window, such as 60 seconds;
- count requests in Redis;
- expire the count after the time window;
- return HTTP `429` after the limit is exceeded.

Doing `INCR` and `EXPIRE` as separate commands can fail if the app stops between them. The lesson uses a Redis Lua script so incrementing the counter and setting its expiry happen atomically.

Create `services/rate_limit_service.py`:

```python
import math

from fastapi import Depends, HTTPException, Response
from redis.exceptions import RedisError

from config.redis_config import redis_client
from api.auth import get_current_user


RATE_LIMIT_SCRIPT = """
local count = redis.call('INCR', KEYS[1])

if count == 1 then
    redis.call('PEXPIRE', KEYS[1], ARGV[1])
end

local ttl = redis.call('PTTL', KEYS[1])
return {count, ttl}
"""


def create_user_rate_limiter(
    limit: int = 20,
    window_seconds: int = 60
):
    if limit < 1 or window_seconds < 1:
        raise ValueError("Rate limit and window must be positive")

    async def rate_limit(
        response: Response,
        current_user=Depends(get_current_user)
    ):
        key = f"rate_limit:user:{current_user.id}"

        try:
            result = await redis_client.eval(
                RATE_LIMIT_SCRIPT,
                1,
                key,
                window_seconds * 1000
            )

            request_count = int(result[0])
            remaining_ms = int(result[1])
            remaining = max(0, limit - request_count)

            response.headers["X-RateLimit-Limit"] = str(limit)
            response.headers["X-RateLimit-Remaining"] = str(
                remaining
            )

            if request_count > limit:
                retry_after = max(
                    1,
                    math.ceil(remaining_ms / 1000)
                )
                response.headers["Retry-After"] = str(retry_after)

                raise HTTPException(
                    status_code=429,
                    detail="Rate limit exceeded. Try again later.",
                    headers={"Retry-After": str(retry_after)}
                )

        except RedisError:
            raise HTTPException(
                status_code=503,
                detail=(
                    "Rate limiting service is temporarily unavailable."
                )
            )

    return rate_limit
```

The counter uses the logged-in user's ID from authentication. Do not trust a user ID supplied in the request body.

Status codes:

- `429 Too Many Requests`: the user sent more requests than allowed;
- `503 Service Unavailable`: Redis rate limiting is unavailable.

This example **fails closed** for the protected operation: when Redis is unavailable, the AI request is blocked. That protects cost, but reduces availability. Choose this behavior deliberately.

### Add the rate limit to an endpoint

For an existing AI endpoint:

```python
from fastapi import Depends
from services.rate_limit_service import create_user_rate_limiter


@router.post(
    "/",
    dependencies=[
        Depends(
            create_user_rate_limiter(
                limit=20,
                window_seconds=60
            )
        )
    ]
)
async def create_request(...):
    ...
```

For a RAG endpoint, you might choose a separate limit:

```python
@router.post(
    "/ask",
    dependencies=[
        Depends(
            create_user_rate_limiter(
                limit=10,
                window_seconds=60
            )
        )
    ]
)
async def ask_question(...):
    ...
```

Keep your existing route paths, function body, and authentication. Use separate Redis keys for separate rate-limit policies so general requests and RAG questions do not accidentally share one counter.

## 11. Test the rate limiter

Restart your app:

```powershell
docker compose up --build -d
```

Sign in through the existing authentication endpoint and authorize Swagger.

### Send requests under the limit

Send five requests to the protected endpoint. They should work if the endpoint itself is healthy. The response should include headers such as:

```text
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 15
```

The remaining count goes down with each request.

### Exceed the limit

Send 21 requests inside one 60-second window. The 21st should return:

```http
HTTP 429
```

```json
{
  "detail": "Rate limit exceeded. Try again later."
}
```

The response also includes `Retry-After`.

### Inspect the Redis counter

Open Redis:

```powershell
docker exec -it ai-platform-redis redis-cli
```

Find matching keys:

```text
SCAN 0 MATCH rate_limit:* COUNT 100
```

Inspect the actual counter key returned:

```text
GET rate_limit:user:101
TTL rate_limit:user:101
```

Use the correct test user's ID. Before repeating the test, reset that user's counter:

```text
DEL rate_limit:user:101
```

Because all API replicas use the same Redis counter, the limit applies across all of them.

## 12. Use caching in a RAG flow

```text
User asks a question
        |
        v
Rate limiter checks permission
        |
        v
Redis cache lookup
   |             |
 hit           miss
   |             |
Return answer  Retrieve chunks and call LLM
                 |
            Save safe result
                 |
            Return answer
```

### Example cache-key builder

This example includes several values that can change the answer:

```python
import hashlib
import json


def build_rag_cache_key(
    tenant_id: int,
    question: str,
    model: str,
    prompt_version: str,
    document_version: str
) -> str:
    payload = {
        "tenant_id": tenant_id,
        "question": question.strip().lower(),
        "model": model,
        "prompt_version": prompt_version,
        "document_version": document_version
    }

    canonical_data = json.dumps(
        payload,
        sort_keys=True,
        separators=(",", ":")
    )

    digest = hashlib.sha256(
        canonical_data.encode("utf-8")
    ).hexdigest()

    return f"rag:cache:{tenant_id}:{digest}"
```

This is only a simplified example. Include every setting that can change the answer, and check document authorization independently of the cache key.

## 13. Other reliability ideas

### Cache stampede

Imagine 1,000 people request the same result just as its cache expires. All 1,000 may try to regenerate it at once.

Ways to reduce this:

- refresh the cache before it expires;
- use a distributed lock;
- combine duplicate requests;
- add small random amounts to TTLs;
- warm popular cache entries in the background.

### Redis memory and eviction

Redis memory is limited. When it fills, an eviction policy decides what to do.

| Policy | Simple meaning |
|---|---|
| `noeviction` | Reject new writes when full |
| `allkeys-lru` | Remove the least recently used key |
| `allkeys-lfu` | Remove the least frequently used key |
| `volatile-lru` | Remove the least recently used key that has a TTL |
| `volatile-ttl` | Prefer keys with the shortest remaining TTL |

Choose a policy based on how the app uses Redis. Redis memory is not unlimited.

### Fixed window limits

The fixed-window method is simple, but someone may send bursts around the boundary between two windows. More advanced options include a sliding window or token bucket.

For production, also consider limits at the API gateway or edge, before traffic reaches FastAPI.

## 14. Interview questions

Try to answer these without looking:

1. What is Redis, and why use it with FastAPI?
2. How is Redis different from PostgreSQL?
3. What are a cache hit and cache miss?
4. What does TTL mean?
5. What is cache invalidation?
6. What is cache-aside?
7. What is a cache stampede?
8. Why use Redis instead of Python dictionaries for limits across multiple Pods?
9. How are HTTP 429 and 503 different?
10. Why is a Lua script useful for rate limiting?
11. How does a fixed window differ from a sliding window?
12. How can one user have a shared 20-per-minute limit across three Pods?
13. Why should a RAG cache key include permission and document-version information?
14. What should the app do if Redis is unavailable?
15. How can you control Redis memory use?

## 15. Day 29 checklist

- [ ] Installed the Python Redis package.
- [ ] Added Redis to Docker Compose.
- [ ] Configured `REDIS_URL`.
- [ ] Created `config/redis_config.py`.
- [ ] Created `services/cache_service.py`.
- [ ] Created `api/cache.py` and registered its router.
- [ ] Tested a cache miss and cache hit.
- [ ] Tested TTL and cache deletion.
- [ ] Created `services/rate_limit_service.py`.
- [ ] Added rate limiting to an AI endpoint.
- [ ] Tested HTTP 429 after exceeding the limit.
- [ ] Inspected Redis keys and counters.
- [ ] Explained cache invalidation and cache stampede.

If possible, test with two API processes. That demonstrates that the request limit is shared, rather than stored separately in each process.

## Example interview explanation

> I use Redis for fast caching and shared rate-limit counters. My FastAPI app uses asynchronous Redis operations and a cache-aside pattern with TTL expiration. A cache miss triggers the normal data or AI pipeline, and a safe result can be stored for reuse. For rate limiting, Redis stores a user-based counter shared across API replicas. An atomic Lua script increments the counter and sets its expiration together. I also consider cache invalidation, tenant privacy, Redis outages, memory limits, and whether a protected endpoint should fail open or fail closed.

## What comes next: Day 30

Day 30 introduces reliable background processing with Celery and Redis:

- why long-running tasks should not block API requests;
- producers, brokers, and workers;
- processing uploaded documents in the background;
- tracking task status;
- retries and exponential backoff;
- handling failed jobs;
- scaling worker processes separately from API Pods.

The main goal for Day 29 is to get Redis running, see a cache hit and miss, and understand why shared Redis state matters when an app has multiple API replicas.
