# Day 39: Design Advanced AI Workloads

This guide explains Day 39 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Calling an AI model with a FastAPI endpoint is only the beginning. A production AI platform must also handle:

- millions of documents;
- thousands of people using it at the same time;
- fast answers;
- reasonable costs;
- private customer data;
- model-provider failures;
- large document uploads.

Today, you will learn how to organize these workloads so that one busy task does not slow down everything else.

The main rule is:

> **Scale ingestion, retrieval, and generation independently.**

These three tasks have different speeds and resource needs.

```text
Document processing: slow, heavy, and usually in the background
Vector retrieval:     fast search across many documents
AI generation:        uses an LLM and is usually the most expensive step
```

## 1. Why a basic RAG system is not enough

RAG means **Retrieval-Augmented Generation**. It finds relevant document text and gives that text to an AI model to create an answer.

A small RAG system might look like this:

```text
User question
     |
     v
FastAPI
     |
     v
Create a query embedding
     |
     v
Search ChromaDB
     |
     v
Send relevant text to the LLM
     |
     v
Return the answer
```

This is fine for learning. A large enterprise system might have:

| Resource | Example size |
|---|---:|
| Registered users | 100,000 |
| Documents | 5 million |
| Chunks per document | 20 |
| Vector records | 100 million |
| Concurrent users | 5,000 |
| Daily AI requests | 1 million |

These numbers are design assumptions, not guaranteed system performance.

## 2. Separate ingestion from questions

Think of a library:

- the **ingestion pipeline** puts new books into the library;
- the **query pipeline** helps readers find a book and understand it.

### Document ingestion pipeline

```text
Document upload
      |
      v
API Gateway
      |
      v
FastAPI upload endpoint
      |
      v
Object storage (S3 or Blob Storage)
      |
      v
PostgreSQL document metadata
      |
      v
Redis or message queue
      |
      v
Document processing workers
      |
      v
Text extraction
      |
      v
Chunking
      |
      v
Embedding generation
      |
      v
Vector database
```

Object storage keeps the original files. PostgreSQL records information such as the owner, filename, status, and document ID. Redis or a message queue gives background workers their jobs.

### User query pipeline

```text
User question
      |
      v
API Gateway
      |
      v
Authentication and rate limiting
      |
      v
Semantic cache check
      |
      +-- Match found --> return cached answer
      |
      v
Create question embedding
      |
      v
Search vector database
      |
      v
Rerank results
      |
      v
Build context
      |
      v
Model router
      |
      v
LLM provider
      |
      v
Answer and source citations
```

Document processing can take seconds or minutes. User questions need quick responses. Separating these paths prevents a large upload from slowing down normal chat requests.

## 3. Partition and shard vector data

A **vector database** stores numbers called embeddings. Similar meanings usually have embeddings that are close together.

If a database contains 100 million vectors, searching everything as one collection can be slow and difficult to manage.

**Partitioning** divides data into smaller logical groups.

**Sharding** places those groups on multiple physical database nodes.

```text
                Vector Database Router
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       Shard 1        Shard 2        Shard 3
       Tenant A       Tenant B       Tenant C
```

| Strategy | Description | Useful when |
|---|---|---|
| Tenant-based | Keeps each customer's vectors separate | Multi-tenant SaaS |
| Hash-based | Uses a hash to spread records evenly | Very large datasets |
| Range-based | Groups records by a key range | Ordered or time-based data |
| Collection-based | Uses separate collections | Different data domains |
| Metadata filtering | Searches a shared collection with filters | Smaller multi-tenant systems |

## 4. Prevent data from leaking between tenants

A tenant is an organization or customer, such as a bank or an insurance company.

Every vector record can contain server-owned metadata:

```python
metadata = {
    "tenant_id": "tenant_abc",
    "user_id": "user_42",
    "document_id": "doc_101",
    "filename": "bank_policy.pdf",
    "chunk_index": 1,
}
```

