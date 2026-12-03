# Day 42: Design an Enterprise AI Platform End to End

This guide explains the Day 42 system-design capstone in simple words. It is written for a 15-year-old learner.

## The big idea

Day 42 combines everything from Days 36–41.

Our sample platform is called **AIPlatformGateway**. It allows enterprise customers to:

1. sign in;
2. upload PDF, DOCX, and TXT documents;
3. process documents in the background;
4. ask questions about permitted documents;
5. receive answers with source citations;
6. manage users and usage;
7. create security audit records.

The goal is not just to draw a diagram. The goal is to explain:

- what the system must do;
- how data moves;
- how customers stay isolated;
- what happens when components fail;
- how the platform scales;
- how it stays secure;
- how costs and latency are controlled.

## 1. Start by asking questions

Do not begin an interview by naming tools.

First clarify:

- how many users and tenants;
- how many documents;
- how many simultaneous requests;
- required P95 latency;
- required availability;
- which countries data may be stored in;
- required compliance rules;
- whether there are existing systems.

### Example practice assumptions

These values are examples, not measured requirements:

| Item | Example |
|---|---:|
| Enterprise tenants | 100 |
| Registered users | 10,000 |
| Peak concurrent users | 1,000 |
| Daily uploads | 50,000 |
| Typical document size | 10 MB |
| Query P95 target | Under 5 seconds |
| Document processing | Seconds to minutes |

In an interview, confirm or replace these assumptions. A real system may need very different limits.

## 2. Separate functional and non-functional requirements

### Functional requirements

- users authenticate and belong to one or more tenants;
- users upload supported documents;
- documents are processed asynchronously;
- users ask questions about authorized documents;
- answers include source citations;
- administrators manage users, roles, quotas, and access;
- the platform records usage and security events.

### Non-functional requirements

- tenant data remains isolated;
- API servers and workers scale independently;
- accepted jobs are not lost after temporary failures;
- query latency and answer quality meet agreed targets;
- sensitive data is protected in storage, network traffic, logs, and caches;
- the platform supports monitoring, recovery, and controlled deployments.

## 3. Control plane and data plane

Divide the platform into two responsibilities.

### Control plane

The control plane manages configuration and policy:

- tenant and user management;
- roles and permissions;
- model configuration;
- quotas and billing rules;
- security policies;
- audit configuration.

### Data plane

The data plane performs customer workloads:

- document uploads;
- extraction and embedding;
- retrieval;
- model calls;
- usage recording.

```text
                     CONTROL PLANE
       +----------------------------------------+
       | Tenant, user, role and policy management|
       | Model configuration and routing       |
       | Quotas, billing and admin APIs         |
       | Security and audit configuration       |
       +-------------------+--------------------+
                           |
                           v
Clients --> API Gateway --> FastAPI API
                               |
               +---------------+---------------+
               |               |               |
               v               v               v
          PostgreSQL         Redis       Object Storage

                         DATA PLANE
       +----------------------------------------+
       | Upload -> Queue -> Workers -> Vector DB |
       | Query -> AuthZ -> Cache -> Retrieve    |
       |       -> Rerank -> LLM -> Citations    |
       +----------------------------------------+
```

## 4. Choose where data belongs

| Storage | Good for |
|---|---|
| PostgreSQL | Users, tenants, memberships, document metadata, jobs, usage ledger, audit events |
| Object storage | Original PDF, DOCX, and TXT files |
| Redis | Cache, rate limits, coordination, short-lived state |
| Queue | Durable background-job delivery |
| Vector database | Chunk embeddings and metadata |
| LLM provider | Answer generation and embeddings |

Do not store original large documents inside PostgreSQL. Do not store vector embeddings only inside local application memory.

## 5. Document-ingestion pipeline

Document processing can take too long for an interactive HTTP request. It should run asynchronously.

```text
Client requests upload authorization
             |
             v
API authenticates user and checks permissions
             |
             v
Create document record: UPLOADING
             |
             v
Client uploads file to object storage
             |
             v
API verifies upload and stores object reference
             |
             v
Create job and outbox record
             |
             v
Outbox publisher sends queue event
             |
             v
Worker extracts text
             |
             v
Worker chunks text
             |
             v
Worker creates embeddings in batches
             |
             v
Worker writes tenant-scoped vectors
             |
             v
Document becomes READY
```

### Document state machine

