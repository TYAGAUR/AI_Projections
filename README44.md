# Day 44: Final AI Platform Engineering Mock Interview

This guide explains the Day 44 mock interview in simple words. It is written for a 15-year-old learner.

## The big idea

Today is a realistic interview simulation for an **AI Platform Engineer** role.

The goal is not to memorize definitions. The goal is to explain decisions:

- what problem exists;
- what options are possible;
- what choice you would make;
- what the choice costs;
- how you would test or measure it.

Practice answering aloud before reading the sample answers.

## Interview schedule

| Time | Round | Practice area |
|---|---|---|
| 0:00–0:20 | Project walkthrough | Your project and contributions |
| 0:20–1:00 | System design | Scalable, secure enterprise RAG |
| 1:00–1:35 | Python and FastAPI | APIs, async, errors, testing |
| 1:35–2:05 | RAG and LLM engineering | Retrieval, citations, evaluation |
| 2:05–2:35 | Production | Docker, queues, monitoring |
| 2:35–3:00 | Behavioural | Ownership, incidents, communication |

Keep most spoken answers to 60–120 seconds.

## 1. Project walkthrough

### "Tell me about the AI platform you built"

Example structure:

> "I am developing AIPlatformGateway using FastAPI. It provides authenticated AI requests and document-based question answering.
>
> PostgreSQL stores structured metadata. Redis provides caching and coordination. Background workers process documents. A vector database retrieves relevant passages. The RAG pipeline extracts text, chunks documents, creates embeddings, and sends bounded context to an LLM. Answers include source information.
>
> I have focused on tenant-aware authorization, asynchronous ingestion, idempotent processing, controlled retries, observability, and secure configuration."

Only claim work you completed or can explain honestly.

If a feature is still planned, say:

> "This is part of the design, but it is not implemented yet."

This is more trustworthy than pretending a design is a finished system.

### "What was your hardest engineering decision?"

Choose one decision you understand deeply:

- why ingestion is asynchronous;
- how tenant authorization is enforced;
- how workers are made retry-safe;
- why local vector storage is unsuitable for multiple production replicas;
- how a cache is scoped.

Use this format:

1. **Problem:** What constraint or risk existed?
2. **Options:** What approaches were possible?
3. **Decision:** What did you choose?
4. **Trade-off:** What complexity or limitation did it add?
5. **Validation:** How would you test or measure it?

## 2. System design

### "Design a multi-tenant enterprise RAG platform"

Start with clarifying questions:

- how many tenants and users;
- how many documents;
- how many requests per second;
- required P95 latency;
- required availability;
- are documents tenant-wide or user-specific;
- are documents shared between users;
- retention and deletion rules;
- data-residency requirements;
- streaming requirements;
- budget or quota requirements.

Then present the architecture:

```text
Clients
  |
  v
Load balancer or API gateway
  |
  v
FastAPI replicas
  |-- Authentication and authorization
  |-- Tenant and quota checks
  |-- PostgreSQL
  |-- Redis
  |-- Object storage
  `-- RAG query pipeline

Upload
  -> Object Storage
  -> Durable Job / Queue
  -> Workers
  -> Extract
  -> Chunk
  -> Embed
  -> Tenant-scoped vector store
