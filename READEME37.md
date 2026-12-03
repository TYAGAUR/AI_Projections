# Day 37: Design Systems with Many Services

This guide explains Day 37 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

A distributed system uses multiple services or computers that communicate over a network.

This can help an AI platform scale and let different parts work independently. But it also creates new challenges:

- networks can fail;
- messages can arrive more than once;
- data copies can be temporarily different;
- one slow service can affect another;
- it is harder to follow one request across the whole system.

Today, you will learn how to design services, databases, messages, and recovery plans for those situations.

## 1. Modular monolith or microservices?

### Modular monolith

A modular monolith is one application with well-separated sections:

```text
One FastAPI application
|-- Authentication
|-- AI requests
|-- Documents
|-- RAG
|-- Usage and billing
`-- Administration
```

Your current FastAPI project is close to this style.

Advantages:

- simpler to build and test;
- easier to run locally;
- fewer network failures;
- less infrastructure to manage.

Disadvantages:

- you scale the whole app, even if only one part is busy;
- a failure can affect many features;
- the code can become hard to maintain if modules are not kept separate.

### Microservices

Microservices split the application into separately deployable services, such as:

```text
Authentication Service
Tenant Service
AI Gateway
Model Router
Document Service
RAG Service
Usage Service
```

Advantages:

- each service can be deployed separately;
- each service can scale independently;
- teams can own different services;
- failures may be isolated if the system is designed well.

Disadvantages:

- more systems to deploy and monitor;
- network communication can fail;
- testing and debugging are more complex;
- data consistency is harder;
- distributed tracing becomes important.

### A sensible starting point

Start with a **modular monolith** unless there is a clear reason to split services. Extract a service later when its scale, team ownership, or failure needs justify the extra complexity.

Do not choose microservices just because the project uses AI.

## 2. API Gateway and service communication

An **API Gateway** is a central entry point for client requests. It can:

- route requests to services;
- check authentication;
- apply rate limits;
- terminate TLS;
- validate request formats;
- balance traffic;
- record useful metrics.

```text
Clients
   |
   v
API Gateway
   |-- Authentication Service
   |-- AI Service
   `-- Document Service
```

A FastAPI application can act as a simple application-level gateway early on. That does not automatically make it equivalent to a production API Gateway.

### Synchronous communication

One service calls another and waits for the response.

```text
AI Gateway -> RAG Service -> LLM Service -> response
```

Use it when the caller needs the result immediately. Common choices are REST/HTTP and gRPC.

### Asynchronous communication

A service sends a message to a broker. Another service handles it later.

```text
Document API -> Message Broker -> Worker -> Vector Database
```

Use it for long-running work that does not need to finish before the first API response, such as document ingestion.

### REST, gRPC, and message brokers

| Method | Common use | Strength |
|---|---|---|
| REST | Public or simple service APIs | Easy to use and debug |
| gRPC | Fast, typed internal calls | Efficient and supports streaming |
| Message broker | Jobs and events | Lets the sender and worker run separately |

gRPC can be useful for frequent internal calls, but it adds tools and debugging complexity. REST is a reasonable choice for many services.

### Protect internal services

Do not expose internal endpoints publicly without protection. Use:

- service authentication;
- network policies;
- authorization;
- request limits;
- timeouts.

Never pass an untrusted client-selected model name directly to a provider.

## 3. Database scaling

As the platform grows, one database may become a bottleneck.

### Vertical scaling

Give one database server more resources:

```text
Before: 4 CPUs, 16 GB RAM
After:  16 CPUs, 64 GB RAM
```

It is often the easiest first step, but there are limits, costs can rise, and it does not by itself remove a single failure point.

### Replication

Replication keeps copies of database data on other database servers.

Often:

- the **primary** handles writes;
- **read replicas** handle some read-heavy work.

Example:

| Operation | Possible destination |
|---|---|
| Create a request | Primary |
| Update job status | Primary |
| Read a usage report | Read replica |
| Register a user | Primary |

Replication can be asynchronous. A new write may take a little time to appear on a replica.

If a user writes data and immediately reads it, use the primary or another strategy that guarantees the needed read-after-write behavior.

### Partitioning

Partitioning divides one large table into smaller sections, often by date.

For example, an `ai_requests` table might have a separate partition for each month. If a query asks for November records, PostgreSQL can skip other months.

Partitioning can help with large tables and data retention, but it is not automatically faster for every query. Choose a partition key based on how the app searches the data.

### Sharding

Sharding distributes data across separate databases. A **shard key** decides where each record lives.

Possible shard keys:

- tenant ID;
- customer ID;
- region;
- a hash of a tenant ID.

| Partitioning | Sharding |
|---|---|
| Divides data into logical parts, often within one database cluster | Distributes data across separate database servers |
| Often easier to query and operate | Can spread load farther |
| Moderate complexity | Higher complexity, especially across shards |

Do not shard too early. First consider better indexes, query improvements, connection pooling, caching, and read replicas.

## 4. Event-driven architecture

In **event-driven architecture**, a service announces that something happened. Other services can react.

Examples:

- `DocumentUploaded`
- `DocumentIndexed`
- `AIRequestCompleted`
- `UsageRecorded`
- `TenantCreated`

```text
Document Service
       |
       | DocumentUploaded event
       v
Message Broker
       |                 |
       v                 v
Ingestion Worker     Audit Service
       |
       v
Vector Database
       |
       v
DocumentIndexed event
```

The Document Service does not need to know every detail of every service that reacts to the event.

### Message broker choices

| System | Often used for |
|---|---|
| RabbitMQ | Queues, routing, acknowledgements, retries, dead-letter exchanges |
| Kafka | Durable event streams, partitions, many consumers, and replay |
| Celery with Redis or RabbitMQ | Python background tasks |

RabbitMQ is commonly used for task queues. Kafka is useful when you need high-throughput event streams and the ability for consumers to replay event history.

### Important message ideas

- **Acknowledgement:** consumer tells the broker a message was handled.
- **Retry:** try a temporary failure again.
- **Dead-letter queue:** store messages that keep failing for investigation.
- **Idempotency:** safely handle the same message more than once.
- **Eventual consistency:** services may briefly disagree but should reach the updated state over time.

Example document status:

```text
uploaded -> processing -> indexed
```

It may take time for the worker and vector database to finish, so the state does not update everywhere at once.

## 5. Handle failures between services

Distributed systems can fail partially. Some services may work while another is down.

Example:

```text
AI answer succeeds
Usage Service is unavailable
```

The app might return the answer and save usage through a durable event for later processing.

But if usage data is required to enforce a strict prepaid limit, the platform may need to reserve or account for usage before sending the AI request.

| Problem | Possible protection |
|---|---|
| Service is unavailable | Timeout and circuit breaker |
| Message arrives twice | Idempotent processing |
| Queue is growing | Investigate bottleneck; scale workers carefully |
| Database is unavailable | Connection management and recovery plan |
| Provider is rate-limiting | Backoff and quota-aware routing |
| Duplicate event | Deduplicate by event ID |
| Multi-service process is partly complete | Outbox or Saga pattern |

## 6. Saga pattern

A **Saga** manages a business process made of multiple local transactions across services.

Example: a customer buys AI credits:

| Step | Action | Possible compensation |
|---|---|---|
| 1 | Create purchase | Cancel purchase |
| 2 | Take payment | Refund payment |
| 3 | Add credits | Reverse credit allocation |
| 4 | Record transaction | Mark it reversed or failed |

If a later step fails, the system runs compensating actions to undo or correct earlier steps.

Not every action can be perfectly undone. Some cases need manual review.

An interview answer:

> A Saga coordinates a long-running transaction across services using local transactions and compensating actions, instead of holding one database transaction open across the entire workflow.

## 7. Transactional outbox

Imagine the Document Service:

1. saves a document row to PostgreSQL;
2. publishes `DocumentUploaded` to RabbitMQ.

If the database save succeeds but message publishing fails, the document exists but no worker knows about it.

The **transactional outbox** helps:

1. save the document and an outbox event in one database transaction;
2. commit both together;
3. a separate publisher finds pending outbox events;
4. publish each event to the broker;
5. mark it as published.

This reduces the chance of losing a message between the database and broker.

Publishing and marking can still fail between steps. Therefore:

- the publisher must retry safely;
- the consumer must handle duplicate events;
- event processing should be idempotent.

## 8. Distributed tracing

If one request passes through an API Gateway, RAG service, vector database, LLM provider, and Usage Service, tracing shows how long each part took.

Example:

| Operation | Time |
|---|---:|
| API Gateway | 50 ms |
| Authentication | 20 ms |
| RAG retrieval | 300 ms |
| Prompt setup | 30 ms |
| LLM response | 11 seconds |
| Usage save | 100 ms |

This tells you that the provider, not the database, is the main delay.

Use distributed traces together with:

- metrics for trends and alerts;
- logs for specific events;
- trace IDs to connect operations across services.

## 9. Put the distributed AI platform together