```text
UPLOADING
   |
   v
QUEUED --> PROCESSING --> READY
               |
               +--> RETRY_PENDING --> PROCESSING
               |
               `--> FAILED
```

Important rules:

- store files in object storage;
- store metadata and processing state in PostgreSQL;
- queue identifiers and object references, not complete documents;
- use bounded embedding batches;
- make workers idempotent;
- keep document versions or content hashes;
- use a transactional outbox or reliable publisher;
- use retry limits and a failed-job review process;
- do not repeatedly retry permanent errors such as unsupported file types.

## 6. Why retries need idempotency

Queues may deliver the same event more than once.

For example, a worker can finish indexing and crash before acknowledging the message. The queue may deliver it again.

One safe design uses stable chunk IDs:

```text
document_id + ":" + chunk_index
```

An upsert updates the same chunk instead of creating a duplicate chunk.

Idempotency prevents:

- duplicate vector records;
- duplicate usage events;
- duplicate status changes;
- duplicate notifications.

## 7. Transactional outbox

Suppose the API:

1. stores a processing job in PostgreSQL;
2. commits the database transaction;
3. attempts to publish a queue message;
4. the queue is unavailable.

The database says the job is queued, but no worker receives it.

The transactional outbox stores both items in one transaction:

```text
PostgreSQL transaction
  |-- insert processing job
  `-- insert outbox event
         |
         v
      commit
         |
         v
Outbox publisher
         |
         v
       queue
         |
         v
       worker
```

The publisher retries failed delivery. The job and event are not committed separately.

## 8. RAG query pipeline

```text
Client question
      |
      v
Authenticate user
      |
      v
Resolve tenant and document permissions
      |
      v
Validate request and enforce quota
      |
      v
Tenant-scoped cache lookup
      |
      +-- cache miss
      v
Create query embedding
      |
      v
Mandatory tenant and document filters
      |
      v
Optional reranking
      |
      v
Build bounded context
      |
      v
Select and call LLM
      |
      v
Validate answer and citations
      |
      v
Record usage and audit metadata
      |
      v
Return answer and sources
```

Every one of these steps needs a timeout and measurable status.

### Retrieval rules

- retrieve only authorized documents;
- apply tenant and document filters inside vector retrieval;
- do not retrieve then filter after the model has seen private text;
- rerank only when its quality benefit justifies extra latency;
- limit context size;
- return “insufficient evidence” when the documents do not support an answer;
- treat retrieved text as untrusted.

Uploaded documents can contain prompt-injection instructions. Application code must enforce authorization and tool safety.

## 9. Cache design

A cache key must include enough scope information to prevent leakage.

Consider including:

- tenant ID;
- authorization scope;
- normalized question;
- permitted document IDs;
- document versions;
- model name;
- prompt version;
- retrieval configuration.

Semantic similarity is not authorization.

Two questions can look similar while belonging to different tenants or users. A semantically similar answer must never cross an authorization boundary.

## 10. Tenant isolation

Tenant identity must come from verified authentication and membership. It must not come from a client-supplied tenant ID.

Enforce isolation at every layer:

```text
Verified identity
       |
       v
Tenant membership
       |
       v
Tenant-scoped API
       |
       v
Tenant-filtered database query
       |
       v
Tenant-filtered vector query
       |
       v
Tenant-scoped cache
       |
       v
Tenant-aware logs and usage
```

Every vector should carry metadata such as:

- tenant ID;
- document ID;
- document version;
- chunk ID.

Test these cases:

- tenant A can access its own document;
- tenant A cannot access tenant B's document;
- tenant A cannot read tenant B's jobs;
- tenant A cannot read tenant B's usage;
- tenant A cannot receive tenant B's cache entry;
- a user cannot select an unverified tenant.

## 11. Core data model

| Entity | Purpose |
|---|---|
| tenants | Customer organizations |
| users | User accounts |
| tenant_memberships | User-to-tenant relationship and role |
| documents | Metadata, owner, status, version, object reference |
| processing_jobs | Job state, attempts, errors, timestamps |
| document_chunks | Optional relational chunk metadata |
| usage_ledger | Deduplicated token and request usage |
| audit_events | Security-relevant activity |

## 12. Example API surface

```text
POST   /v1/documents/upload-intent
POST   /v1/documents/{document_id}/complete
GET    /v1/documents/{document_id}
DELETE /v1/documents/{document_id}

POST   /v1/queries
GET    /v1/queries/{query_id}

GET    /v1/usage
GET    /v1/admin/audit-events
```

