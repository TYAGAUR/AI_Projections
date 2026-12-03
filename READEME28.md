# Day 28: Week 4 Infrastructure Challenge

This guide explains Day 28 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

This is the Week 4 practical assessment. You will connect the infrastructure topics from Days 22–27 and think about how to operate an AI application safely.

The goal is not only to write an API. It is also to understand how to:

- package the app;
- test code automatically;
- publish a versioned app image;
- run several copies in Kubernetes;
- monitor what is happening;
- find and fix problems.

## Week 4 review

| Day | Topic | What you should understand |
|---|---|---|
| 22 | Docker | Images, containers, Dockerfiles, volumes, networks |
| 23 | GitHub Actions | Workflows, jobs, runners, and automated tests |
| 24 | Docker Hub | Build, tag, upload, and download images |
| 25 | Kubernetes | Pods, Deployments, Services, ConfigMaps, Secrets |
| 26 | Advanced Kubernetes | Ingress, storage, namespaces, RBAC, resources |
| 27 | Operations | Rollouts, rollback, health checks, monitoring |
| 28 | Assessment | Connect all the infrastructure concepts |

Before continuing, try to answer:

1. What is the difference between a Docker image and a container?
2. Why does an API container connect to PostgreSQL using `db`, not `localhost`?
3. What is the difference between CI and CD?
4. Why use a fixed Docker image tag in production?
5. How are a Pod, Deployment, and Service related?
6. Why use ConfigMaps and Secrets for different things?
7. How do readiness and liveness probes differ?
8. How does Kubernetes do a rolling update?
9. What does Prometheus collect?
10. Why monitor LLM response time and token use as well as CPU and memory?

## 1. Production architecture challenge

Imagine you are helping build an AI Platform Gateway with:

- 10,000 registered users;
- a FastAPI API with login and JWT authentication;
- PostgreSQL for users and request records;
- document uploads and processing;
- embeddings and vector search for RAG;
- OpenAI API integration;
- background document-processing workers;
- Kubernetes API replicas;
- automated tests and image publishing;
- monitoring, logs, and alerts.

One possible architecture is:

```text
Users
  |
  | HTTPS
  v
Ingress / API Gateway
  | TLS, routing, rate limits
  v
Kubernetes
  |-- FastAPI API Pod 1
  |-- FastAPI API Pod 2
  |-- FastAPI API Pod 3
  |-- Background worker Pods
  |
  |-- PostgreSQL (shared or managed)
  |-- Durable job queue
  |-- Shared or managed vector database
  |-- External LLM and embedding provider
  `-- Prometheus, Grafana, logs, and traces
```

### What each part does

| Part | Job |
|---|---|
| Ingress | Receives outside web traffic and routes it |
| FastAPI Pods | Handle login, API requests, and app logic |
| PostgreSQL | Stores users, request history, and metadata |
| Queue | Holds jobs waiting to be processed |
| Worker Pods | Extract text, split documents, and create embeddings |
| Vector database | Stores and searches embeddings |
| LLM provider | Generates AI answers |
| Prometheus | Collects measurements |
| Grafana | Shows dashboards and alerts |

### Important design ideas

#### Keep API Pods replaceable

API Pods should be **stateless**: important data should not live only in a Pod's memory or local disk. Kubernetes may replace a Pod at any time.

Save important information in shared or durable systems, such as a database, object storage, queue, or managed vector database.

#### Share databases and vector services

Every API replica should use the same appropriately managed PostgreSQL service. Do not run a separate PostgreSQL database inside every API Pod.

The lesson's local ChromaDB setup is useful for learning, but it should not be assumed to work as shared production storage for multiple Pods.

#### Use a durable background queue

An in-memory Python task dictionary disappears when the process restarts.

For reliable document processing, use a queue such as Redis-backed Celery or RabbitMQ-backed workers, along with:

- saved job status;
- retries;
- failure handling;
- protection from accidentally processing a job twice.

#### Scale API servers and workers separately

- API Pods can scale based on requests, latency, or concurrency.
- Worker Pods can scale based on queue length or how long jobs wait.
- Databases and vector services need monitoring for connections, query time, and capacity.

#### More Pods do not mean more LLM capacity

Adding API replicas can send even more requests to the LLM provider. It does not increase your provider's rate limits and might increase costs or errors.

Use concurrency limits, timeouts, limited retries, backoff, and provider-usage monitoring.

## 2. Review your Docker setup

Your project should contain files similar to:

```text
AIPlatformGateway/
|-- api/
|-- config/
|-- models/
|-- schemas/
|-- services/
|-- tests/
|-- main.py
|-- requirements.txt
|-- Dockerfile
|-- docker-compose.yml
|-- .dockerignore
|-- .gitignore
`-- .env
```

### Check the Dockerfile

It should:

- use a suitable Python image;
- set a working directory;
- install dependencies from `requirements.txt`;
- copy application files;
- start Uvicorn on `0.0.0.0`;
- avoid putting secrets and local databases into the image.

Example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Check `.dockerignore`

```text
.venv/
__pycache__/
*.pyc
.env
.git/
.pytest_cache/
chroma_db/
logs/
```

