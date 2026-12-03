# Day 27: Run and Monitor Your AI App

This guide explains Day 27 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Your AI Platform Gateway is now running in Kubernetes. But running it is only the beginning. You also need to notice problems, understand what caused them, and recover safely.

Today, you will learn how to:

- release new versions with less downtime;
- undo a bad release;
- check whether a Pod is starting, healthy, and ready;
- collect metrics and display dashboards;
- investigate common Kubernetes problems;
- monitor AI-specific performance such as LLM errors, token use, and RAG search time.

## 1. Ways to release a new version

When you change your app, you need to replace the old version with the new one.

### Recreate

1. Stop all old Pods.
2. Start the new Pods.

This is simple, but users may experience downtime. Use it only when downtime is acceptable or two versions cannot run together.

### Rolling update

Kubernetes gradually replaces old Pods:

```text
Start:     V1  V1  V1
Updating:  V2  V1  V1
           V2  V2  V1
Done:      V2  V2  V2
```

This is a common starting strategy for a FastAPI app because the whole service does not need to stop at once.

### Blue-Green

Keep two environments:

- **Blue:** current version serving users;
- **Green:** new version being tested.

When Green is ready, switch traffic to it. Keep Blue available in case you need to switch back.

### Canary

Send a small share of users to the new version first:

```text
Stable V1: 90% of traffic
Canary V2: 10% of traffic
```

If V2 works well, gradually send more traffic to it.

For AI apps, watch:

- response time;
- LLM errors;
- token use and cost;
- retrieval quality;
- user feedback.

Blue-Green and Canary traffic switching need suitable Ingress, Gateway API, or service-mesh routing. A normal Deployment does not automatically split traffic by percentage.

| Strategy | Downtime risk | Complexity |
|---|---|---|
| Recreate | High | Low |
| Rolling update | Low | Low |
| Blue-Green | Low when routing is configured correctly | Medium |
| Canary | Low when routing is configured correctly | High |

## 2. Configure a rolling update

In `kubernetes/deployment.yaml`, a Deployment can use settings like these:

```yaml
spec:
  replicas: 3

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  minReadySeconds: 10
  progressDeadlineSeconds: 600
```

What the settings mean:

- `replicas: 3`: aim to have three Pods;
- `maxSurge: 1`: Kubernetes may temporarily add one extra Pod;
- `maxUnavailable: 0`: do not intentionally take a currently available Pod away during the update;
- `minReadySeconds: 10`: a new Pod must stay ready for 10 seconds before it counts as available;
- `progressDeadlineSeconds: 600`: report a rollout as stuck if it does not progress within 600 seconds.

With three replicas, Kubernetes may temporarily run four Pods during the update.

Use a specific image version, such as `v1.0` or a commit SHA, rather than relying only on a moving `latest` tag.

## 3. Check rollout history and undo a bad update

If a new version causes errors, first look at the rollout history:

```bash
kubectl rollout history deployment/ai-platform-gateway
```

Inspect a particular revision:

```bash
kubectl rollout history deployment/ai-platform-gateway --revision=1
```

Undo the latest rollout:

```bash
kubectl rollout undo deployment/ai-platform-gateway
```

Wait for the rollback:

```bash
kubectl rollout status deployment/ai-platform-gateway
```

You can select a particular revision:

```bash
kubectl rollout undo deployment/ai-platform-gateway --to-revision=1
```

Then check the Pods:

```bash
kubectl get pods
```

**Important:** A Deployment rollback restores an earlier Pod template. It does not undo database changes, saved data, or changes made by an external API. Use backward-compatible database migrations and keep versioned images.

## 4. Health checks: startup, readiness, and liveness

Kubernetes uses probes to decide what to do with a container.

| Probe | Question |
|---|---|
| Startup | Has the app finished starting? |
| Readiness | Can the app receive requests now? |
| Liveness | Should Kubernetes restart the app? |

### Liveness probe

