# Day 34: Deploy Your AI App in the Cloud

This guide explains Day 34 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Your app may work on your computer, but a production service needs to keep working when:

- your computer is turned off;
- many users arrive at once;
- one API container crashes;
- a worker needs to process lots of documents;
- a database or AI provider has a problem.

Today, you will learn how to move the AI Platform Gateway from a local setup to a cloud architecture that can scale and recover.

## 1. Local development versus production

A local setup might run FastAPI, PostgreSQL, Redis, and ChromaDB on one computer.

That is useful for learning, but it has limits:

- your computer can shut down;
- local files may disappear when a container is replaced;
- one API process can become overloaded;
- different containers may not share uploaded files;
- a local `.env` file is not a production secret-management system.

Production separates the app processes from the services that store important data.

```text
Users
  |
  v
Load Balancer
  |
  +-- FastAPI API instance 1
  `-- FastAPI API instance 2
          |
          +-- Managed PostgreSQL
          +-- Managed Redis
          +-- Shared Vector Database
          +-- Object Storage for documents
          +-- External LLM provider
          `-- Celery worker queue and workers
```

The key idea is:

> Keep API servers replaceable and stateless. Keep important data in reliable storage services.

## 2. Cloud building blocks

### Compute

**Compute** is where your application code runs. It could be:

- a virtual machine;
- a Docker container;
- a Kubernetes Pod;
- a managed container service;
- a serverless function.

Your AI platform has two different kinds of compute:

| Workload | Job |
|---|---|
| FastAPI API | Responds to web requests |
| Celery worker | Processes documents and other long tasks |

Keep them separate. If 1,000 document uploads arrive, you can add workers without unnecessarily adding API servers.

### Load balancer

A **load balancer** spreads requests across healthy API instances:

```text
User requests
     |
     v
Load balancer
  |     |     |
 API 1 API 2 API 3
```

If API 2 becomes unhealthy, health checks should stop sending new requests to it.

## 3. Cloud networking and safety

Do not expose every service to the public internet.

| Network part | Simple purpose |
|---|---|
| VPC or VNet | A private network in the cloud |
| Public subnet | Holds internet-facing components |
| Private subnet | Holds internal apps and data services |
| Security group or firewall | Controls which connections are allowed |
| DNS | Turns a name into a network address |
| TLS | Encrypts connections |

A common design:

```text
Public network:
  HTTPS load balancer

Private application network:
  FastAPI containers
  Celery workers

Private data network:
  PostgreSQL
  Redis
  Vector database
```

The PostgreSQL database should not accept connections directly from the public internet.

Example internal traffic rules:

| Source | Destination | Example port |
|---|---|---:|
| Internet | HTTPS load balancer | 443 |
| Load balancer | FastAPI | 8000 |
| FastAPI | PostgreSQL | 5432 |
| FastAPI | Redis | 6379 |
| Celery worker | Redis | 6379 |
| Celery worker | PostgreSQL | 5432 |

These are examples of private service-to-service connections, not instructions to expose database ports publicly.

## 4. Use managed services for important data

### PostgreSQL

PostgreSQL may store:

- user accounts;
- job status;
- AI request history;
- token usage;
- audit records.

For production, a managed PostgreSQL service is often safer and easier to operate than running a database inside an ordinary app container. Depending on the provider and configuration, managed services can offer backups, monitoring, maintenance, and recovery tools.

All API replicas and workers should connect to the same logical application database.

### Redis

Redis may support:

- caching;
- rate limiting;
- Celery messages;
- Celery task results.

Use an appropriately secured and operated managed service or cluster. Redis logical databases can separate uses, for example:

| Redis database | Example use |
|---|---|
| DB 0 | Celery broker |
| DB 1 | Celery result backend |
| DB 2 | Cache |
| DB 3 | Rate limiting |

This is organization, not a security boundary. These logical databases still share the Redis server's resources and access controls.

### Object storage for documents

In the learning app, uploads may be saved to a local folder. That fails when the API and worker run on different machines:

```text
API saves file on its local disk
            |
            v
Worker runs elsewhere and cannot find that file
```

Object storage, such as S3-compatible storage, Azure Blob Storage, or Google Cloud Storage, gives API and worker services access to the same file.

A safer upload flow:

1. User asks to upload a document.
2. FastAPI checks the user's identity and permissions.
3. The app creates a short-lived upload permission or URL.
4. The file is stored in object storage.
5. PostgreSQL records a job.
6. Celery receives a small job ID or object key.
7. A worker downloads the file, extracts text, creates chunks, and generates embeddings.
8. The worker saves vectors and updates job status.