```text
Web, mobile, and API clients
              |
              v
API Gateway and Load Balancer
              |
       +------+-------+
       |              |
       v              v
Authentication     AI Gateway
Service               |
                      +-- Model Router
                      +-- RAG Service
                      +-- Embedding Service
                      `-- Usage Service

Document Service -> Queue -> Workers -> Object Storage
                               |
                               `-> Vector Database

Shared services:
PostgreSQL · Redis · RabbitMQ or Kafka

Monitoring:
Prometheus · Grafana · OpenTelemetry · Centralized logs
```

Possible technology choices:

| Need | Example technology |
|---|---|
| Public API | FastAPI |
| API Gateway | Kong, NGINX, or managed gateway |
| Authentication | JWT or OAuth 2.0 |
| Internal calls | REST or gRPC |
| Background jobs | Celery |
| Broker | RabbitMQ or Redis |
| Event streaming | Kafka |
| Relational database | PostgreSQL |
| Cache | Redis |
| Vector search | pgvector or Qdrant |
| File storage | S3-compatible or cloud object storage |
| Containers | Docker |
| Orchestration | Kubernetes |
| Metrics and dashboards | Prometheus and Grafana |
| Tracing | OpenTelemetry |

These are options, not rules. Choose tools that fit the workload and the team's ability to operate them.

## 10. Interview questions

1. How is a monolith different from microservices?
2. Why start with a modular monolith?
3. What does an API Gateway do?
4. When choose REST versus gRPC?
5. What is synchronous communication?
6. What is asynchronous communication?
7. What is database replication?
8. What is partitioning?
9. What is sharding?
10. What is eventual consistency?
11. What is event-driven architecture?
12. How are RabbitMQ and Kafka different?
13. What is a Saga?
14. What is the transactional outbox pattern?
15. How do you debug latency across services?

## 11. Queue backlog scenario

Your AI platform serves 50 companies. The Document Service sends jobs to RabbitMQ. Workers stop processing, the API keeps accepting uploads, and the queue grows. Users cannot search their new documents.

Investigate in this order:

1. Check queue depth and the age of the oldest message.
2. Check worker health and logs.
3. Check worker connections to RabbitMQ.
4. Inspect failed messages and retry behavior.
5. Check embedding provider availability and rate limits.
6. Check PostgreSQL and vector database connections.
7. Slow or limit new ingestion if the backlog becomes unsafe.
8. Add workers only after finding the bottleneck.
9. Check idempotency before replaying failed jobs.
10. Watch queue depth and processing time until recovery.

Simply adding workers could make things worse if the real bottleneck is a provider quota or database connection limit.

## 12. Day 37 assignment

Create a design document in your project, for example:

```text
docs/DAY37_DISTRIBUTED_SYSTEM_DESIGN.md
```

Suggested sections:

1. Architecture choice: modular monolith or microservices
2. Service boundaries
3. API Gateway responsibilities
4. REST, gRPC, and asynchronous messaging
5. Database scaling
6. Events such as `DocumentUploaded` and `DocumentIndexed`
7. Retries, timeouts, circuit breakers, and idempotency
8. Eventual consistency, Saga, and outbox
9. Logs, metrics, and traces
10. At least five architecture trade-offs

Checklist:

- [ ] Explained modular monolith versus microservices.
- [ ] Defined at least six service boundaries.
- [ ] Designed an API Gateway flow.
- [ ] Explained REST versus gRPC.
- [ ] Designed a primary and read-replica database plan.
- [ ] Explained partitioning versus sharding.
- [ ] Defined at least three business events.
- [ ] Explained the transactional outbox.
- [ ] Explained the Saga pattern.
- [ ] Designed a failure-recovery strategy.

## Key ideas to remember

| Concept | Main idea |
|---|---|
| Modular monolith | Simpler starting point with clear modules |
| Microservices | Independent business services |
| API Gateway | Central entry point for clients |
| gRPC | Efficient typed internal calls |
| RabbitMQ | Message queues and routing |
| Kafka | Durable event streams and replay |
| Replication | Copies of database data |
| Partitioning | Split a large table into smaller parts |
| Sharding | Spread data across separate databases |
| Saga | Coordinate multi-service work with compensating actions |
| Outbox | Save business changes and events together before publishing |
| Eventual consistency | Services may briefly differ, then converge |

## What comes next: Day 38

Day 38 covers high availability and fault tolerance:

- disaster recovery;
- multi-region systems;
- active-active and active-passive designs;
- building an AI platform that can survive infrastructure failures.

The main lesson is that a distributed system is not just several services. You must plan for communication failures, duplicate messages, data consistency, independent scaling, and recovery.
