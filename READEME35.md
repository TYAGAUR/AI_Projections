# Day 35: Make Your AI Platform Ready for Production

This guide explains Day 35 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Building an AI API is only part of the job. A production platform must also stay available, recover from failures, and protect users' data.

Today you will learn how to:

- measure whether a service is working well;
- set reliability targets;
- respond to incidents;
- estimate capacity;
- plan backups and recovery;
- check whether a release is ready for real users.

## 1. What is SRE?

**Site Reliability Engineering (SRE)** uses software engineering to make production services reliable, scalable, and easier to operate.

Imagine your AI Platform Gateway has:

- slow FastAPI requests;
- Redis connection errors;
- a growing Celery queue;
- OpenAI rate-limit errors;
- users who cannot search documents.

An SRE-style investigation asks:

1. What is failing?
2. How many users are affected?
3. Is the cause in our code, infrastructure, or an outside service?
4. What is the safest quick fix?
5. How can we reduce the chance of this happening again?

SRE and DevOps work together:

| DevOps | SRE |
|---|---|
| Helps development and operations work together | Focuses on reliability and service health |
| Automates building and releasing | Automates reliability and incident work |
| Often focuses on delivery pipelines | Uses service targets and error budgets |

## 2. SLI, SLO, and SLA

These three terms sound similar, but they mean different things:

- **SLI (Service Level Indicator):** what you measure;
- **SLO (Service Level Objective):** the target you want to meet;
- **SLA (Service Level Agreement):** a formal promise to customers.

Example:

```text
SLI: What percentage of API requests succeed?
SLO: Aim for 99.9% successful requests over 30 days.
SLA: A customer contract promising a defined service level and remedy.
```

### Useful AI platform SLIs

| SLI | What it measures |
|---|---|
| API availability | Successful eligible requests |
| API latency | How long requests take, such as P95 |
| LLM success rate | Successful eligible model calls |
| Job completion | Jobs finished within a target time |
| RAG retrieval latency | Time spent searching vectors |
| Queue delay | Time from job submission to worker start |

### Example SLOs

| Service | Example target |
|---|---|
| API availability | 99.9% per month |
| API P95 latency | Under 1 second |
| Document processing | 99% of eligible jobs within 5 minutes |
| RAG retrieval P95 | Under 500 milliseconds |
| LLM requests | 99% successful eligible requests |

These are examples, not measured promises about your app. Choose targets using real production data and business needs.

An important AI detail: an HTTP 200 response does not prove that the answer is correct. Track AI quality, such as retrieval relevance and faithfulness, separately from uptime.

## 3. Availability and error budgets

Availability is the percentage of eligible time or requests that work successfully.

For a 30-day month:

```text
30 days x 24 hours x 60 minutes = 43,200 minutes
```

At 99.9% availability, the allowed unavailable time is:

```text
43,200 x (1 - 0.999) = 43.2 minutes
```

| Availability target | Approximate downtime in 30 days |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.5% | 3 hours 36 minutes |
| 99.9% | 43.2 minutes |
| 99.95% | 21.6 minutes |
| 99.99% | 4.32 minutes |

An **error budget** is the amount of unreliability allowed by an SLO. At 99.9%, the budget is 0.1%.

If the team uses the budget too quickly, it may:

- pause risky releases;
- improve tests;
- fix repeated failures;
- improve rollbacks and monitoring.

An exhausted error budget does not always mean “stop all releases.” Follow the team's agreed policy and prioritize reliability work.

## 4. Write down SLOs

Create `deployment/monitoring/slo.md`:

```markdown
# AI Platform Gateway - SLO Document

## API availability
Target: 99.9% monthly
SLI: Successful eligible API requests / total eligible requests

## API latency
Target: P95 under 1 second
SLI: 95th percentile API response time

## LLM reliability
Target: 99% successful eligible requests
SLI: Successful LLM requests / total eligible LLM requests

## Document processing
Target: 99% of eligible jobs complete within 5 minutes
SLI: Eligible jobs completed within 5 minutes / eligible jobs submitted

## RAG retrieval
Target: P95 under 500 milliseconds
SLI: 95th percentile vector retrieval duration

## Review
Review results monthly and adjust targets using real production data.
```

The LLM provider may be outside your control. Set an end-to-end customer SLO separately from the provider's own success rate.

## 5. Handle incidents

An **incident** is an event that harms service availability, performance, security, or normal business use.

Example:

- RAG requests are failing;
- OpenAI returns many 429 errors;
- the Celery queue keeps growing;
- CPU is normal;
- Redis is healthy.

### Incident response steps