If it fails repeatedly, Kubernetes restarts the container.

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8000
  initialDelaySeconds: 15
  periodSeconds: 10
```

### Readiness probe

If it fails, Kubernetes stops sending traffic to that Pod until it is ready again.

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 8000
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Startup probe

This helps apps that take a long time to start. Kubernetes waits for startup to succeed before it applies the other probes.

```yaml
startupProbe:
  httpGet:
    path: /health/live
    port: 8000
  failureThreshold: 30
  periodSeconds: 10
```

Add these routes to your existing FastAPI app if equivalent routes do not already exist. Do not create a second `FastAPI()` app in `main.py`.

```python
@app.get("/health/live")
def liveness():
    return {"status": "alive"}


@app.get("/health/ready")
def readiness():
    return {"status": "ready"}
```

For production, readiness may check essential services such as PostgreSQL. Avoid making liveness depend on OpenAI availability: an external provider outage should not cause all your API Pods to restart.

## 5. Monitoring: see what is happening

Monitoring helps answer questions such as:

- How many API requests are coming in?
- How long do requests take?
- How many requests fail?
- Are Pods using too much CPU or memory?
- Are OpenAI calls timing out?
- How many tokens are being used?
- Is RAG search getting slower?

### Prometheus and Grafana

- **Prometheus** collects and stores measurements over time.
- **Grafana** displays measurements as charts and dashboards, and can send alerts.

The basic flow is:

```text
FastAPI exposes metrics
        |
        v
Prometheus collects them
        |
        v
Grafana displays dashboards and alerts
```

### Three parts of observability

| Type | What it is | Example |
|---|---|---|
| Metrics | Numbers measured over time | Request latency, CPU use |
| Logs | Records of individual events | An OpenAI request timed out |
| Traces | The path of one request across services | API → retrieval → LLM |

Together, they help answer both “what happened?” and “why?”

### Useful AI platform measurements

| Metric | Why it matters |
|---|---|
| Request count | Shows traffic |
| Request latency | Shows response speed |
| HTTP error rate | Shows API failures |
| CPU and memory | Shows resource pressure |
| LLM request count and errors | Shows provider activity |
| Token consumption | Helps understand AI costs |
| Embedding latency | Shows document indexing speed |
| Retrieval latency | Shows RAG search speed |
| Ingestion queue depth | Shows whether document work is backing up |

## 6. Expose FastAPI metrics

Install the metrics package:

```bash
python -m pip install prometheus-fastapi-instrumentator
```

Add it to `requirements.txt`:

```text
prometheus-fastapi-instrumentator
```

In `main.py`, import it:

```python
from prometheus_fastapi_instrumentator import Instrumentator
```

After your existing `app = FastAPI(...)` declaration, add:

```python
Instrumentator().instrument(app).expose(
    app,
    endpoint="/metrics"
)
```

Keep your existing routers, database configuration, authentication, and app setup.

Start the app locally:

```bash
uvicorn main:app --reload
```

Open `/metrics` on the local server. It should show metrics in Prometheus text format, such as request counts and request duration.

**Security warning:** Do not expose `/metrics` publicly without access controls. Restrict it to your monitoring network or use an authenticated monitoring setup.

### Basic Prometheus scrape configuration

Create `monitoring/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "ai-platform-gateway"
    metrics_path: /metrics
    static_configs:
      - targets:
          - "ai-platform-service:80"
