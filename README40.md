# Day 40: Distributed AI Systems and Multi-Tenant Platforms

This guide explains Day 40 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

A production AI platform is more than an API that calls an LLM. It may serve many companies at the same time, have several services, process documents in the background, and keep accurate records of usage and billing.

Today, you will learn how to:

- choose between a modular monolith and microservices;
- isolate every tenant's data;
- connect APIs and background workers;
- design reliable events;
- avoid duplicate work;
- track usage and enforce quotas.

The main principle is:

> **Establish trusted tenant identity once, then carry it through every database query, search, cache, job, and usage record.**

## 1. Modular monolith or microservices?

### Modular monolith

A modular monolith is one application with separate internal sections.

```text
AIPlatformGateway
  |-- Authentication
  |-- Request Management
  |-- RAG
  |-- Document Processing
  |-- Model Routing
  |-- Usage Tracking
  `-- Monitoring
```

The modules may be separate Python folders or packages, but they run as one deployable application.

Advantages:

- easier to develop and debug;
- fewer network calls;
- simpler local setup;
- easier database transactions;
- suitable for a small team.

Disadvantages:

- modules can become tightly coupled;
- one deployment updates the whole application;
- one component may be difficult to scale alone;
- a heavy workload can affect other modules.

### Microservices

Microservices are separate deployable applications organized around business capabilities.

```text
             API Gateway
                  |
      +-----------+-----------+
      |           |           |
      v           v           v
 Authentication  AI API   Document API
      |           |           |
      v           v           v
  Database     Model Router  Queue
                  |           |
                  v           v
             LLM Providers  Workers
```

Each service can have its own deployment, scaling policy, team, and data ownership.

Split a module into a service only for a clear reason:

- independent scaling;
- independent releases;
- separate ownership by teams;
- stronger security boundaries;
- different reliability requirements;
- a resource-heavy workload such as document ingestion.

Do not create microservices only because a project has many files. Microservices add network failures, distributed tracing, deployment coordination, and consistency problems.

### A practical decision

Start with a modular monolith unless a measurable problem or team boundary requires something different.

For the current project, a good first split is document processing:

- API servers handle interactive requests;
- workers handle slow document ingestion;
- the queue connects them.

## 2. What is a tenant?

A **tenant** is a customer or organization using a shared platform.

Examples:

- Tenant A: ABC Bank;
- Tenant B: XYZ Insurance;
- Tenant C: PQR Logistics.

Each tenant has:

- users;
- documents;
- AI requests;
- caches;
- models;
- quotas;
- billing records.

The platform must stop Tenant A from reading Tenant B's information.

## 3. Tenant data models

There are three common approaches.

| Model | How it works | Trade-off |
|---|---|---|
| Shared database and shared tables | Every record contains a tenant ID | Efficient, but isolation must be enforced carefully |
| Shared database and separate schemas | One schema per tenant | More separation, more operations |
| Separate database per tenant | Each tenant has a dedicated database | Strong isolation, higher cost |

### Shared-table example

```text
users
  id
  tenant_id
  email

documents
  id
  tenant_id
  owner_user_id
  filename

ai_requests
  id
  tenant_id
  user_id
  model
  status
```

A regulated or high-value customer may receive a dedicated database or deployment. Most customers can share infrastructure while remaining isolated through authorization and data filters.

## 4. Never trust a client-supplied tenant ID

This pattern is unsafe:

```python
# Unsafe: the browser might choose someone else's tenant ID.
tenant_id = request.query_params["tenant_id"]
```

A user could change this value manually.

Instead, derive tenant identity from authentication and tenant membership.

```python
from fastapi import Depends, HTTPException, status

from api.auth import get_current_user


class TenantContext:
    def __init__(self, tenant_id: int, user_id: int):
        self.tenant_id = tenant_id
        self.user_id = user_id


def get_tenant_context(
    current_user=Depends(get_current_user),
):
    tenant_id = getattr(current_user, "tenant_id", None)

    if tenant_id is None:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="User is not associated with a tenant.",
        )

    return TenantContext(
        tenant_id=tenant_id,
        user_id=current_user.id,
    )