1. **Detect:** an alert or user report shows something is wrong.
2. **Triage:** decide which services and users are affected and how serious it is.
3. **Mitigate:** reduce harm with a safe temporary action.
4. **Recover:** verify the service has returned to normal.
5. **Review:** document what happened and how to prevent it.

Possible mitigations:

- reduce simultaneous LLM calls;
- use bounded retries and backoff;
- use an approved fallback provider;
- temporarily limit expensive work;
- return a clear degraded-service message.

Example severity levels:

| Severity | Example |
|---|---|
| SEV-1 | Whole platform unavailable |
| SEV-2 | RAG unavailable for most customers |
| SEV-3 | One non-critical feature is degraded |
| SEV-4 | Minor issue with a workaround |

Severity names vary between organizations. Make sure escalation and communication rules are clear.

### Blameless postmortems

A **postmortem** explains the incident without blaming an individual. The goal is to improve the system and processes.

Create `deployment/monitoring/postmortem_template.md`:

```markdown
# Production Incident Postmortem

## Summary
Title:
Date:
Duration:
Severity:

## Customer impact
Affected users:
Affected services:
Business impact:

## Detection
How was the incident noticed?

## Root cause
What conditions allowed it to happen?

## Timeline
- Incident started:
- Alert triggered:
- Investigation started:
- Mitigation applied:
- Service restored:

## Resolution
What actions restored service?

## Prevention and action items
- [ ] Improve monitoring
- [ ] Add automated tests
- [ ] Improve failure handling
- [ ] Update deployment procedures

## Lessons learned
What should the team improve?
```

## 6. Plan service capacity

**Capacity planning** estimates how much computing, storage, and provider capacity a workload needs.

Suppose a platform has:

- 10,000 registered users;
- 500 users making requests at the same time;
- 100 document uploads per hour;
- 200 AI requests per minute.

Plan for:

- API instances;
- database connections;
- Redis capacity;
- worker concurrency;
- LLM provider quotas;
- vector database capacity;
- object storage.

### Example API estimate

If one API instance can sustainably handle 100 requests per second under the chosen latency and error targets, then three might handle:

```text
3 x 100 = 300 requests per second
```

This is only a rough estimate. Real capacity depends on request complexity, database use, network calls, and LLM latency. Measure with load tests.

### Example worker estimate

If one worker completes 10 documents per minute, four workers could theoretically complete:

```text
4 x 10 = 40 documents per minute
```

One hundred documents would take at least:

```text
100 / 40 = 2.5 minutes
```

That is an idealized estimate. Large files, embedding latency, retries, and queue overhead can make it longer.

### Database connections

Suppose:

- 3 API replicas, with 20 possible database connections each;
- 4 workers, with 5 connections each.

Possible total:

```text
(3 x 20) + (4 x 5) = 80 connections
```

The database must also have room for administration, monitoring, and other services. Connection pooling and database limits matter.

### What to monitor

| Resource | Watch for |
|---|---|
| CPU | High use or throttling |
| Memory | High use or OOM kills |
| PostgreSQL | Connections, locks, query latency |
| Redis | Memory, latency, connections |
| Celery | Queue depth and task duration |
| Vector database | Search time and index growth |
| LLM provider | Rate limits, latency, tokens, failures |
| Object storage | Capacity and request volume |

## 7. Disaster recovery

Prepare for serious failures, not just ordinary application errors.

| Failure | Possible recovery |
|---|---|
| Database failure | Restore a backup or fail over to a replica |
| Accidental file deletion | Use object versioning or backups |
| Redis failure | Restore or rebuild data based on its importance |
| Cloud region outage | Use a tested plan for another region |
| Corrupted vector index | Restore a snapshot or rebuild from source files |
| Bad release | Roll back to a known-good image |

Separate original data from derived data:

**Important source data**

- users;
- original documents;
- job records;
- tenant information;
- request history.

**Often rebuildable data**

- embeddings;
- vector indexes;
- cache entries;
- temporary processing data.

Rebuilding embeddings and indexes may take time and cost money, so “rebuildable” does not mean “unimportant.”

### RPO and RTO

- **RPO (Recovery Point Objective):** how much recent data loss is acceptable.
- **RTO (Recovery Time Objective):** how long service can be unavailable before it should be restored.

Example goals:

| Measure | Example |
|---|---|
| RPO | Up to 15 minutes of data loss |
| RTO | Restore within 1 hour |

These example targets should be chosen by the business based on the service's needs and cost.

### Test your recovery plan