Do not put a huge PDF inside the queue message. Pass a job ID or object key instead.

Use short-lived upload URLs with limited permissions. Check file contents on the server even when the file extension looks correct.

### Vector database

Local ChromaDB persistence is useful for development and a single instance. Multiple production replicas need a shared and reliable vector search design.

Options include:

- managed Chroma;
- Pinecone;
- Qdrant;
- Weaviate;
- PostgreSQL with pgvector.

Choose based on:

- tenant and metadata filtering;
- search speed;
- indexing speed;
- backups and recovery;
- scale;
- cost.

Do not let multiple independent processes write to the same local ChromaDB files and assume it is safe.

## 5. Containers and production configuration

An API container and worker container can use the same Docker image, but start different commands.

API:

```text
uvicorn main:app --host 0.0.0.0 --port 8000
```

Worker:

```text
celery -A tasks.celery_app:celery_app worker --loglevel=info --concurrency=2
```

Do not bake secrets into the image. Provide settings when the service starts, using the cloud provider's secret system:

```dotenv
APP_ENV=production
OPENAI_API_KEY=provided_by_secret_manager
DATABASE_URL=managed_postgres_connection
REDIS_URL=managed_redis_connection
CELERY_BROKER_URL=managed_redis_connection
CELERY_RESULT_BACKEND=managed_redis_connection
OPENAI_TIMEOUT=30
```

These values are placeholders. Do not copy real production credentials into a tracked file.

## 6. Scale API servers and workers independently

### Vertical scaling

Give one instance more resources:

```text
2 CPU, 4 GB RAM -> 4 CPU, 8 GB RAM
```

### Horizontal scaling

Add more instances:

```text
API 1 -> API 1, API 2, API 3, API 4
```

Stateless FastAPI services are often good candidates for horizontal scaling.

Scale workers based on:

- number of queued jobs;
- how long jobs wait;
- average processing time;
- worker failures;
- AI provider quotas;
- database connection capacity;
- vector database capacity.

Do not blindly add workers. Too many simultaneous jobs can overload PostgreSQL, the vector database, or the AI provider.

## 7. Deploy changes safely

A production delivery pipeline can work like this:

```text
Developer pushes code
        |
        v
GitHub Actions runs tests
        |
        v
Build and publish a versioned Docker image
        |
        v
Deploy to staging
        |
        v
Run smoke tests
        |
        v
Production approval
        |
        v
Deploy to production and check health
```

Keep development, staging, and production separate. Use separate databases, credentials, storage buckets, and provider settings.

Use immutable image versions such as `v1.3.0` or a commit SHA, not only `latest`.

If version `v1.4.0` has a bug, deploy the previous known-good version, such as `v1.3.0`.

Remember: rolling back the application does not undo database migrations or changes to external data. Design schema changes so old and new application versions can work safely during deployment.

## 8. Cloud provider examples

Cloud providers have similar services with different names:

| Need | AWS | Azure | Google Cloud |
|---|---|---|---|
| Kubernetes | EKS | AKS | GKE |
| Container registry | ECR | ACR | Artifact Registry |
| Managed PostgreSQL | RDS | Azure Database for PostgreSQL | Cloud SQL |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Secret storage | Secrets Manager | Key Vault | Secret Manager |
| Load balancing | ELB / ALB | Application Gateway | Cloud Load Balancing |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |

You do not need to master every provider at once. Learn one provider's services deeply; the main architecture ideas transfer.

## 9. Keep storage code independent from one cloud

An abstraction lets the rest of the app use a simple storage interface instead of calling one provider's SDK everywhere.

Example interface for `services/storage_service.py`:

```python
from abc import ABC, abstractmethod


class ObjectStorage(ABC):
    @abstractmethod
    def upload_file(
        self,
        file_bytes: bytes,
        object_key: str,
        content_type: str
    ):
        ...

    @abstractmethod
    def download_file(self, object_key: str):
        ...

    @abstractmethod
    def delete_file(self, object_key: str):
        ...
```

This is only an interface; it does not upload anything yet. A provider-specific implementation will use that provider's SDK.

The document-processing code can then request:

```python
file_bytes = storage.download_file(object_key)
```

The storage implementation handles how the file is downloaded.

## 10. Backups and recovery

Production systems need plans for when data or services fail.