```

This example assumes Prometheus can reach the Service by that name. In Kubernetes, production setups commonly use service discovery or Prometheus Operator resources instead of fixed Pod addresses.

In Grafana, useful dashboards might show:

- requests per second;
- API latency;
- HTTP 4xx and 5xx errors;
- CPU and memory per Pod;
- LLM failures;
- token use and estimated cost.

For deeper request tracking, consider distributed tracing with OpenTelemetry.

### Avoid high-cardinality metric labels

Labels such as `provider`, `model`, and `endpoint` can be useful.

Do not use a different label value for every user ID, request ID, or document ID. This can create too many separate time series and overload Prometheus. Put per-request identifiers in logs or traces instead.

## 7. Troubleshoot common Kubernetes problems

Start with the Pods and events:

```bash
kubectl get pods
kubectl get events
```

### CrashLoopBackOff

This means the container keeps starting and then crashing.

Possible causes:

- missing environment variables;
- database connection failure;
- invalid configuration;
- Python import error;
- application exception.

Inspect the Pod:

```bash
kubectl describe pod POD_NAME
```

Read current logs:

```bash
kubectl logs POD_NAME
```

Read logs from the previous crashed container:

```bash
kubectl logs POD_NAME --previous
```

### ImagePullBackOff

This means Kubernetes cannot download the image.

Check:

- Docker Hub username;
- image repository name;
- tag;
- whether the repository is private;
- registry credentials.

Inspect events:

```bash
kubectl describe pod POD_NAME
```

For a private Docker Hub image, create a registry Secret. In PowerShell:

```powershell
kubectl create secret docker-registry dockerhub-secret `
  --docker-server=https://index.docker.io/v1/ `
  --docker-username=YOUR_DOCKERHUB_USERNAME `
  --docker-password=YOUR_DOCKERHUB_TOKEN `
  -n ai-platform-dev
```

Reference it in the Pod template:

```yaml
spec:
  imagePullSecrets:
    - name: dockerhub-secret
  containers:
    - name: ai-platform-api
      image: YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:v1.0