1. Simulate an API container failure.
2. Check that healthy API replicas still respond.
3. Restart a Celery worker and confirm queued work recovers.
4. Restore a test database backup.
5. Retrieve a test upload from object storage.
6. Rebuild a test vector index.
7. Measure the actual recovery time.
8. Compare results with the RPO and RTO targets.

A backup that has never been restored in a test is not a proven recovery plan.

## 8. Production readiness review

A **Production Readiness Review (PRR)** checks whether the app, infrastructure, security, and operations are prepared for real users.

### Application

- [ ] Input validation and error handling
- [ ] Authentication and RBAC
- [ ] Tenant and document isolation
- [ ] Database migrations
- [ ] Idempotent background jobs
- [ ] LLM timeouts, retries, and circuit breaker

### Infrastructure

- [ ] Versioned Docker images
- [ ] API and worker deployed separately
- [ ] Managed PostgreSQL configured
- [ ] Redis configured and secured
- [ ] Object storage configured
- [ ] Shared vector database and backup plan

### Observability

- [ ] Structured logs
- [ ] Prometheus metrics
- [ ] Distributed tracing
- [ ] Alerts
- [ ] SLO dashboard

### Operations

- [ ] Backup and restore tested
- [ ] Rollback steps documented
- [ ] Incident response plan
- [ ] Secret rotation plan
- [ ] Capacity planning completed
- [ ] Security review completed

## 9. Measure an SLI carefully

The lesson shows a simple counter for successful and failed API requests. This can help explain the idea, but a production SLI needs more care:

- define which requests count;
- decide which status codes count as success;
- exclude health checks if appropriate;
- calculate the ratio over a defined time window;
- use actual Prometheus time-series data.

For example, a 30-day success ratio could use a PromQL expression like:

```promql
sum(increase(http_requests_total{status=~"2.."}[30d]))
/
sum(increase(http_requests_total[30d]))
```

Use the real metric names and labels exposed by your application. Avoid counting every HTTP 200 as a successful AI answer; service quality may need separate evaluation.

## 10. Incident scenario

Your platform serves 500 concurrent users. At 10:00:

- API P95 latency rises from 1 second to 10 seconds;
- Celery queue depth rises from 100 to 5,000;
- OpenAI 429 errors increase;
- PostgreSQL connections reach 90% of capacity;
- Redis is healthy.

A sensible response:

1. Use metrics and traces to find the slowest part.
2. Reduce LLM concurrency and respect provider limits.
3. Use bounded backoff instead of immediate repeated retries.
4. Check whether workers are increasing database connections too much.
5. Scale workers only if the database and provider can handle more work.
6. Keep API capacity available for user requests.
7. Verify queue depth, latency, provider errors, and database connections recover.
8. Write a postmortem and create prevention tasks.

## 11. Interview questions

1. What is SRE?
2. What is an SLI?
3. What is an SLO?
4. What is an SLA?
5. What is an error budget?
6. What should happen when an error budget is nearly used?
7. What is an incident?
8. What is a blameless postmortem?
9. What is capacity planning?
10. What are RTO and RPO?
11. Why is idempotency important for background jobs?
12. Why is an error rate more useful than a raw error count?
13. How do you prevent a platform from exceeding capacity?
14. What is a Production Readiness Review?

## 12. Day 35 checklist

- [ ] Explained SLI, SLO, and SLA.
- [ ] Calculated the 99.9% availability error budget.
- [ ] Created `deployment/monitoring/slo.md`.
- [ ] Defined API, LLM, and Celery targets.
- [ ] Created an incident response plan.
- [ ] Created a postmortem template.
- [ ] Estimated API and worker capacity.
- [ ] Calculated database connection needs.
- [ ] Documented RPO and RTO.
- [ ] Planned a database and object-storage restore test.
- [ ] Completed a production readiness review.
- [ ] Wrote a root-cause analysis for the incident scenario.

## Week 5 recap

| Day | Topic | Main capability |
|---|---|---|
| 29 | Redis and caching | Distributed cache and rate limits |
| 30 | Celery and job queues | Background processing |
| 31 | API resilience | Retries and circuit breakers |
| 32 | API security | RBAC and secrets |
| 33 | Observability | Logs, metrics, and traces |
| 34 | Cloud deployment | Production architecture |
| 35 | SRE and reliability | SLOs, incidents, and recovery |

## What comes next: Day 36

Day 36 begins AI platform system design:

- gathering requirements;
- high-level and detailed architecture;
- API gateways and model routing;
- multi-tenant systems;
- RAG and vector database design;
- queues and worker scaling;
- cost, performance, and reliability trade-offs.

The goal for Day 35 is to explain how you measure reliability, respond to incidents, plan capacity, recover data, and decide whether an AI platform is ready for production.