```

If a user belongs to several tenants, use a server-side membership table and a verified selected-tenant value. A database migration may be needed to add tenant membership to your existing user model.

## 5. Make every data query tenant-aware

Unsafe:

```python
request_record = (
    db.query(AIRequestRecord)
    .filter(AIRequestRecord.id == request_id)
    .first()
)
```

Safer:

```python
request_record = (
    db.query(AIRequestRecord)
    .filter(
        AIRequestRecord.id == request_id,
        AIRequestRecord.tenant_id
        == tenant_context.tenant_id,
    )
    .first()
)
```

The tenant condition should be part of the database query, not a check that developers might forget later.

Apply tenant restrictions to:

- documents;
- jobs;
- request history;
- cached responses;
- vector search results;
- object storage;
- usage records;
- administrator operations.

## 6. Tenant isolation is a set of layers

```text
Authenticated user
       |
       v
Verified tenant membership
       |
       v
Tenant-scoped API
       |
       v
Tenant-scoped database query
       |
       v
Tenant-filtered vector search
       |
       v
Tenant-scoped cache
       |
       v
Tenant-aware logs and usage
```

Do not rely on just one layer. Enforce authorization throughout the complete request.

For RAG:

1. verify tenant membership;
2. filter vector records by tenant;
3. verify document ownership in PostgreSQL;
4. include tenant scope in cache keys;
5. test cross-tenant access attempts;
6. prevent tenant data from appearing in logs.

## 7. API gateway

An **API gateway** is the entry point for client requests.

```text
Client
  |
  v
API Gateway
  |
  +--> Authentication
  +--> AI request service
  +--> Document service
  `--> Usage service
```

An API gateway may provide:

- authentication enforcement;
- rate limiting;
- request routing;
- TLS termination;
- request size limits;
- API versioning;
- basic request logging.

Business rules should usually stay in domain services rather than in the gateway.

A FastAPI application can act as a gateway in a small system. A larger deployment may use an ingress controller or dedicated gateway in front of several services.

## 8. Synchronous communication

With **synchronous** communication, the caller waits for a response.

```text
Service A -- request --> Service B
Service A <-- response -- Service B
```

Use it when the caller needs the result immediately:

- validate access;
- retrieve request history;
- execute a short AI request;
- check model health.

Protect synchronous calls with:

- timeouts;
- bounded retries;
- circuit breakers;
- request-size limits;
- authentication between services.

## 9. Asynchronous communication

With **asynchronous** communication, the caller sends work and continues without waiting.

```text
API
 |
 v
Queue
 |
 v
Worker
 |
 v
Process job
 |
 v
Save result
```

Use it for:

- document ingestion;
- embedding jobs;
- batch evaluation;
- usage aggregation;
- long reports.

For a long-running HTTP request, consider returning a job ID:

```text
POST /documents
  |
  v
202 Accepted
  |
  v
job_id = "job_1001"
```

The client can poll or receive a completion event.

An `async def` FastAPI endpoint is not automatically asynchronous business processing. If it waits for a slow model response before completing, the HTTP request remains open.

## 10. Events and commands

An **event** records that something happened.

Examples:

```text
document.uploaded
document.processing.completed
ai_request.completed
ai_request.failed
usage.recorded
```

A **command** requests an action:

```text
Process this document.
```

An event states a fact:

```text
This document was uploaded.
```

### Event-driven AI platform

```text
Document API
      |
      v
Object Storage
      |
      v
Document Uploaded Event
      |
      v
Queue
      |
      v
Document Worker
      |
      +--> Vector Database
      `--> Job Database
      |
      v