Retrieval should also apply both tenant and user filters:

```python
results = document_collection.query(
    query_embeddings=[query_embedding],
    n_results=5,
    where={
        "$and": [
            {"tenant_id": str(tenant_id)},
            {"user_id": str(user_id)},
        ]
    },
)
```

Important rules:

- get `tenant_id` from authenticated server-side session information;
- never trust a tenant ID supplied directly by the browser;
- also enforce document ownership in PostgreSQL;
- test that User A cannot search User B's documents;
- test that Tenant A cannot search Tenant B's documents;
- use dedicated collections or databases for highly regulated customers when required.

Metadata filtering is only one security layer.

## 5. Use semantic caching

A normal cache stores an exact key:

```text
"What is our annual leave policy?"
```

That key does not match this:

```text
"Explain the annual leave policy."
```

Although the wording is different, the meaning is similar.

A **semantic cache** converts questions into embeddings and searches for a nearby previous question.

```text
User question
      |
      v
Create embedding
      |
      v
Search semantic cache
      |
      +-- Similarity is high --> return cached answer
      |
      +-- Similarity is low --> run RAG normally
                                |
                                v
                         Store answer in cache
```

Similarity is often a number near 1 for very similar text. A threshold decides whether reuse is allowed.

Example:

```text
Similarity score: 0.97
Configured threshold: 0.95
Result: considered similar
```

A high score does not automatically make an answer safe to reuse.

These cache entries must be scoped by:

- tenant ID;
- user or authorization scope;
- document version;
- prompt version;
- model version;
- retrieval configuration;
- cache expiration rules.

For example, these questions are semantically similar but have different answers:

- "What is my account balance?"
- "What is my colleague's account balance?"

Redis key-value storage alone does not perform semantic similarity search. A vector-capable cache index or separate vector collection is required.

### Suggested function contracts

Create `services/semantic_cache_service.py`:

```python
def generate_cache_key(
    tenant_id: int,
    question: str,
    model: str,
    prompt_version: str,
):
    pass


def find_semantic_match(
    tenant_id: int,
    question: str,
    similarity_threshold: float = 0.95,
):
    pass


def store_semantic_response(
    tenant_id: int,
    question: str,
    answer: str,
    model: str,
):
    pass
```

## 6. Batch embedding requests

An embedding is a list of numbers that represents text.

Sending one small chunk at a time creates overhead. Sending chunks in batches is usually more efficient.

```text
10,000 document chunks
         |
         v
    Batch manager
   /      |      \
  v       v       v
Batch 1 Batch 2 Batch 3
  |       |       |
  v       v       v
Embedding API
  |       |       |
  +-------+-------+
          |
          v
    Vector database
```

Create `services/embedding_batch_service.py`:

```python
import os

from dotenv import load_dotenv
from config.llm_config import client

load_dotenv()

EMBEDDING_MODEL = os.getenv(
    "OPENAI_EMBEDDING_MODEL",
    "text-embedding-3-small",
)


def generate_embedding_batch(
    texts: list[str],
    batch_size: int = 100,
):
    if not texts:
        return []

    if any(not text.strip() for text in texts):
        raise ValueError("Empty text found in batch.")

    all_embeddings = []

    for start in range(0, len(texts), batch_size):
        batch = texts[start:start + batch_size]

        response = client.embeddings.create(
            model=EMBEDDING_MODEL,
            input=batch,
        )

        ordered_embeddings = sorted(
            response.data,
            key=lambda item: item.index,
        )

        all_embeddings.extend(
            item.embedding
            for item in ordered_embeddings
        )

    return all_embeddings
```

The `index` field tells the application which embedding belongs to which input text. Sorting keeps vector order the same as chunk order.

Choose a batch size based on:

- provider input limits;
- total token limits;
- network payload size;
- provider rate limits;
- worker memory;
- retry behavior.