Why exclude these?

- `.env` may contain passwords and API keys;
- `.venv` is a local Python environment, not part of the app image;
- `chroma_db` may contain local data;
- `.git` contains source-control information;
- logs and caches do not belong in the image.

### Review Docker Compose

Compose is useful for local development. It can start the API and PostgreSQL together:

```yaml
services:
  api:
    build: .
    container_name: ai-platform-api
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql+psycopg://postgres:${POSTGRES_PASSWORD}@db:5432/ai_platform_db
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    container_name: ai-platform-db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ai_platform_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d ai_platform_db"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

Use a local `.env` file for a development password:

```dotenv
POSTGRES_PASSWORD=your_local_database_password
```

This is only a development example. Use a proper secret-management system in production.

Inside Compose, the API connects to `db` because that is the database service name. Inside a container, `localhost` means that same container, not the other service.

Start and inspect the services:

```powershell
docker compose up --build
```

In another terminal:

```powershell
docker compose ps
docker compose logs -f api
```

Open:

```text
http://localhost:8000/docs
```

Stop the services:

```powershell
docker compose down
```

Avoid `docker compose down -v` unless you deliberately want to delete named volumes and their data.

## 3. Review CI/CD

A useful pipeline is:

```text
Push code
  -> GitHub Actions installs dependencies
  -> tests run
  -> build image only if tests pass
  -> publish a versioned image
  -> deploy an approved version
```

The test job should run on pushes and pull requests. The image-publishing job should:

- depend on the test job with `needs: test`;
- run only for the intended branch;
- never publish an untrusted pull request;
- use GitHub Secrets for registry credentials.

Example test workflow:

```yaml
name: AI Platform Gateway CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: python -m pytest tests -v
```

Do not use `latest` as your only production image reference. Prefer a version or commit tag, such as:

```text
ai-platform-gateway:v1.1
ai-platform-gateway:commit-a81f3c2
```

A commit tag tells you exactly which source code produced the image.

Store these as GitHub repository secrets when publishing:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

Never put Docker credentials, OpenAI keys, JWT secrets, or production database passwords in YAML or Git.

## 4. Review the Kubernetes Deployment

For this exercise, the folder is named `k8s`:

```text
k8s/
|-- deployment.yaml
`-- service.yaml
```

Example `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: ai-platform-gateway
  labels:
    app: ai-platform-gateway

spec:
  replicas: 3
  selector:
    matchLabels:
      app: ai-platform-gateway

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  template:
    metadata:
      labels:
        app: ai-platform-gateway

    spec:
      containers:
        - name: api
          image: YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:YOUR_COMMIT_TAG
          ports:
            - containerPort: 8000

          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"

          startupProbe:
            httpGet:
              path: /health/live
              port: 8000
            periodSeconds: 5
            failureThreshold: 30

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8000
            periodSeconds: 10
            failureThreshold: 3

          livenessProbe:
            httpGet:
              path: /health/live
              port: 8000
            periodSeconds: 20
            failureThreshold: 3
```

Replace the image placeholder with the image repository and fixed version you published.

The app must provide `/health/live` and `/health/ready`.

What the important settings do:

- `replicas: 3`: aim for three running API Pods;
- `maxSurge: 1`: allow one extra Pod during an update;
- `maxUnavailable: 0`: do not intentionally reduce available Pods during rollout;
- `requests`: help Kubernetes decide where to schedule the Pod;
- `limits`: cap CPU and memory use;
- `startupProbe`: gives the app time to start;
- `readinessProbe`: prevents traffic going to a Pod that is not ready;
- `livenessProbe`: detects a container that should be restarted.

These resource values are examples, not production capacity measurements.

### Create a Service

Create `k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: ai-platform-service

spec:
  type: ClusterIP
  selector:
    app: ai-platform-gateway
  ports:
    - name: http
      port: 80
      targetPort: 8000
      protocol: TCP
```

The Service gives the API Pods one stable internal address. Its selector must match the Pod labels.

### Apply and inspect

If `kubectl` is connected to a learning cluster:

```powershell
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get deployments
kubectl get pods
kubectl get services
kubectl rollout status deployment/ai-platform-gateway
```

To undo a bad rollout:

```powershell
kubectl rollout history deployment/ai-platform-gateway
kubectl rollout undo deployment/ai-platform-gateway
kubectl rollout status deployment/ai-platform-gateway
kubectl get pods
```

A Deployment rollback does not undo database changes or outside effects. Use a separate safe plan for database migrations.

## 5. ConfigMaps and Secrets

Use a **ConfigMap** for non-secret settings:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: ai-platform-config

data:
  OPENAI_MODEL: "your-supported-model"
  LOG_LEVEL: "INFO"
```

Reference it in the container:

```yaml
envFrom:
  - configMapRef:
      name: ai-platform-config