document.processing.completed
```

That event can trigger notifications, status updates, usage records, analytics, or evaluation jobs.

## 11. Document event payload

Put a small reference to the document in the queue, not the complete file.

```python
document_event = {
    "event_id": "evt_123",
    "event_type": "document.uploaded",
    "tenant_id": 42,
    "document_id": "doc_101",
    "object_key": "tenant-42/doc-101/source.pdf",
    "created_at": "2026-12-03T12:00:00Z",
}
```

The worker:

1. verifies that it is allowed to process the document;
2. downloads the file from object storage using the authorized object key;
3. extracts and chunks text;
4. creates embeddings;
5. inserts or updates vectors;
6. updates job status.

Large document payloads increase queue load and make retries expensive.

## 12. Queues do not guarantee exactly-once delivery

A queue can deliver the same message more than once. A worker might finish processing but fail before acknowledging the message.

Design for **at-least-once** delivery.

An **idempotent** operation is safe to repeat.

For document indexing:

```text
chunk ID = document_id + ":" + chunk_index
```

If the event is delivered twice:

- both deliveries use the same stable chunk IDs;
- an upsert updates the record instead of creating a duplicate;
- no duplicate copy of the document result is created.

For usage events:

- use a unique event ID;
- enforce a database uniqueness constraint;
- aggregate only after deduplication.

Store processed event IDs or track durable job states for duplicate-event detection.

## 13. Transactional outbox pattern

Suppose a request does this:

1. writes a job to PostgreSQL;
2. commits the database transaction;
3. publishes a queue message;
4. Redis or the message broker becomes unavailable.

The database says the job exists, but no worker receives it.

The **transactional outbox** pattern solves this:

```text
Single PostgreSQL transaction
  |
  +-- Insert job
  |
  +-- Insert outbox event
  |
  v
Commit both together
  |
  v
Outbox publisher
  |
  v
Queue
  |
  v
Worker
```

The job and outbox event are committed together. A separate publisher retries the event until the broker accepts it.

This is more reliable than publishing immediately after a database commit.

## 14. Tenant usage tracking

An enterprise AI platform should record:

- tenant;
- request;
- provider;
- model;
- input tokens;
- output tokens;
- status.

Example:

```python
usage_record = {
    "tenant_id": 42,
    "request_id": "req_1001",
    "provider": "openai",
    "model": "configured-model-name",
    "input_tokens": 1200,
    "output_tokens": 350,
    "status": "completed",
}
```

Use the model actually selected by your model router.

### Usage ledger

A **usage ledger** is a durable collection of usage events.

Avoid changing only one mutable total:

```python
tenant.total_tokens += request_tokens
```

A redelivered event could add it twice.

Instead:

1. store a unique usage event;
2. prevent duplicate event IDs;
3. aggregate events into billing or reporting tables.

## 15. Quotas

Common quota types:

| Quota | Example |
|---|---|
| Request quota | 1,000 requests per day |
| Token quota | 2 million tokens per month |
| Concurrency quota | 10 simultaneous requests |
| Document quota | 5,000 documents |
| Spend quota | A monthly spending limit |

Enforce quotas at appropriate stages:

- check request and concurrency limits before model generation;
- record actual token usage after provider response;
- record partial usage for cancelled or failed streaming requests if your billing rules require it;
- explain in your product rules whether retries count.

## 16. Usage and billing architecture

```text
AI request
    |
    v
Model provider
    |
    v
Response and usage
    |
    v
Usage event
    |
    v
Usage ledger
    |
    +--> Quota enforcement
    +--> Billing aggregation
    `--> Tenant dashboard
```

A completed request may have a provider response but no complete payment or accounting step. Billing should define:

- whether failed requests count;
- whether cancelled requests count;
- whether retries count;
- how partial streaming responses are counted;
- how taxes and provider discounts are handled.

## 17. Tenant usage response schema

Create `schemas/tenant_usage_schema.py`:

```python
from pydantic import BaseModel, Field


class TenantUsageResponse(BaseModel):
    tenant_id: int
    request_count: int = Field(ge=0)
    input_tokens: int = Field(ge=0)
    output_tokens: int = Field(ge=0)
    total_tokens: int = Field(ge=0)
```

This response schema does not provide authorization. It is only data validation.

## 18. Tenant usage endpoint

Create `api/tenant_usage.py`:

```python
from fastapi import APIRouter, Depends

from schemas.tenant_usage_schema import TenantUsageResponse
from services.tenant_service import get_tenant_context

router = APIRouter(
    prefix="/tenant",
    tags=["Tenant Usage"],
)


@router.get(
    "/usage",
    response_model=TenantUsageResponse,
)
def get_usage(
    tenant_context=Depends(get_tenant_context),
):
    # 1. Query usage records for tenant_context.tenant_id.
    # 2. Restrict them to the requested time range.
    # 3. Count completed and failed requests according to policy.
    # 4. Sum input and output tokens.
    # 5. Return zero values when no usage exists.
    raise NotImplementedError(
        "Connect this route to the usage database."
    )
```

Do not register this route as working until the tenant context and database query exist.

## 19. Tenant isolation tests