More batching is not always better. Too large a batch can waste memory or exceed provider limits. Use bounded concurrency and exponential backoff.

## 7. Route requests to the right model

A **model router** chooses a model based on the task.

| Task | Example model choice | Reason |
|---|---|---|
| Classification | Small and fast | Cheap and quick |
| Summarization | Balanced model | Good for ordinary text tasks |
| Complex reasoning | High-capability model | Better reasoning |
| Embedding generation | Embedding model | Converts text to vectors |
| Code generation | Code-capable model | Optimized for programming |

```text
User request
     |
     v
Model router
  /  |  \
 v   v   v
Fast  Quality  Embedding
```

Create `services/intelligent_model_router.py`:

```python
import os

from dotenv import load_dotenv

load_dotenv()

MODEL_CONFIG = {
    "fast": {
        "provider": "openai",
        "model": os.getenv("OPENAI_FAST_MODEL"),
    },
    "quality": {
        "provider": "openai",
        "model": os.getenv("OPENAI_QUALITY_MODEL"),
    },
    "embedding": {
        "provider": "openai",
        "model": os.getenv(
            "OPENAI_EMBEDDING_MODEL",
            "text-embedding-3-small",
        ),
    },
}


def select_model(task_type: str):
    if task_type not in MODEL_CONFIG:
        raise ValueError("Unsupported task type.")

    selected = MODEL_CONFIG[task_type]

    if not selected["model"]:
        raise RuntimeError(
            f"Model is not configured for {task_type}"
        )

    return selected
```

Example result:

```python
select_model("quality")

# {
#     "provider": "openai",
#     "model": "configured-model-name",
# }
```

Only use model names enabled in your provider project.

A production router should also consider provider health, cost, rate limits, latency, context-window size, data residency, and circuit-breaker status.

## 8. Understand GPU inference

A GPU is computer hardware designed for many calculations at once. It is useful for running large AI models locally.

| Term | Simple meaning |
|---|---|
| GPU | Processor optimized for highly parallel work |
| VRAM | Memory on the GPU |
| Quantization | Using lower precision for model numbers |
| Batching | Processing several requests together |
| Throughput | Requests or tokens processed per unit of time |
| Concurrency | Requests being processed at the same time |
| Autoscaling | Automatically changing available capacity |

### Quantization

Quantization reduces the precision of model weights:

- FP32: 32-bit numbers;
- FP16: 16-bit numbers;
- INT8: 8-bit integers;
- INT4: 4-bit integers.

Lower precision can reduce memory use and improve speed, but it may reduce answer quality. Results depend on the model and hardware.

### Continuous batching

Without dynamic batching, requests may wait in separate processing paths. Continuous batching can schedule requests together as GPU capacity becomes available.

Common serving systems include vLLM, NVIDIA Triton Inference Server, and Hugging Face TGI.

You do not need to deploy a GPU server for this lesson. You do need to understand how it can be connected to, monitored, and scaled.

## 9. Measure AI latency

A normal API latency number is not detailed enough for AI workloads.

```text
Total latency
  |
  +-- Authentication
  +-- Cache lookup
  +-- Embedding generation
  +-- Vector retrieval
  +-- Reranking
  +-- LLM generation
  +-- Response processing
```

### Important metrics

| Metric | Meaning |
|---|---|
| TTFT | Time Until First Token |
| Tokens/sec | Output generation speed |
| P50 | Median latency |
| P95 | 95% of requests finish within this latency |
| P99 | 99% of requests finish within this latency |
| Throughput | Requests or tokens handled per unit of time |
| Cache hit ratio | Percentage served without normal generation |

TTFT is important because a chat interface feels faster when text starts appearing immediately.

### Example breakdown

| Component | Time |
|---|---:|
| Authentication | 20 ms |
| Cache lookup | 10 ms |
| Query embedding | 100 ms |
| Vector retrieval | 80 ms |
| Reranking | 150 ms |
| LLM first token | 700 ms |
| LLM generation | 1,200 ms |
| Response processing | 40 ms |
| **Total** | **2,300 ms** |

