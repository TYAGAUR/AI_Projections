# Day 38: Keep an AI Platform Available

This guide explains Day 38 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

A production AI platform depends on many things: web servers, databases, queues, storage, networks, and AI model providers. Any one of them can fail.

Today, you will learn how to:

- keep important features working when a part fails;
- avoid single points of failure;
- recover after a major outage;
- set realistic recovery goals;
- plan for an unavailable AI provider.

## 1. High availability and fault tolerance

**High availability (HA)** means designing a system to have as little downtime as practical.

For example, if one FastAPI server crashes, a load balancer can send new requests to another healthy server.

**Fault tolerance** means continuing to provide an acceptable level of service even when some parts fail.

They are related, but not identical:

| Idea | Main question |
|---|---|
| High availability | How do we minimize downtime? |
| Fault tolerance | How can the system keep working through failures? |

Having three API servers does not make the entire platform highly available if they all depend on one database, one message broker, or one cloud region.

## 2. Avoid single points of failure

A **single point of failure (SPOF)** is one component whose failure can stop the whole system or a critical feature.

| Single component | What could stop working? |
|---|---|
| One FastAPI server | The API |
| One PostgreSQL server | Data operations |
| One Redis server | Cache, rate limiting, or queues that depend on it |
| One message broker | Background jobs |
| One cloud region | The whole regional deployment |
| One AI provider | AI generation |

Redundancy means having extra components ready to take over. Spread them across separate failure domains. Three servers on the same physical machine can all be lost together.

### Example: multiple API servers

```text
Users
  |
  v
Load Balancer
  |--------|--------|
  v        v        v
 API 1    API 2    API 3
 healthy  failed   healthy
```

The load balancer should stop sending new requests to an unhealthy server. The remaining servers also need enough capacity to handle the extra traffic.

For Kubernetes deployments, common tools include multiple replicas, readiness and liveness probes, startup probes, and spreading replicas across nodes or zones.

## 3. Understand availability targets

Availability is usually written as a percentage:

```text
Availability = uptime / total time x 100
```

Approximate downtime in a 30-day month:

| Availability | Approximate downtime |
|---|---|
| 99% | 7 hours 12 minutes |
| 99.9% | 43.2 minutes |
| 99.95% | 21.6 minutes |
| 99.99% | 4.32 minutes |
| 99.999% | 25.92 seconds |

These are examples. A real service agreement may measure availability differently.

If a request needs several components to work in sequence, the whole request can be less available than any one component. For example, an AI request might require the API, database, and vector database. Their failure chances combine.

This simple calculation assumes failures are independent. In real systems, a shared region, network, or power problem can cause several components to fail together.

## 4. Redundancy and database failover

### Compute and workers

Run multiple API instances and workers. If a worker crashes, the broker may deliver its unfinished job again, depending on the broker and acknowledgement settings.

Make repeated job delivery safe:

- use idempotent jobs so a retry does not create duplicate results;
- configure acknowledgements intentionally;
- use bounded retries;
- send repeatedly failing jobs to a dead-letter or failed-job queue;
- watch the queue depth and age of its oldest job.

### PostgreSQL primary and standby

A common design has a primary database and a standby that receives copied changes.

If the primary fails, a managed or properly configured HA system can detect the failure, promote an eligible standby, and redirect application connections.

There is a trade-off:

| Replication style | Benefit | Risk |
|---|---|---|
| Synchronous | Stronger protection against losing committed writes | Can add write delay or be less available during network problems |
| Asynchronous | Usually faster writes | Recent writes might not have reached the standby before failure |

Use a managed HA database or an established, carefully operated solution. Do not invent database leader election for a learning project.

## 5. One active region or two?

### Active-passive

One region serves live traffic. A second region is prepared to take over.

```text
Normal:
Region A: active
Region B: standby

After a Region A outage:
Traffic and services move to Region B
```

Advantages:

- usually simpler data ownership and consistency;
- can cost less than running two full active regions.

Disadvantages:

- failover takes time;
- standby capacity may be limited;
- replication delay may mean some recent data is missing.

### Active-active

Two or more regions serve live traffic at the same time.

Advantages:

- users may connect to a nearby region;
- both regions are already handling traffic;
- a healthy region may take traffic faster.

Disadvantages:

- data conflicts and consistency are harder;
- deployment and testing are more complex;
- operating multiple active regions usually costs more.

### A reasonable starting choice

For many enterprise systems, start with a highly available single region and a **warm standby** in another region. Choose active-active only when geographic speed, business continuity, or traffic needs justify its extra complexity.

## 6. Design multi-region systems carefully