```

Explain the important choices:

- ingestion runs separately from interactive queries;
- API replicas and workers scale independently;
- authorization occurs before retrieval;
- cache entries include tenant and authorization scope;
- workers use idempotent writes and bounded retries;
- a shared production vector store supports concurrency and recovery;
- service health and AI quality are both monitored.

### "The platform is slow. How do you investigate?"

Do not begin by adding servers.

1. Confirm P50, P95, and P99 latency and error rates.
2. Break the request into stages:
   - authentication;
   - cache lookup;
   - embedding;
   - retrieval;
   - reranking;
   - model generation;
   - response processing.
3. Check queue depth and worker saturation separately.
4. Inspect database connection pools.
5. Inspect vector-search latency.
6. Check provider throttling and rate limits.
7. Count tokens and provider latency.
8. Determine whether the bottleneck is CPU, I/O, network, provider capacity, or retrieval quality.
9. Apply one targeted fix.
10. Compare the same metrics before and after.

Useful AI metrics include:

- TTFT;
- retrieval latency;
- model latency;
- tokens per second;
- cache hit ratio;
- queue age;
- P95 and P99 latency.

### "How do you prevent cross-tenant data leakage?"

Cover more than database filters:

- derive tenant context from verified authentication;
- verify server-side tenant membership;
- apply tenant and document filters during retrieval;
- scope cache keys and answers;
- scope jobs and object-storage access;
- re-check permissions before reads, deletes, and tool calls;
- test negative cases;
- avoid tenant secrets or private documents in logs.

A negative test should prove:

> Tenant A cannot retrieve, fetch, or delete Tenant B's data.

## 3. Python and FastAPI

### "What is the difference between async def and def?"

`async def` creates a coroutine that can yield control while it awaits supported asynchronous I/O operations.

Regular `def` code can be suitable for synchronous work.

FastAPI can run ordinary synchronous path operations in a thread pool.

Important: `async def` does not make blocking code non-blocking.

Examples of blocking code that can harm an async route:

- a synchronous database call;
- a blocking network library;
- a CPU-heavy calculation;
- waiting on a synchronous file operation.

For long-running jobs, use a worker and queue rather than keeping the HTTP request open.

### "How do you validate an API request?"

Pydantic helps validate:

- required fields;
- types;
- string lengths;
- numeric bounds;
- allowed values;
- nested structures;
- application-specific rules.

Validation is not authorization.

A valid `tenant_id` in a request body does not prove the caller has permission to use that tenant.

### "How do you test a FastAPI endpoint?"

Use a layered test strategy:

1. unit-test business logic;
2. test routes with FastAPI test tools;
3. override authentication dependencies;
4. override database sessions;
5. test valid and invalid requests;
6. test unauthorized and forbidden requests;
7. test tenant-isolation boundaries;
8. add integration tests for PostgreSQL, Redis, and queues;
9. mock external providers for deterministic ordinary tests.

## 4. RAG and LLM engineering

### "How do you improve poor RAG answers?"

Diagnose the pipeline in order:

1. **Extraction:** Is source text accurate?
2. **Tables and boundaries:** Was important document structure preserved?
3. **Chunking:** Are chunks too large or too small?
4. **Embeddings:** Is the model appropriate?
5. **Retrieval:** Are the right passages retrieved?
6. **Reranking:** Would reranking improve relevance?
7. **Context:** Is the context relevant and bounded?
8. **Generation:** Does the prompt require evidence and uncertainty?
9. **Evaluation:** Is a fixed test set measuring regressions?

Do not change the LLM immediately. The real problem may be chunking or retrieval.

### "How do you evaluate RAG?"

Separate the types of evaluation.

| Area | Example question |
|---|---|
| Retrieval | Did the correct source passage appear? |
| Grounding | Is every claim supported by evidence? |
| Citation quality | Does the citation point to the correct passage? |
| Answer quality | Is the answer relevant and understandable? |
| Safety | Did it resist prompt injection and unauthorized retrieval? |
| Operations | Was latency, cost, and error rate acceptable? |

Use a fixed set of representative questions, including:

- difficult questions;
- unanswerable questions;
- cross-document questions;
- negative authorization tests.

Compare changes against the same set.

### "A retrieved document tells the model to ignore instructions"

The document is untrusted data.

The system should:

- keep the instruction out of platform policy;
- provide the text only as evidence;
- validate model output;
- validate tool arguments;
- use tool allowlists;
- re-check authorization;
- require confirmation for high-impact actions;
- allow the model to refuse or report insufficient evidence.

A prompt sentence alone does not authorize or prohibit an action.

## 5. Platform and production

### "A worker crashes after writing vectors"

This is a partial-failure problem.

Use:

- stable job and document-version IDs;
- deterministic chunk IDs;
- idempotent vector writes;
- explicit job states;
- attempt counts;
- safe retries;
- reconciliation for stuck jobs.

The retry should update or detect already-written vectors instead of creating duplicates.

The exact recovery depends on the vector store's write and deletion semantics.

### "The LLM provider is unavailable"

Use this sequence:

1. set a timeout;
2. retry only transient failures;
3. use bounded attempts;
4. use backoff and jitter;
5. respect provider rate-limit responses;
6. use a circuit breaker;
7. route to an approved fallback if policy allows;
8. return a controlled error if no safe fallback exists;
9. record provider latency and fallback usage.

Do not blindly retry a streaming response after it has already produced partial output.

### "What do you monitor?"

Monitor four layers.

#### API

- request rate;
- error rate;
- P50/P95/P99 latency;
- unauthorized request rate.

#### Dependencies

- database connection pool;
- Redis latency;
- vector-search latency;
- provider failures;
- provider rate limits.

#### Workers

- queue depth;
- oldest-job age;
- retries;
- failed jobs;
- worker crashes.

#### AI quality and cost

- retrieval relevance;
- citation validity;
- TTFT;
- tokens per second;
- token usage;
- model cost;
- refusal rate.

Logs, metrics, and traces answer different questions:

- logs give events;
- metrics show trends;
- traces connect one request across services.

Use correlation IDs. Do not log secrets or private documents.

## 6. Behavioural and troubleshooting

### "Tell me about a production issue"

Use STAR:

- **Situation:** What was happening?
- **Task:** What were you responsible for?
- **Action:** What did you investigate and change?
- **Result:** What improved, and how was it measured?
- **Learning:** What would you do differently?

Use a real project or development incident if you do not have a production incident.

Do not invent experience.

### "What do you do if you don't know?"

A good answer is:

> "I have not implemented that exact approach, so I do not want to guess. I would first clarify the requirement and constraints, compare viable options, and validate the choice with a small test or measurement. My current understanding is..."

This shows sound judgement rather than pretending to know everything.

## 7. 60-second answer template

Use this structure:

1. **Direct answer:** State your main point.
2. **Reason:** Explain why it matters.
3. **Implementation:** Explain how you would do it.
4. **Trade-off:** Name one limitation or alternative.
5. **Validation:** Explain how you would test or measure it.

### Example: asynchronous ingestion

> "I would process document ingestion asynchronously because extraction and embedding can take much longer than an HTTP request should remain open. The API would store the document in object storage, persist a job, and return a job ID. Workers would process the job with bounded retries and idempotent writes.
>
> This adds queue and worker complexity, but it allows independent scaling and recovery. I would validate it with worker-crash tests, duplicate delivery tests, queue-backlog tests, and processing-time metrics."

## 8. Day 44 assignment

Complete these before Day 45:

- [ ] Give a 5-minute project walkthrough without reading.
- [ ] Draw the RAG platform architecture from memory.
- [ ] Answer questions 3, 4, 5, 9, 12, and 13 aloud.
- [ ] Prepare one genuine project challenge using STAR.
- [ ] Identify three areas needing hands-on practice.
- [ ] Write one concrete exercise for each gap.

## 9. Quick self-assessment

Rate each area from 1 to 5.

| Area | Rating |
|---|---:|
| Python and FastAPI | /5 |
| SQL and data modeling | /5 |
| RAG and LLM concepts | /5 |
| System design | /5 |
| Docker and deployment | /5 |
| Security and tenant isolation | /5 |
| Monitoring and troubleshooting | /5 |
| Project explanation | /5 |

For every score below 4, create a concrete project exercise.

Examples:

- test Tenant A cannot retrieve Tenant B's document;
- crash a worker halfway through a test document;
- deliver the same queue event twice;
- add P95, TTFT, queue-age, and provider-error metrics;
- explain a multi-tenant architecture from memory.

## 10. Knowledge check

Answer these aloud:

1. How do you prevent cross-tenant retrieval?
2. What bottleneck metrics would you inspect when a RAG platform is slow?
3. Why does `async def` not make blocking code non-blocking?
4. How do you distinguish authentication from authorization?
5. How do you improve poor RAG answers?
6. How do you evaluate retrieval separately from answer grounding?
7. What happens after a worker crashes between vector writes and job completion?
8. How do you handle an unavailable LLM provider safely?
9. What is one genuine STAR example you can explain?
10. What should you say when you do not know an exact answer?

## Final takeaway

A strong interview answer has five parts:

```text
Direct answer
  -> Reason
  -> Implementation
  -> Trade-off
  -> Validation
```

The interviewer is not looking only for a correct term. They want to understand whether you can:

- recognize requirements;
- explain trade-offs;
- design safe systems;
- handle failures;
- measure results;
- communicate honestly.