These values are examples, not measured project performance.

LLM generation is often the largest delay. Optimizing SQL or a vector index alone may not make the whole request much faster.

### Common optimization strategies

| Problem | Possible solution |
|---|---|
| Slow embedding | Batch or cache embeddings |
| Slow retrieval | Tune indexes or improve metadata filters |
| Slow generation | Use a suitable smaller model or shorter context |
| High token cost | Shorten prompts and limit output |
| High concurrency | Use async I/O and bounded concurrency |
| Repeated questions | Use a safe semantic cache |
| Large uploads | Use background workers |
| Provider limits | Add rate limits and model routing |

## 10. Streaming and backpressure

Streaming sends output while the model is generating it.

```text
FastAPI streaming endpoint
          |
          v
    LLM provider
          |
          v
Token 1 --> user
Token 2 --> user
Token 3 --> user
Token 4 --> user
```

Streaming reduces perceived latency. It is especially useful for long answers.

**Backpressure** protects a slow consumer from being overwhelmed.

For example, if the model produces tokens faster than a phone can display them, the system should not create an unlimited in-memory queue.

Production streaming should:

- use bounded buffers;
- detect disconnected clients;
- cancel upstream work when supported;
- use request timeouts;
- limit concurrent streams;
- avoid blindly retrying after partial output.

## 11. Add async performance measurements

Create `services/performance_service.py`:

```python
import logging
import time
from functools import wraps

logger = logging.getLogger(__name__)


def measure_execution_time(operation_name: str):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            start_time = time.perf_counter()

            try:
                result = await func(*args, **kwargs)
                elapsed_ms = (
                    time.perf_counter() - start_time
                ) * 1000

                logger.info(
                    "AI operation completed",
                    extra={
                        "operation": operation_name,
                        "latency_ms": round(elapsed_ms, 2),
                        "status": "success",
                    },
                )
                return result

            except Exception:
                elapsed_ms = (
                    time.perf_counter() - start_time
                ) * 1000

                logger.exception(
                    "AI operation failed",
                    extra={
                        "operation": operation_name,
                        "latency_ms": round(elapsed_ms, 2),
                        "status": "failed",
                    },
                )
                raise

        return wrapper

    return decorator
```

This decorator is for async functions. Write a separate synchronous decorator for non-async functions.

Use actual measurement around embedding, retrieval, reranking, and generation:

```python
performance_report = {
    "embedding_latency_ms": 100,
    "retrieval_latency_ms": 80,
    "reranking_latency_ms": 150,
    "llm_latency_ms": 1900,
    "total_latency_ms": 2300,
    "input_tokens": 1200,
    "output_tokens": 350,
    "cache_hit": False,
}
```

Never put private prompts, credentials, document contents, or personal data in performance logs.

## 12. Design failures carefully

### If the vector database is unavailable

- return a clearly controlled degraded response;
- or use a validated fallback;
- do not pretend retrieval succeeded;
- alert the operations team;
- use bounded retries.

### If a document worker fails

- keep the original document;
- mark the job as failed or retrying;
- retry transient provider errors safely;
- use an idempotent indexing step;
- send repeatedly failing jobs to a dead-letter or failed-job area.

### If the LLM provider fails

- return a helpful error or fallback answer;
- route to a healthy provider if one is available;
- use timeouts and circuit breakers;
- avoid rapid retries that create a traffic storm.

## 13. Recommended project structure