Define for every endpoint:

- authentication requirement;
- authorization rule;
- request schema;
- response schema;
- success status;
- error codes;
- idempotency behavior;
- quota behavior.

## 13. Failure handling

| Failure | Expected behavior |
|---|---|
| LLM timeout | Retry only transient errors; optionally route to an approved fallback |
| Vector database unavailable | Return a controlled error; never answer without required retrieval |
| Queue unavailable | Persist job and outbox state; retry publication |
| Worker crash | Another worker or retry can claim the job |
| Redis unavailable | Fall back only if safe; preserve quota and isolation controls |
| PostgreSQL unavailable | Fail requests requiring authoritative state |
| Object storage unavailable | Reject or defer upload completion |

### Timeout, retry and circuit-breaker rules

- set explicit database, vector, provider, and HTTP timeouts;
- retry only transient failures;
- use bounded attempts and exponential backoff;
- add jitter to prevent traffic storms;
- use circuit breakers;
- do not blindly retry a partially streamed response;
- expose retry behavior through metrics and logs.

## 14. High availability and recovery

For every critical service, define:

- backup frequency;
- backup retention;
- point-in-time recovery;
- replication;
- RPO;
- RTO.

**RPO** is the maximum acceptable lost-data period.

**RTO** is the maximum acceptable service downtime.

Do not invent an RPO or RTO. Agree on them with the business and verify they can be achieved.

## 15. Scaling strategy

Scale components independently.

| Component | Scaling approach |
|---|---|
| FastAPI API | Multiple stateless replicas behind a load balancer |
| Ingestion workers | Scale from queue depth and oldest-job age |
| Embeddings | Batch requests and bound concurrency |
| Vector database | Partition or shard and enforce tenant filters |
| PostgreSQL | Pool connections and add indexes; use replicas appropriately |
| Redis | Monitor memory, eviction, latency, and availability |
| LLM calls | Route models and enforce concurrency and provider limits |

### Local Chroma warning

A local persistent Chroma directory is useful for learning or a single development instance.

It is not automatically safe as a shared production vector database for multiple replicas with independent writers. Production needs a shared or managed vector service that supports concurrency and recovery.

## 16. Security and data governance

Security must exist throughout the request, not only at the API boundary.

### Authentication and authorization

- validate identity tokens;
- resolve tenant membership and roles server-side;
- check document access before retrieval and deletion;
- give services least-privilege credentials;
- separate administrator permissions from ordinary user permissions.

### Prompt injection

- treat documents and retrieved text as untrusted;
- do not allow document text to override system policy;
- never give a model unrestricted tool or credential access;
- validate tool arguments against schemas;
- re-check authorization before tool execution;
- require confirmation for high-impact actions.

### Deletion lifecycle

Deleting a document may require removing:

1. the original object;
2. extracted text;
3. temporary files;
4. chunk rows;
5. vectors;
6. cached answers;
7. derived artifacts;
8. queued or failed job artifacts;
9. backup copies according to retention policy.

Partial deletion should be observable and resumable.

### Audit records

Capture:

- actor;
- tenant;
- action;
- resource;
- timestamp;
- outcome;
- request or correlation ID.

Do not log passwords, tokens, private documents, or unnecessary prompts.

## 17. Observability and SLOs

Monitor service behavior and AI behavior.

### Service metrics

- request rate;
- error rate;
- P50/P95/P99 latency;
- queue depth;
- oldest-job age;
- worker success and retry rates;
- database connection-pool use;
- cache hit rate;
- provider errors and rate limits.

### AI metrics

- time to first token;
- tokens per second;
- input and output tokens;
- provider cost;
- retrieval latency;
- retrieval relevance;
- citation validity;
- answer-quality evaluations;
- refusal and insufficient-evidence rates.

### Example SLOs

These are illustrative:

- 99.9% monthly availability for core API operations;
- P95 query latency below 5 seconds for a defined request class;
- 95% of normal document jobs complete within an agreed window.

An SLO should define:

- measurement window;
- included traffic;
- exclusions;
- alert thresholds;
- error budget.

## 18. Cost controls

AI costs include embeddings, generation, storage, retries, and worker processing.

Use:

- tenant quotas and rate limits;
- token budgets;
- model routing;
- embedding reuse for unchanged document versions;
- tenant-aware caches;
- bounded context;
- maximum document and request sizes;
- deduplicated usage records;
- alerts for abnormal usage or retry loops.