```

Use a token with only the permissions needed to download images. Never commit the credentials or generated Secret.

### Pending Pod

A Pod may be waiting because:

- the node has too little CPU or memory;
- a PVC is not bound;
- no node is available;
- a scheduling rule or taint prevents placement.

Inspect events:

```bash
kubectl describe pod POD_NAME
```

Look for messages such as `Insufficient cpu` or `unbound immediate PersistentVolumeClaims`.

### OOMKilled

This means the container was killed after using too much memory.

Possible causes:

- loading a large PDF all at once;
- too many embedding tasks at once;
- oversized chunks;
- too many large LLM contexts.

Possible fixes:

- measure and tune resource limits;
- reduce batch size;
- limit concurrent work;
- stream large files;
- move heavy document processing to separate workers.

### Service does not route traffic

Check whether:

- Service selectors match Pod labels;
- the container port is correct;
- Pods are Ready;
- the app listens on `0.0.0.0`, not only `127.0.0.1`.

Commands:

```bash
kubectl get services
kubectl get endpointslices
kubectl describe service ai-platform-service
```

### Quick troubleshooting table

| Problem | First useful command |
|---|---|
| Pod crashing | `kubectl logs POD_NAME --previous` |
| Image pull failure | `kubectl describe pod POD_NAME` |
| Pod is Pending | `kubectl describe pod POD_NAME` |
| Memory problem | `kubectl describe pod POD_NAME` |
| Service issue | `kubectl get endpointslices` |
| Deployment not updating | `kubectl rollout status deployment/ai-platform-gateway` |
| High CPU or memory | `kubectl top pods` |

## 8. Monitor AI performance, not just server health

An API can be healthy but still give poor AI answers.

For example, one request may take 12 seconds:

```text
Authentication and API work: 0.5 seconds
Vector retrieval:             0.5 seconds
LLM generation:              10.0 seconds
Response formatting:          1.0 second
Total:                        12.0 seconds
```

This example helps show why you should measure each step. The numbers are illustrative, not measurements from your app.

Useful AI-specific metrics include:

| Metric | What it tells you |
|---|---|
| `llm_requests_total` | Number of LLM calls |
| `llm_request_duration_seconds` | How long LLM calls take |
| `llm_tokens_total` | Input and output token use |
| `llm_errors_total` | Provider failures |
| `rag_retrieval_duration_seconds` | Vector search time |
| `rag_chunks_retrieved` | Number of chunks returned |
| `document_processing_duration_seconds` | Document ingestion time |

Infrastructure health and AI quality are different. Pods can be healthy while RAG answers are irrelevant or unsupported. Also evaluate retrieval relevance, groundedness, and answer quality.

Possible alerts:

- HTTP 5xx errors rise above a safe level;
- p95 API latency becomes too high;
- Pods restart repeatedly;
- memory approaches its limit;
- OpenAI errors increase;
- document queue keeps growing.

## 9. A practical incident workflow

Suppose a new release causes more API failures:

1. **Notice:** an alert reports that HTTP 5xx errors increased.
2. **Inspect:** run `kubectl get pods` and `kubectl get events`.
3. **Read evidence:** inspect logs and traces.
4. **Find the cause:** check for an app bug, memory pressure, or provider outage.
5. **Recover:** roll back if the new version caused the problem.
6. **Verify:** check health, latency, and error rates after recovery.

Do not guess and change several things at once. Use logs, metrics, and events to narrow down the cause.

## 10. Interview questions

### What is a rolling deployment?

It replaces old Pods with new ones gradually to reduce downtime.

### Blue-Green or Canary?

- Blue-Green keeps two environments and switches traffic.
- Canary sends a small share of traffic to the new version first.

### What is a rollback?

Restoring an earlier Deployment version after a bad update.

### Readiness or liveness?

- Readiness decides whether the Pod should receive traffic.
- Liveness decides whether Kubernetes should restart it.

### What are Prometheus and Grafana?

- Prometheus collects metrics.
- Grafana displays metrics in dashboards and alerts.

### What is CrashLoopBackOff?

The container keeps crashing, and Kubernetes is waiting longer between restart attempts.

### How do you investigate ImagePullBackOff?

Check Pod events, image name and tag, registry access, and image-pull credentials.

### Logs, metrics, or traces?

- Logs record individual events.
- Metrics measure behavior with numbers over time.
- Traces show how one request moves between services.

### How do you monitor a RAG application?

Track API latency and errors, vector search time, embedding performance, LLM timeouts, token use, document queues, and answer quality.

## 11. Day 27 checklist

- [ ] Understand Recreate, Rolling, Blue-Green, and Canary releases.
- [ ] Configure rolling update settings.
- [ ] Practice rollout history and rollback commands.
- [ ] Create separate startup, readiness, and liveness probes.
- [ ] Add `prometheus-fastapi-instrumentator`.
- [ ] Inspect `/metrics` locally.
- [ ] Understand Prometheus scraping and Grafana dashboards.
- [ ] Practice troubleshooting CrashLoopBackOff.
- [ ] Practice troubleshooting ImagePullBackOff.
- [ ] Explain which AI platform metrics should be monitored.

## 12. Scenario practice

Your app has three Kubernetes replicas. After a new release:

- two Pods are healthy;
- one Pod is in CrashLoopBackOff;
- p95 latency rises from 2 seconds to 9 seconds;
- OpenAI errors increase;
- CPU remains normal.

A good investigation would:

1. check rollout status and Pod events;
2. read current and previous logs for the crashing Pod;
3. compare the release with the previous version;
4. inspect OpenAI errors and timeout metrics;
5. check whether retries or too many simultaneous requests are increasing latency;
6. roll back if the new release caused the issue;
7. confirm health, latency, and error rates recover.

## Week 4 recap

| Day | Topic |
|---|---|
| 22 | Docker and Docker Compose |
| 23 | CI/CD with GitHub Actions |
| 24 | Docker registry and image publishing |
| 25 | Kubernetes fundamentals |
| 26 | Advanced Kubernetes |
| 27 | Monitoring, rollback, and troubleshooting |

## What comes next: Day 28

Day 28 is the Week 4 infrastructure assessment. It covers:

- Docker and Docker Compose;
- GitHub Actions;
- Docker image publishing;
- Kubernetes;
- rolling updates and rollback;
- Prometheus and Grafana;
- production troubleshooting;
- AI platform infrastructure design.

The goal is to explain and troubleshoot the ideas, not just memorize YAML.
