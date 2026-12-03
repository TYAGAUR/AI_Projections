# Day 36: Design an Enterprise AI Platform

This guide explains Day 36 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

So far, you have learned many separate tools: FastAPI, PostgreSQL, Redis, Celery, Docker, Kubernetes, RAG, and AI provider APIs.

Today, you put them together into a design for one platform that many companies can use safely.

The goal is not to write every part of the platform today. The goal is to explain:

- what the system must do;
- how large it might be;
- what each part is responsible for;
- how customer data stays separate;
- how the system handles failures and costs.

## 1. Start by asking questions

Before drawing a design, understand the problem. Ask questions such as:

- How many companies will use the platform?
- How many users will each company have?
- Which AI providers are allowed?
- How many documents arrive each day?
- How large are those documents?
- Do companies need private knowledge bases?
- Are there rules about where data must be stored?
- How quickly should answers arrive?
- What is the budget?
- Which jobs must happen immediately, and which can run in the background?

Good questions show that you understand the needs of the business, not just the technology.

## 2. Functional and non-functional requirements

**Functional requirements** describe what the platform does:

- authenticate users;
- support multiple companies;
- manage approved AI models;
- route requests to models;
- answer AI questions;
- upload documents;
- search documents with RAG;
- process long jobs in the background;
- track usage and tokens;
- limit request rates;
- let admins manage users and settings;
- record important activity.

**Non-functional requirements** describe how well it should work:

- availability;
- response speed;
- scalability;
- security;
- reliability;
- monitoring;
- cost control;
- maintainability;
- backup and recovery.

Example targets from the lesson, not measured promises:

| Requirement | Example target |
|---|---|
| Availability | 99.9% monthly |
| Platform overhead latency | P95 below 1 second |
| Peak users | 500 concurrent users |
| Data protection | Tenant-level isolation |
| Reliability | Retry temporary failures |
| Cost control | Token budgets and quotas |

## 3. Estimate the workload

The lesson uses these example numbers:

- 10,000 registered users;
- 500 peak concurrent users;
- 200 AI requests per minute;
- 100 document uploads per hour.

These are assumptions for a design exercise, not actual traffic data.

### Average requests per second

```text
200 requests per minute / 60 seconds
= about 3.33 requests per second
```

If peak traffic is three times the average:

```text
3.33 x 3 = about 10 requests per second
```

Use this as an initial estimate, then test with realistic traffic.

### Requests per day

```text
200 requests/minute x 60 minutes x 24 hours
= 288,000 requests per day
```

This assumes the request rate stays constant all day.

### Token use per day

Assume each request uses:

- 1,000 input tokens;
- 500 output tokens.

Then:

```text
Input:  288,000 x 1,000 = 288 million tokens
Output: 288,000 x   500 = 144 million tokens
Total:                       432 million tokens per day
```

This shows why platforms need token tracking, quotas, model selection, and cost alerts.

### Document storage per day

Assume 100 uploads per hour and an average file size of 2 MB:

```text
100 x 24 = 2,400 documents per day
2,400 x 2 MB = about 4,800 MB, or 4.8 GB per day
```

This does not include backups, copies, metadata, or derived data.

### Why more FastAPI replicas may not help

The slow part might be:

- the LLM provider;
- PostgreSQL connections;
- the vector database;
- the job queue;
- embedding generation.

Adding API replicas can put even more pressure on those services.

## 4. High-level architecture

A possible design:

```text
Web, mobile, and API clients
              |
              v
DNS, WAF, load balancer, API gateway, TLS
              |
              v
FastAPI platform services
  |-- authentication and permissions
  |-- tenant and request management
  |-- usage tracking
  |-- document management
  `-- administration
              |
              v
AI orchestration
  |-- model router
  |-- prompt handling
  |-- caching and rate limits
  |-- LLM requests
  `-- RAG retrieval
              |
              +-- PostgreSQL: users, tenants, jobs, usage
              +-- Redis: cache, rate limits, queue support
              +-- Celery workers: document processing
              +-- Object storage: original files
              +-- Vector database: chunks and embeddings
              +-- LLM providers: answers and embeddings
              `-- Logs, metrics, and traces
```

The components can be separate services or grouped into a smaller number of modular services. Choose based on scale and the team's ability to operate them.

## 5. Control plane and data plane

This is a common system-design interview topic.

### Control plane

The control plane manages platform rules and settings:

- registering companies;
- creating API keys;
- deciding which models a company may use;
- setting quotas and billing rules;
- managing prompt versions.

### Data plane

The data plane handles live requests:

- receiving prompts;
- checking identity and permissions;
- applying quotas;
- choosing a model;
- retrieving documents;
- calling the model;
- returning the answer;
- recording usage.

```text
Control plane: decides the rules
Data plane: handles requests and follows the rules
```

Separating them lets administrators change policies without rebuilding the request-processing system.

## 6. Multi-tenant data safety

A **tenant** is a company or organization using the platform.

```text
AI platform
|-- Company A: HR users and documents
|-- Company B: Finance users and documents
`-- Company C: Operations users and documents
```