A cheaper model is not always the best choice. Compare:

- answer quality;
- latency;
- reliability;
- task suitability;
- cost.

## 19. Deployment architecture

```text
Internet
   |
   v
Load Balancer / Ingress
   |
   v
FastAPI replicas
   |-- PostgreSQL
   |-- Redis
   |-- Object storage
   |-- Vector database
   `-- LLM provider(s)

Queue
   |
   v
Worker replicas
   `-- Extract / Chunk / Embed / Index
```

Deployment controls include:

- Docker images;
- CI/CD tests;
- secret injection;
- readiness and liveness probes;
- resource limits;
- meaningful autoscaling signals;
- controlled database migrations;
- rollback strategy;
- deployment health checks.

Use migration tools such as Alembic. `Base.metadata.create_all()` can create missing tables but does not safely migrate an existing schema.

## 20. Interview-ready 5–7 minute explanation

A beginner-friendly answer could be:

> “I would first clarify scale, latency, availability, tenant isolation, and compliance requirements. I would separate the control plane, which manages tenants and policies, from the data plane, which processes uploads and queries.
>
> Documents would be uploaded to object storage through an authorized flow. The API would store metadata and create a durable processing job. Workers would extract, chunk, and embed documents asynchronously and write tenant-scoped vectors. Processing would be idempotent and use bounded retries.
>
> For queries, the API would authenticate the user, resolve tenant membership, check document permissions, and enforce quotas. It would perform a tenant-scoped cache lookup, vector retrieval with mandatory filters, optional reranking, and bounded context construction. The selected LLM would generate an answer that is validated and returned with citations.
>
> I would scale APIs and workers independently, use a shared production vector store, and protect dependencies with timeouts, bounded retries, circuit breakers, and provider routing. I would monitor latency, errors, queue age, retrieval quality, citations, tokens, and cost.
>
> Finally, I would validate backups, RPO and RTO, data retention and deletion, tenant-isolation tests, SLOs, and the design against real workload measurements.”

This is a strong answer because it explains both **how** the system works and **why** each choice exists.

## 21. Practice interview questions

1. Why is document ingestion asynchronous?
2. How do you prevent cross-tenant retrieval?
3. What problem does the transactional outbox solve?
4. How do you make a worker retry safe?
5. What belongs in PostgreSQL, object storage, and the vector database?
6. How do you prevent cache leakage?
7. What happens when an LLM provider is unavailable?
8. How do you handle an unsupported or corrupt document?
9. How do you scale ingestion without slowing queries?
10. Which metrics show RAG is slow or inaccurate?
11. How do you delete all derived document data?
12. How do you defend against prompt injection?
13. How do you estimate and control tenant AI cost?
14. When would you split a modular monolith into microservices?
15. What questions would you ask before finalizing the design?

## 22. Capstone assignment

Create `docs/system_design_capstone.md` with:

- requirements and assumptions;
- architecture diagram;
- ingestion sequence;
- RAG query sequence;
- core data entities;
- API contracts;
- tenant-isolation approach;
- failure-handling table;
- scaling strategy;
- security and data-lifecycle plan;
- observability metrics and proposed SLOs;
- cost controls;
- deployment and recovery plan;
- trade-offs and open questions.

Then give a 5–7 minute verbal explanation as if you were in an interview.

## 23. Day 42 knowledge check

1. **Main reason to process uploads asynchronously?** Processing may be slow and resource-intensive.
2. **Where must tenant authorization be enforced in RAG?** Before retrieval, during data access, in caches, and before actions or responses.
3. **What failure does the transactional outbox address?** A database commit succeeding without a corresponding queue event being published.
4. **Why is a local persistent Chroma directory not ideal for shared production replicas?** It is not automatically safe for concurrent writers and independent recovery in a multi-replica deployment.
5. **Name three AI-specific metrics:** TTFT, retrieval relevance, and citation validity. Tokens per second or answer-quality score are also good answers.

## Final takeaway

A strong enterprise AI design answers one system of connected questions:

- Who is allowed to do this?
- Where is the data stored?
- How is work processed?
- What happens if a service fails?
- How does the platform scale?
- How is latency measured?
- How is cost controlled?
- How is data deleted and audited?

The final principle is:

> **Use clear trust boundaries, reliable asynchronous processing, and tenant isolation throughout the complete system—not only inside the LLM call.**