```

Use a **Secret** or a managed secret service for credentials.

Do not commit real secret values. Kubernetes Secret data is base64-encoded, which is not the same as encryption. Production needs encryption at rest, strict RBAC permissions, and preferably an external secret manager.

## 6. Monitor and investigate an incident

A useful dashboard should show:

| Measurement | What it tells you |
|---|---|
| Requests per second | How much traffic is arriving |
| p95 latency | How long 95% of requests take or less |
| HTTP 5xx rate | How many server errors are happening |
| Pod restarts | Whether containers keep failing |
| CPU and memory | Resource use |
| LLM latency | How long the AI provider takes |
| Token use | AI usage and cost trends |
| Retrieval latency | How quickly vector search works |
| Queue depth | How much background work is waiting |
| Worker failures | Whether document processing is failing |

### Incident scenario

At 10:00 AM, you see:

- three API replicas;
- one Pod in `CrashLoopBackOff`;
- p95 latency rose from 2 seconds to 9 seconds;
- OpenAI errors increased;
- CPU and memory look normal.

Investigate in this order:

1. Check the Deployment rollout.
2. Describe the unhealthy Pod and read its events.
3. Read its current and previous logs.
4. Check whether the issue began after a new release.
5. Inspect OpenAI timeouts, rate limits, and provider errors.
6. Use traces or connected logs to find where time is being spent.
7. Decide whether to roll back, lower concurrency, or use an approved provider fallback.
8. Confirm recovery with readiness, p95 latency, error rate, and a representative RAG request.

Useful commands:

```powershell
kubectl get pods
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl get deployments
kubectl get endpointslices
kubectl top pods
```

`kubectl top pods` requires the Kubernetes Metrics API.

Normal CPU and memory do not prove that the app is healthy. The cause could be an LLM provider, rate limit, database connection pool, network call, or queue delay. Adding more API replicas may make provider throttling worse if concurrency is not controlled.

## 7. Assessment questions

Try to answer these without looking at the earlier lessons:

1. What is the difference between an image and a container?
2. Why does Compose use `db` instead of `localhost`?
3. What should happen when CI tests fail?
4. Why use a commit-based Docker image tag instead of only `latest`?
5. How are a Pod, Deployment, and Service related?
6. How are ConfigMaps and Secrets different?
7. What do startup, readiness, and liveness probes do?
8. How does a rolling update reduce release risk?
9. What does `kubectl rollout undo` restore, and what does it not restore?
10. What are metrics, logs, and traces?
11. How would you investigate `CrashLoopBackOff`?
12. Why scale API Pods and document workers separately?
13. Why can local ChromaDB be unsafe with multiple API replicas?
14. How can you protect the platform from LLM rate limits?
15. How would you design a service for 10,000 registered users without assuming all 10,000 are active at once?

## 8. More production interview questions

### How would you handle ten times more API traffic?

Discuss:

- autoscaling;
- rate limiting;
- queues;
- database connection pools;
- caching;
- LLM provider limits.

### How do you prevent duplicate document jobs?

Use idempotency keys, unique job IDs, saved job state, and safe retry handling.

### What if PostgreSQL becomes unavailable?

Use connection timeouts, bounded retries with backoff, readiness checks, circuit breakers, and a recovery plan.

### How do you change a database schema without downtime?

Use backward-compatible **expand-and-contract** migrations: add compatible changes first, update the app, then remove old schema parts later.

### How do you monitor RAG answer quality?

Measure retrieval relevance, groundedness, correct citations, and user feedback. Keep an evaluation dataset for regression checks.

### How do you control LLM costs?

Use per-user quotas, token limits, model selection, caching, budgets, and usage monitoring.

### How do you investigate high latency when Pods are healthy?

Use distributed traces to see time spent in the database, vector search, queue, and LLM provider.

## 9. Completion checklist

- [ ] Reviewed the Dockerfile and `.dockerignore`.
- [ ] Ran the API and PostgreSQL with Docker Compose.
- [ ] Explained the GitHub Actions CI workflow.
- [ ] Explained Docker Hub tags and publishing.
- [ ] Reviewed Kubernetes Deployment and Service YAML.
- [ ] Explained ConfigMap and Secret handling.
- [ ] Explained startup, readiness, and liveness probes.
- [ ] Practiced rollout status and rollback.
- [ ] Reviewed Prometheus and Grafana monitoring.
- [ ] Completed the production incident exercise.
- [ ] Attempted all 15 assessment questions.
- [ ] Explained the 10,000-user architecture.

## 10. Example interview explanation

You could explain the overall design like this:

> I package the FastAPI application with Docker and use Docker Compose for local development. GitHub Actions runs tests before building and publishing a versioned Docker image. Kubernetes runs multiple API replicas behind a Service, with resource limits and health checks. I use rolling updates for releases and roll back if a change causes problems. Prometheus and Grafana help monitor performance, while logs and traces help investigate issues. For AI features, I also monitor token use, provider errors, embedding time, retrieval quality, and background queues.

The important thing is to explain why each piece is used, not just memorize its YAML.

## What comes next: Day 29

Day 29 begins advanced production infrastructure and reliability:

- Redis caching and distributed rate limits;
- background workers with Celery and Redis;
- retries, exponential backoff, and dead-letter queues;
- idempotency and reliable jobs;
- database connection pooling;
- resilience patterns for external LLM APIs.

Complete the exercises and assessment before moving on so you can build on a strong infrastructure foundation.