| Component | Example recovery plan |
|---|---|
| PostgreSQL | Automated backups and point-in-time recovery |
| Object storage | Versioning and lifecycle rules |
| Vector database | Supported snapshots or backups |
| Redis | Persistence or a plan to rebuild data |
| Docker images | Keep immutable release versions |
| Configuration | Version-control non-secret settings |

Redis cache values and Celery messages may not need the same durability. Decide which Redis data must survive an outage and how to recover queued jobs.

### RPO and RTO

- **RPO (Recovery Point Objective):** how much recent data loss is acceptable.
- **RTO (Recovery Time Objective):** how long the service may be unavailable before it must recover.

Example goals:

| Goal | Example |
|---|---|
| RPO | No more than 15 minutes of data loss |
| RTO | Restore service within 1 hour |

These are example targets. A business chooses real targets based on the importance and cost of the service.

### Common failures

| Failure | Possible response |
|---|---|
| API instance crashes | Route traffic to healthy replicas |
| Worker crashes | Retry or redeliver the job; make processing idempotent |
| PostgreSQL unavailable | Use controlled degradation and recovery |
| Redis unavailable | Handle dependent features safely |
| LLM provider unavailable | Use bounded retries, a suitable fallback, or a clear error |
| Object storage unavailable | Retry temporary errors and preserve job state |

Document jobs should be idempotent: a retry should not create duplicate vectors or business records.

## 11. Design exercise: 10,000 users, 500 active

Suppose your platform has 10,000 registered users and 500 users making requests at the same time. They can ask AI questions, upload documents, search with RAG, view job history, and check token use.

A possible starting design:

```text
Internet / HTTPS
       |
       v
Load Balancer
       |
       +-- FastAPI replicas (start with a few)
       |
       +-- Celery workers (scale based on the queue)
       |
       +-- Managed PostgreSQL
       +-- Managed Redis
       +-- Object storage
       +-- Shared vector database
       `-- External LLM provider
```

Questions to answer:

1. Why use a load balancer?
2. Why deploy API and workers separately?
3. Why use managed PostgreSQL?
4. Why is object storage better than a container's local disk?
5. How do you prevent tenant data leaks?
6. What do you do if the queue reaches 5,000 jobs?
7. What happens if the LLM provider is unavailable?
8. How do you recover a deleted document?

## 12. Interview questions

### What is cloud computing?

Using computing resources such as servers, storage, databases, and networks through a cloud provider.

### Vertical versus horizontal scaling?

- Vertical: make one instance bigger.
- Horizontal: add more instances.

### What is a load balancer?

A service that sends incoming requests across healthy app instances.

### What is a VPC?

A private, logically isolated network in a cloud environment.

### Why use private subnets?

To keep databases and internal services from being reached directly from the public internet.

### What is managed PostgreSQL?

A cloud-hosted database where the provider operates some parts of database management, depending on the service and configuration.

### What is object storage?

A service for storing files such as PDFs, images, and backups.

### Why not save uploads only in a container?

Containers can be replaced, and their local files are not reliable shared storage for many instances.

### What is autoscaling?

Automatically adding or removing compute based on signals such as traffic or queue depth.

### What is a registry?

A place to store container images. A container runtime downloads and runs those images.

### What are RPO and RTO?

- RPO: acceptable data-loss window.
- RTO: target time to restore service.

### How would you scale document processing?

Use a queue, independently scaled workers, shared object storage, idempotent jobs, and autoscaling based on queue length and wait time.

## 13. Day 34 checklist

- [ ] Drew the production architecture.
- [ ] Separated API and worker responsibilities.
- [ ] Identified public and private network areas.
- [ ] Chose a managed PostgreSQL approach.
- [ ] Chose a managed Redis approach.
- [ ] Designed object storage for uploads.
- [ ] Chose a shared vector database design.
- [ ] Created a storage abstraction.
- [ ] Separated development, staging, and production settings.
- [ ] Listed API and worker autoscaling signals.
- [ ] Defined backup, RPO, and RTO goals.
- [ ] Documented deployment and rollback steps.

## What comes next: Day 35

Day 35 introduces production readiness and SRE:

- SLI, SLO, and SLA;
- error budgets;
- incident response;
- capacity planning;
- reliability testing;
- disaster recovery;
- production readiness reviews.

The goal for Day 34 is to explain how FastAPI, PostgreSQL, Redis, Celery, RAG storage, and the LLM provider work together in a cloud deployment—and how the platform scales and recovers.