A global traffic manager can send users to a nearby healthy region, but location is not the only concern.

Decide:

1. **Tenant routing:** Which region owns or serves each tenant?
2. **Data residency:** Where is each tenant's data allowed to be stored and processed?
3. **Database ownership:** Is there one primary region, regional databases, or a supported multi-region database?
4. **Files and vectors:** Must documents and embeddings stay in a particular region?
5. **AI providers:** Is the provider and processing location permitted by the tenant's policy?
6. **Failover:** Is the recovery region allowed to handle this tenant's data?

Do not automatically move traffic or data to another country during an outage without checking the tenant's rules and agreements. More regions do not automatically mean more security or compliance.

## 7. Disaster recovery: RTO and RPO

**Disaster Recovery (DR)** is the plan for restoring services and data after a major event, such as a regional outage, accidental deletion, ransomware, or serious misconfiguration.

### RTO: how long can we be down?

**Recovery Time Objective (RTO)** is the target time to restore service.

If the RTO is 60 minutes, the plan aims to restore the service within one hour after the disruption.

### RPO: how much data can we lose?

**Recovery Point Objective (RPO)** is the maximum acceptable amount of lost recent data, measured in time.

If the RPO is 15 minutes, recovery should restore data to a point no more than 15 minutes before the failure.

```text
Last recoverable data       Failure        Service restored
        |----------------------|-------------------|
          possible data loss         recovery time
                 RPO                     RTO
```

RTO and RPO are business targets, not automatic promises from a database or cloud provider. The architecture and recovery tests must show that the targets are achievable.

## 8. Back up the right things

Different data needs different recovery plans:

| Data | Possible recovery approach |
|---|---|
| PostgreSQL | Automated backups and point-in-time recovery |
| Original documents | Versioning and suitable cross-region protection |
| Redis cache | Rebuild it when possible |
| Job state | Store important durable state safely |
| Vector embeddings | Snapshot or rebuild from original documents |
| Application images | Keep immutable, versioned images |
| Secrets | Follow a protected recovery procedure |
| Audit logs | Store them durably and protect them from alteration |

Vector embeddings are often derived from original documents. Keeping the original documents and the processing configuration is important because embeddings can sometimes be regenerated, though that can take time and money.

### Point-in-time recovery

Point-in-time recovery can restore a database to an earlier time when backups and transaction logs are available.

For example, if someone accidentally deletes records at 10:45, you may be able to restore a recovery copy to 10:44 and then carefully switch the application over.

**Backups are not enough by themselves.** You also need compute, networking, access to secrets, a cutover plan, and a tested procedure for restoring service.

## 9. Handle AI provider outages

Your own servers can be healthy while an external AI provider is down or rate-limiting requests.

Possible protections:

- set timeouts so requests do not wait forever;
- use bounded retries with backoff for temporary failures;
- use a circuit breaker to pause calls to a failing provider;
- route to a pre-approved alternative provider when appropriate;
- return a clear temporary-unavailable response when no safe option exists.

Only use a fallback if it is allowed by the tenant's model, privacy, and data-location policies. Different models may produce different results.

### Graceful degradation

**Graceful degradation** means keeping useful features available when a dependency fails.

If an AI model provider is down, users might still be able to:

- sign in;
- upload documents;
- view document details;
- check job status;
- see saved results or usage dashboards.

| Failed dependency | Possible behavior |
|---|---|
| LLM provider | Approved fallback or controlled temporary error |
| Vector database | Allow non-RAG requests if safe |
| Cache | Bypass the cache if the database can handle the load |
| Usage analytics | Queue durable usage events |
| Object storage | Pause new uploads |
| Notification service | Retry notifications later |

Do not bypass essential security controls to keep a feature running. If the service cannot enforce required access permissions or a hard usage limit, reject that protected operation.

## 10. Health checks: alive is not ready

Health checks help a load balancer or operations team understand service status.

| Check | Question |
|---|---|
| Liveness | Is the application process alive? |
| Readiness | Can this instance accept its intended workload? |
| Dependency health | Which connected services are healthy or degraded? |

Do not make liveness depend on every external service. If an AI provider has an outage, restarting every healthy API instance will not fix the provider and could make the incident worse.

Readiness should reflect which dependencies are truly required for that instance's job. A Redis outage may degrade one feature without making every API route unusable.

## 11. Regional outage recovery

Scenario: Region A becomes unavailable. Region B has standby infrastructure and replicated data. The business requires an RTO of 30 minutes and an RPO of 5 minutes.

A careful recovery plan could be:

1. Detect the incident and confirm its scope.
2. Avoid failing over for a brief problem that may resolve on its own.
3. Check Region B's infrastructure and service health.
4. Check database replication lag and what data can be recovered.
5. Promote the standby database using the approved procedure.
6. Verify access to documents, queues, secrets, and vector services.
7. Route traffic to Region B.
8. Test sign-in, AI requests, document search, and background jobs.
9. Watch errors, latency, and data consistency.
10. Communicate the recovery and hold a post-incident review.

Do not assume that a backup alone can meet a five-minute RPO. That requires an appropriate replication or continuous recovery plan, plus evidence from tests.

## 12. Example high-availability AI platform

```text
Global DNS / Traffic Manager
     |                     |
     v                     v
Region A                 Region B
active                   warm standby
Load balancer            Recovery capacity
FastAPI replicas         Standby API
Worker replicas          Standby workers
Primary data             Replicated/recoverable data
     |                     |
     +---- Approved AI providers ----+
     |
Monitoring, alerts, backups, and tested recovery procedures
```

Possible design choices:

| Area | Example |
|---|---|
| API | Multiple FastAPI replicas |
| Compute | Instances spread across availability zones |
| Database | Managed PostgreSQL HA |
| Cache | Managed Redis with an appropriate failover plan |
| Queue | Durable broker and multiple workers |
| Documents | Versioned object storage |
| Vector database | Replicated or recoverable deployment |
| AI providers | Approved primary and secondary options |
| Monitoring | Metrics, dashboards, logs, and traces |
| Disaster recovery | A second region and tested recovery steps |

This is a conceptual design, not a guarantee of uptime. Every important dependency needs its own failure and recovery plan.

## 13. Interview questions

1. What is high availability?
2. How is fault tolerance different from high availability?
3. What is a single point of failure?
4. What is active-active architecture?
5. What is active-passive architecture?
6. What is RTO?
7. What is RPO?
8. What happens during database failover?
9. What is point-in-time recovery?
10. How do you design a multi-region system?
11. What is graceful degradation?
12. How would you handle an AI provider outage?
13. Why are backups not enough for disaster recovery?
14. How can you reduce the risk of losing data in a regional outage?

## 14. Day 38 assignment

Create a design document in your project, for example:

```text
docs/DAY38_HIGH_AVAILABILITY_DR.md
```

Suggested sections:

1. Availability goals and critical features
2. Failure analysis for the API, database, Redis, queue, vector database, AI provider, and region
3. Redundant API, worker, and database design
4. Active-active versus active-passive, with a choice and reasons
5. Primary and recovery region, including tenant data residency
6. RTO, RPO, backup policy, restore steps, and failover steps
7. AI provider fallback and graceful degradation
8. Monitoring for availability, latency, errors, queues, and dependencies
9. Recovery tests
10. At least five architecture trade-offs

Checklist:

- [ ] Calculate the monthly downtime for 99.9% and 99.99% availability.
- [ ] Identify at least five single points of failure.
- [ ] Design redundant FastAPI instances and workers.
- [ ] Explain PostgreSQL primary and standby failover.
- [ ] Compare active-active and active-passive.
- [ ] Design primary and recovery regions.
- [ ] Set example RTO and RPO targets.
- [ ] Write a backup and recovery policy.
- [ ] Plan an approved AI provider fallback.
- [ ] Describe a regional outage recovery procedure.
- [ ] Explain how recovery will be tested.

## Key ideas to remember

| Term | Simple meaning |
|---|---|
| High availability | Minimize downtime |
| Fault tolerance | Keep an acceptable service running through failures |
| SPOF | One failure that can stop an important capability |
| Redundancy | Extra components ready to help |
| Failover | Switch to a healthy backup component or region |
| Active-active | More than one region serves live traffic |
| Active-passive | One region serves traffic; another is ready to take over |
| RTO | Target time to restore service |
| RPO | Maximum acceptable amount of lost recent data |
| Graceful degradation | Keep safe, useful features available when something fails |
| Disaster recovery | Restore service and data after a major disruption |

## Self-check

1. Why does adding more API servers not remove every single point of failure?
2. What could happen to recent writes during asynchronous database failover?
3. What useful features could remain available during an AI provider outage?
4. Why protect original documents as well as vector data?
5. How would you prove the system can meet its RTO and RPO?

## What comes next: Day 39

Day 39 focuses on system design for AI workloads, including scalable RAG, vector database partitioning, semantic caching, embedding pipelines, model routing, GPU inference, response speed, and cost.

The main lesson is to plan not only for normal operation, but also for the moment when something fails.