Company A must never be able to retrieve Company B's documents.

### Database isolation choices

| Strategy | How it works | Trade-off |
|---|---|---|
| Shared database | Same tables include a `tenant_id` | Lower cost, but every query needs strict filtering |
| Separate schema | Each tenant has a database schema | More separation, more management |
| Separate database | Each tenant has its own database | Stronger separation, higher cost and operations effort |

A common starting point is a shared database with `tenant_id` on every tenant-owned record.

Example tables:

```text
tenants:      id, name, status
tenant_users: id, tenant_id, email, role
documents:    id, tenant_id, filename, storage_key, status
jobs:         id, tenant_id, document_id, status
ai_requests:  id, tenant_id, user_id, model, token counts
usage_records:id, tenant_id, tokens, cost
```

Important safety rules:

- derive tenant identity from authenticated server-side credentials;
- never trust a `tenant_id` sent by the client as proof of access;
- check tenant ownership for every document, job, and request;
- apply tenant filters to vector searches;
- consider PostgreSQL Row-Level Security as an extra safeguard.

Example vector metadata:

```python
metadata = {
    "tenant_id": str(tenant_id),
    "user_id": str(user_id),
    "document_id": str(document_id),
    "filename": filename,
    "chunk_index": chunk_index
}
```

Search should include the authorized tenant:

```python
results = document_collection.query(
    query_embeddings=[query_embedding],
    n_results=top_k,
    where={"tenant_id": str(tenant_id)}
)
```

A database or vector filter is important, but it does not replace application authorization checks.

## 7. Two main request flows

### Synchronous AI question

The user waits for the answer:

1. Client sends a request.
2. API checks authentication, tenant, input, and rate limits.
3. Model router chooses an approved model.
4. AI service prepares the prompt and optional RAG context.
5. Provider generates a response.
6. Platform saves request and token information.
7. API returns the answer and request ID.

Example request:

```json
{
  "model": "fast",
  "prompt": "Explain microservices architecture",
  "max_output_tokens": 500
}
```

Example response:

```json
{
  "request_id": "req_12345",
  "status": "completed",
  "model": "selected-model",
  "answer": "Microservices architecture is...",
  "usage": {
    "input_tokens": 120,
    "output_tokens": 250,
    "total_tokens": 370
  }
}
```

The model name here is an example; a real response should identify the selected model.

### Model router

A model router selects an approved model based on:

- task type;
- capability;
- cost;
- response speed;
- provider availability;
- privacy rules.

Example policy:

| Task | Possible choice |
|---|---|
| Simple classification | Fast, lower-cost model |
| Summarization | General-purpose model |
| Complex reasoning | Higher-capability model |
| Embeddings | Embedding model |
| Sensitive data | Only an approved provider |

Do not let clients send any arbitrary provider model name. The server should use a controlled model registry and permission rules.

### Asynchronous document ingestion

Large uploads should not keep an HTTP request open while the file is processed:

```text
Upload file
    |
    v
Validate and save to object storage
    |
    v
Create PostgreSQL job
    |
    v
Send small job reference to Celery queue
    |
    v
Worker extracts text, chunks, and creates embeddings
    |
    v
Save vectors and update job status
```

The queue message should contain a job ID or object-storage key, not the whole PDF.

Queues help because they:

- let the API respond quickly;
- control worker concurrency;
- allow retries;
- let API servers and workers scale independently.

A database update and queue publish are not automatically one atomic operation. A transactional outbox can prevent a saved job from being lost if publishing to the queue fails.

## 8. Scaling, reliability, and costs

| Component | How it may scale |
|---|---|
| FastAPI | Add replicas |
| PostgreSQL | Pool connections, tune queries, consider read replicas |
| Redis | Plan memory, throughput, and availability |
| Celery workers | Scale using queue depth and wait time |
| Vector database | Tune indexes and capacity |
| Object storage | Use managed scalable storage |
| LLM provider | Respect quotas and control concurrency |

Useful reliability patterns:

- **Timeout:** stop waiting too long.
- **Retry with backoff:** retry temporary failures carefully.
- **Circuit breaker:** pause calls to a failing provider.
- **Bulkhead:** limit how much work uses one resource.
- **Rate limit:** restrict excessive requests.
- **Cache:** reuse safe results.
- **Idempotency:** avoid duplicate effects when work repeats.
- **Queue:** move long tasks out of the web request.
- **Health checks:** detect unhealthy services.

If an LLM provider returns HTTP 429:

1. respect `Retry-After`;
2. retry only a limited number of times;
3. use backoff and jitter;
4. reduce concurrency if needed;
5. use a fallback only if the other provider is approved;
6. return a clear error if there is no safe alternative.

Do not send confidential tenant data to a fallback provider unless policy permits it.

### Manage cost

AI platform costs include:

- input and output tokens;
- embedding generation;
- vector database storage and queries;
- PostgreSQL and Redis;
- workers;
- object storage;
- monitoring and network traffic.

Useful controls:

- per-tenant token quotas;
- model selection based on task difficulty;
- input and output limits;
- safe caching;
- embedding batches;
- retention rules;
- alerts for unusual usage.

Example calculation:

```text
100,000 requests per day
1,000 input tokens each = 100 million input tokens
500 output tokens each = 50 million output tokens
```

If input costs `Pi` per million tokens and output costs `Po` per million:

```text
Daily cost = 100 x Pi + 50 x Po
```

Actual prices depend on the provider and model.

## 9. Low-level design and API examples

A growing codebase might be organized like:

```text
AIPlatformGateway/
|-- api/
|   |-- auth.py
|   |-- tenants.py
|   |-- users.py
|   |-- requests.py
|   |-- documents.py
|   |-- jobs.py
|   |-- models.py
|   `-- admin.py
|-- config/
|-- models/
|-- schemas/
|-- services/
|-- tasks/
|-- tests/
|-- deployment/
|-- main.py
|-- requirements.txt
`-- Dockerfile
```

This is a logical example. You do not need to create every file today.

Possible versioned endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/v1/auth/token` | Sign in |
| `GET` | `/v1/tenants/me` | Get current tenant |
| `POST` | `/v1/ai/completions` | Ask an AI model |
| `GET` | `/v1/ai/usage` | View usage |
| `GET` | `/v1/models` | List permitted models |
| `POST` | `/v1/documents` | Upload a document |
| `GET` | `/v1/documents/{id}` | Get document details |
| `POST` | `/v1/rag/query` | Ask about documents |
| `GET` | `/v1/jobs/{id}` | Check background job status |

Versioned routes help change the API later without immediately breaking older clients.

## 10. How to answer a system-design interview question

Do not start by listing technologies. Follow this order:

1. Clarify requirements and assumptions.
2. Estimate traffic, tokens, and storage.
3. Draw the high-level architecture.
4. Explain the control plane and data plane.
5. Explain tenant isolation.
6. Walk through a synchronous AI request.
7. Walk through asynchronous document processing.
8. Explain caching and model routing.
9. Discuss scaling, reliability, and failure handling.
10. Discuss security, monitoring, and cost.
11. Explain the trade-offs of your design.

For each technology, explain what problem it solves and what it costs or makes more complicated.

## 11. Trade-offs to discuss

Examples:

- Shared database is cheaper, but tenant filtering must be correct everywhere.
- Separate databases isolate customers more strongly, but cost more to operate.
- Caching reduces latency and cost, but needs invalidation and privacy-safe keys.
- Retries can recover temporary errors, but too many retries can overload a provider.
- More workers clear queues faster, but can overwhelm databases and provider quotas.
- A managed vector service reduces operations work, but adds provider cost and dependence.
- Stronger availability targets improve reliability, but usually cost more.

There is not one perfect design. Choose based on requirements.

## 12. Practical assignment

Create a system-design document in your project, for example:

```text
docs/DAY36_SYSTEM_DESIGN.md
```

Suggested sections:

1. Business problem
2. Functional requirements
3. Non-functional requirements
4. Capacity calculations
5. High-level architecture
6. Control plane and data plane
7. Tenant isolation
8. Database design
9. AI request flow
10. Document ingestion flow
11. Reliability
12. Observability
13. Cost controls
14. Trade-offs

Checklist:

- [ ] Listed at least eight functional requirements.
- [ ] Listed at least six non-functional requirements.
- [ ] Calculated average and peak requests per second.
- [ ] Estimated daily token use.
- [ ] Drew the architecture.
- [ ] Explained control plane and data plane.
- [ ] Designed tenant isolation.
- [ ] Listed at least eight API endpoints.
- [ ] Explained synchronous and asynchronous flows.
- [ ] Documented at least five trade-offs.

## 13. Interview practice questions

1. Why use one central AI platform instead of separate integrations in every department?
2. How do you stop Company A from finding Company B's documents?
3. Why use Celery for document ingestion instead of processing everything in FastAPI?
4. What do you do when an LLM provider returns HTTP 429?
5. What would you investigate if adding FastAPI replicas did not make the system faster?

## What comes next: Day 37

Day 37 covers distributed system design:

- API gateways and microservices;
- communication between services;
- database scaling, partitioning, and replication;
- consistency;
- event-driven architecture;
- failure handling.

The main skill for Day 36 is explaining not only which technology you chose, but why it fits the problem and what trade-offs it introduces.