Create `tests/test_tenant_isolation_design.py` with these cases:

1. Tenant A can retrieve its own document.
2. Tenant A cannot retrieve Tenant B's document.
3. Tenant A cannot retrieve Tenant B's job.
4. Tenant A cannot read Tenant B's usage.
5. Tenant A's cache entry cannot be returned to Tenant B.
6. A user cannot select a tenant they are not a member of.

For each test, verify:

- the expected HTTP status;
- no sensitive record is returned;
- no sensitive operation is performed;
- the audit record contains the correct tenant context.

## 20. Interview practice

### Q1: When should you choose a modular monolith?

When a team is small or requirements are changing and independent scaling or deployment does not provide enough benefit to justify distributed services.

### Q2: What is a tenant?

A customer or organization that uses a shared platform with isolated users, data, configuration, usage, and billing.

### Q3: How do you prevent cross-tenant data leakage?

Derive tenant context from verified authentication and membership. Then apply it to database queries, vector searches, caches, object storage, jobs, logs, and usage records.

### Q4: Why process documents asynchronously?

Document ingestion can be slow and resource-intensive. A queue allows immediate job acknowledgement, retries, status tracking, and independent worker scaling.

### Q5: What is idempotency?

Repeating an operation does not create duplicate business effects.

### Q6: What is the transactional outbox?

A database pattern that stores a business change and an event in the same transaction. A publisher then reliably sends the event to the message broker.

### Q7: What should a document queue contain?

Usually a small document reference and required metadata. The full document should remain in object storage.

### Q8: What is the difference between a command and an event?

A command requests an action. An event records that something happened.

### Q9: How would you design tenant billing?

Store usage events containing tenant, request, model, and token information. Make event processing idempotent, aggregate billing periods, and define rules for failures and retries.

### Q10: How should you split a current AI platform?

Start with clear modules and measure bottlenecks. Extract document processing first because it has a different workload from interactive API requests. Extract other services only when independent scaling or ownership has a clear benefit.

### Q11: What happens if a worker receives the same event twice?

Use stable identifiers, idempotent processing, durable job states, and duplicate-event detection. The worker must not duplicate vectors or usage.

### Q12: How do you prevent duplicate usage after redelivery?

Use unique usage event IDs plus a database uniqueness constraint or equivalent deduplication mechanism.

## 21. Day 40 assignment

Create `docs/DAY40_DISTRIBUTED_MULTI_TENANT_ARCHITECTURE.md`.

Include:

1. modular monolith versus microservices decision;
2. tenant data model;
3. tenant authentication and membership flow;
4. tenant-scoped database and vector retrieval;
5. synchronous versus asynchronous operations;
6. document event payload;
7. idempotency strategy;
8. transactional outbox design;
9. tenant usage ledger;
10. tenant quotas and billing flow.

### Implementation checklist

- [ ] Document modular monolith versus microservices trade-offs
- [ ] Design tenant membership and context resolution
- [ ] Add `tenant_id` to the data-model design
- [ ] Specify tenant-scoped database and vector queries
- [ ] Document the document-upload event
- [ ] Explain idempotent worker processing
- [ ] Describe the transactional outbox pattern
- [ ] Design tenant usage and quota records
- [ ] Write six tenant-isolation test cases
- [ ] Create the Day 40 architecture document

## Knowledge check

1. **Good reason to create a microservice?** Independent scaling or ownership.
2. **Where should tenant identity come from?** Verified authentication and membership context.
3. **Why make document workers idempotent?** Queues may deliver messages more than once.
4. **What does the transactional outbox solve?** The gap between committing data and reliably publishing an event.
5. **What should a document queue usually contain?** A small document reference and metadata.
6. **How do you avoid duplicate usage?** Unique event IDs and deduplication.
7. **Who should enforce document access?** Server-side authorization and tenant-scoped data access.
8. **Event or command?** A command requests an action; an event records something that happened.

## Final takeaway

A production AI platform is a distributed system with:

- trusted tenant identity;
- tenant data isolation;
- appropriate service boundaries;
- synchronous and asynchronous communication;
- reliable events;
- idempotent workers;
- usage accounting;
- quota and billing controls.

The key design principle is:

> **Set tenant identity and authorization at the platform boundary, then carry that trusted context through every database query, vector search, cache, job, and usage record.**