```text
AIPlatformGateway/
|-- api/
|   |-- requests.py
|   |-- documents.py
|   |-- jobs.py
|   `-- health.py
|-- config/
|   |-- database.py
|   |-- redis_config.py
|   |-- llm_config.py
|   `-- vector_config.py
|-- services/
|   |-- rag_service.py
|   |-- vector_store.py
|   |-- embedding_service.py
|   |-- embedding_batch_service.py
|   |-- semantic_cache_service.py
|   |-- intelligent_model_router.py
|   `-- performance_service.py
|-- tasks/
|   |-- celery_app.py
|   `-- document_tasks.py
|-- schemas/
|-- models/
|-- tests/
|-- docs/
`-- main.py
```

## 14. Practice questions

### 1. Which pipeline should process large document uploads?

**Answer:** The background worker pipeline.

Document extraction and embedding are slow. Processing them separately prevents them from blocking interactive question requests.

### 2. What is vector sharding?

**Answer:** Distributing vector storage and query work across multiple database partitions or nodes.

### 3. What does TTFT measure?

**Answer:** Time to the first generated token.

### 4. What does semantic caching compare?

**Answer:** The meaning or similarity of questions, not just exact text.

### 5. What is one major semantic-cache risk?

**Answer:** Reusing an answer outside the correct tenant or authorization scope.

### 6. Why use embedding batches?

**Answer:** They reduce per-request overhead and can improve embedding throughput.

Batches must still respect provider limits.

### 7. What is quantization?

**Answer:** Reducing the precision of model weights to reduce memory use and potentially improve inference efficiency.

### 8. What does backpressure protect?

**Answer:** A slower consumer from being overwhelmed by a faster producer.

## 15. Advanced interview answers

### How would you scale RAG to 100 million vectors?

- partition and potentially shard vector data;
- use tenant metadata filters;
- separate ingestion and query services;
- batch embeddings;
- scale workers independently;
- monitor retrieval latency and recall;
- consider managed or distributed vector infrastructure.

### How do you support multiple LLM providers?

Use a common provider interface plus:

- a capability registry;
- provider health checks;
- timeouts;
- retries;
- circuit breakers;
- fallback rules;
- a model router.

### How do you improve RAG answer quality?

Improve:

- document extraction;
- chunking;
- metadata filters;
- retrieval;
- reranking;
- context construction;
- grounding evaluation.

Availability alone does not show whether answers are useful or accurate.

### How do you reduce AI infrastructure costs?

- route simple tasks to smaller models;
- cache repeated safe requests;
- shorten prompts and context;
- limit output tokens;
- batch embedding requests;
- scale GPU capacity to actual demand;
- optimize retrieval so fewer unneeded chunks are sent.

### How do you prevent cross-tenant data leakage?

- authenticate every request;
- determine tenant membership on the server;
- filter vector queries by tenant and user;
- enforce ownership in PostgreSQL;
- scope caches to authorization boundaries;
- test unauthorized cross-tenant access;
- audit sensitive access.

## 16. Day 39 assignment

Create `docs/DAY39_ADVANCED_AI_WORKLOAD_DESIGN.md`.

Your document should contain:

1. enterprise RAG architecture;
2. separate ingestion and query pipelines;
3. tenant-based vector isolation;
4. semantic caching design;
5. embedding batch processing;
6. model routing strategy;
7. GPU inference fundamentals;
8. latency measurement strategy;
9. cost optimization strategy;
10. failure-handling strategy.

### Implementation checklist

- [ ] Create `embedding_batch_service.py`
- [ ] Create `intelligent_model_router.py`
- [ ] Create semantic-cache function contracts
- [ ] Add `tenant_id` to document metadata design
- [ ] Design tenant-filtered retrieval
- [ ] Create `performance_service.py`
- [ ] Measure actual RAG pipeline latency
- [ ] Document the AI workload architecture

## Final takeaway

An AI Platform Engineer understands more than an LLM API call.

You must design the complete workload:

- document ingestion;
- vector storage and retrieval;
- tenant isolation;
- semantic caching;
- embedding throughput;
- model routing;
- GPU inference;
- streaming;
- performance monitoring;
- cost control;
- failure handling.

The most important design principle is:

> **Scale ingestion, retrieval, and generation independently.**
