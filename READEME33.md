# Day 33: See What Your AI App Is Doing

This guide explains Day 33 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Your AI app uses several parts: FastAPI, PostgreSQL, Redis, Celery workers, a vector database, and an external AI provider.

If one request suddenly takes 25 seconds instead of 5, you need to find out which part is slow. **Observability** is how you understand what is happening inside a system by looking at the information it produces.

Today you will learn about:

- logs;
- metrics;
- distributed traces;
- OpenTelemetry;
- AI-specific monitoring;
- investigating slow or failing requests.

## 1. The three pillars of observability

| Pillar | What it shows | Example |
|---|---|---|
| Logs | Individual events | A document job failed |
| Metrics | Numbers measured over time | API error rate is 2.5% |
| Traces | The journey of a request through services | API → Redis → worker → vector search → LLM |

An easy way to remember:

- Logs tell you **what happened**.
- Metrics tell you **how the system is performing**.
- Traces tell you **where time was spent**.

## 2. Distributed tracing: follow one request

A **trace** is the whole journey of one request.

A **span** is one operation inside that journey.

Example:

```text
Trace ID: abc123

POST /rag/ask                      4,500 ms
  |-- JWT authentication               5 ms
  |-- Redis rate limit                  3 ms
  |-- ChromaDB retrieval              350 ms
  |-- OpenAI response                4,100 ms
  `-- PostgreSQL save                  42 ms
```

This shows that the LLM call took most of the time. Without a trace, you might waste time optimizing the database instead.

Important terms:

- **Trace ID:** identifies the whole request journey.
- **Span ID:** identifies one operation.
- **Parent span:** operation that started another operation.
- **Child span:** operation that happened inside another.
- **Context propagation:** passing trace information between services so spans can be connected.

## 3. Use structured logs

Plain logs can be hard to search:

```text
Document completed
```

Structured logs contain named fields, often as JSON:

```json
{
  "event": "document_processing_completed",
  "job_id": "job-123",
  "chunks_created": 12,
  "duration_ms": 2300,
  "status": "success"
}
```

Create `config/logging_config.py`:

```python
import logging
import os
from logging.config import dictConfig

from pythonjsonlogger.json import JsonFormatter

LOG_LEVEL = os.getenv("LOG_LEVEL", "INFO").upper()


def setup_logging():
    dictConfig({
        "version": 1,
        "disable_existing_loggers": False,
        "formatters": {
            "json": {
                "()": JsonFormatter,
                "fmt": (
                    "%(asctime)s %(levelname)s "
                    "%(name)s %(message)s"
                )
            }
        },
        "handlers": {
            "console": {
                "class": "logging.StreamHandler",
                "formatter": "json"
            }
        },
        "root": {
            "handlers": ["console"],
            "level": LOG_LEVEL
        }
    })
```

Install the formatter:

```powershell
python -m pip install python-json-logger
```

Call the setup once in your existing `main.py`:

```python
from config.logging_config import setup_logging

setup_logging()
```

Keep the existing FastAPI application, routers, and lifespan configuration.

### Record operation time

You can measure how long an operation takes:

```python
import logging
import time

logger = logging.getLogger("ai_platform.monitoring")


def log_operation(
    operation: str,
    status: str,
    duration_ms: float
):
    logger.info(
        "operation_completed",
        extra={
            "event": "operation_completed",
            "operation": operation,
            "status": status,
            "duration_ms": round(duration_ms, 2)
        }
    )


start = time.perf_counter()
try:
    # Call the existing service here.
    ...
except Exception:
    logger.exception("LLM generation failed")
    raise
finally:
    duration_ms = (time.perf_counter() - start) * 1000
    log_operation(
        operation="llm_generation",
        status="finished",
        duration_ms=duration_ms
    )
```

Adapt this pattern to your current service. Keep existing retry, circuit-breaker, token-usage, model-routing, and response logic.

**Never log** API keys, passwords, JWTs, authorization headers, private documents, or confidential prompts. User and request identifiers may be useful in protected logs, but follow your organization's privacy rules.

## 4. Prometheus metrics

Prometheus collects numeric measurements, such as:

- request count;
- request duration;
- HTTP error count;
- LLM latency;
- token use;
- Celery task failures.

Install the FastAPI instrumentator:

```powershell
python -m pip install prometheus-fastapi-instrumentator
```

In the existing `main.py`, add:

```python
from prometheus_fastapi_instrumentator import Instrumentator

Instrumentator().instrument(app).expose(
    app,
    endpoint="/metrics"
)
```

Do not create a second `FastAPI()` app. Start the server and open:

```text
http://127.0.0.1:8000/metrics
```

You should see metrics in Prometheus text format.

**Security warning:** Do not expose `/metrics` publicly without protection. Restrict it to your monitoring network or an authenticated monitoring setup.

## 5. OpenTelemetry and traces

**OpenTelemetry** is a toolkit for creating and exporting traces, metrics, and logs. A tracing backend such as Jaeger or Grafana Tempo can display the trace data.

Install the packages used in the lesson:

```powershell
python -m pip install `
  opentelemetry-api `
  opentelemetry-sdk `
  opentelemetry-exporter-otlp-proto-http `
  opentelemetry-instrumentation-fastapi `
  opentelemetry-instrumentation-sqlalchemy
```

Create `config/telemetry_config.py`:

```python
import os

from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import (
    OTLPSpanExporter
)
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor


def setup_telemetry():
    resource = Resource.create({
        "service.name": "ai-platform-gateway",
        "service.version": "1.0.0",
        "deployment.environment": os.getenv(
            "APP_ENV",
            "development"
        )
    })

    provider = TracerProvider(resource=resource)
    endpoint = os.getenv("OTEL_EXPORTER_OTLP_TRACES_ENDPOINT")

    if endpoint:
        exporter = OTLPSpanExporter(endpoint=endpoint)
        provider.add_span_processor(
            BatchSpanProcessor(exporter)
        )

    trace.set_tracer_provider(provider)
    return trace.get_tracer("ai-platform-gateway")
```

The exporter endpoint is optional. Without an exporter, your app can create spans, but it will not send them to an external tracing system.

Example `.env` settings when you have an OTLP-compatible collector:

```dotenv
APP_ENV=development
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4318/v1/traces
```

In your existing `main.py`, after creating the app, instrument it once:

```python
from config.telemetry_config import setup_telemetry
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

tracer = setup_telemetry()
FastAPIInstrumentor.instrument_app(app)
```

### Add a custom RAG span

Create a span around vector retrieval:

```python
from opentelemetry import trace

tracer = trace.get_tracer("ai-platform-gateway")


def retrieve_with_trace(question, user_id, top_k):
    with tracer.start_as_current_span(
        "rag.vector_retrieval"
    ) as span:
        span.set_attribute("rag.top_k", top_k)

        try:
            results = search_document_chunks(
                question=question,
                user_id=user_id,
                top_k=top_k
            )
            span.set_attribute(
                "rag.retrieved_chunks",
                len(results)
            )
            return results
        except Exception as exc:
            span.record_exception(exc)
            span.set_status(
                trace.Status(trace.StatusCode.ERROR)
            )
            raise
```

Adapt the call to your existing search function and its return format.

### Trace PostgreSQL and Celery

For SQLAlchemy tracing, instrument the engine once:

```python
from opentelemetry.instrumentation.sqlalchemy import (
    SQLAlchemyInstrumentor
)

SQLAlchemyInstrumentor().instrument(engine=engine)
```

For Celery:

```powershell
python -m pip install opentelemetry-instrumentation-celery
```

Initialize Celery instrumentation once inside the worker process:

```python
from opentelemetry.instrumentation.celery import CeleryInstrumentor

CeleryInstrumentor().instrument()
```

Do not assume the API trace automatically connects to a Celery task. Verify that trace context is passed through the broker and received by the worker. Instrumentation behavior can depend on configuration and package versions.

## 6. AI-specific monitoring

Traditional server metrics are not enough. A Pod can be healthy and return HTTP 200 while the AI answer is wrong or poorly supported.

Useful measurements:

| Metric | What it measures |
|---|---|
| LLM request count | Number of model calls |
| LLM request duration | How long model calls take |
| Token usage | Actual input and output tokens |
| LLM errors | Provider failures |
| Embedding duration | Time to create embeddings |
| RAG retrieval duration | Vector-search time |
| Retrieved chunk count | Number of passages returned |
| Celery task duration | Background-job time |
| Celery task failures | Failed background jobs |

Example custom metrics:

```python
from prometheus_client import Counter, Gauge, Histogram

LLM_REQUESTS = Counter(
    "llm_requests_total",
    "Total LLM requests",
    ["provider", "model", "status"]
)

LLM_LATENCY = Histogram(
    "llm_request_duration_seconds",
    "LLM request duration",
    ["provider", "model"]
)

LLM_TOKENS = Counter(
    "llm_tokens_total",
    "Total LLM tokens consumed",
    ["provider", "model", "token_type"]
)

RAG_RETRIEVAL_LATENCY = Histogram(
    "rag_retrieval_duration_seconds",
    "RAG retrieval duration"
)

CELERY_TASK_FAILURES = Counter(
    "celery_task_failures_total",
    "Total failed Celery tasks",
    ["task_name"]
)

ACTIVE_WORKERS = Gauge(
    "ai_platform_active_workers",
    "Number of active AI workers"
)
```

Use labels with a small number of possible values, such as provider, model, and status. Do not use prompt text, user IDs, request IDs, or document IDs as metric labels. Too many unique label combinations can overwhelm Prometheus.

Record token counts from actual provider usage information, not estimates based on text length.

## 7. Build useful dashboards

A production AI platform dashboard can have sections for:

### Application

- requests per second;
- HTTP 4xx and 5xx rates;
- P50, P95, and P99 latency.

### LLM provider

- provider errors;
- model latency;
- token use and cost;
- retries;
- circuit-breaker state.

### Infrastructure

- CPU and memory;
- PostgreSQL connections;
- Redis health;
- Celery queue depth;
- worker failures.

### RAG quality

- retrieval latency;
- retrieval relevance;
- insufficient-context rate;
- faithfulness results;
- valid source citations.

Infrastructure health and AI answer quality are separate things. Monitor both.

## 8. Investigate a slow request

Suppose:

```text
Normal P95 latency: 2 seconds
Current P95 latency: 12 seconds
HTTP error rate: 8%
LLM provider errors: 15%
```

Investigate in this order:

1. Use Prometheus to see when latency and errors changed.
2. Find slow requests using trace IDs.
3. Inspect the LLM spans and provider error logs.
4. Check Redis, Celery queue depth, and PostgreSQL health.
5. Apply a safe fix: controlled retry, provider fallback, traffic limit, or rollback.
6. Confirm latency and errors return to normal.

Useful local Docker commands:

```powershell
docker compose ps
docker compose logs -f api
docker compose logs -f worker
docker compose logs -f redis
docker stats
```

Useful Kubernetes commands:

```powershell
kubectl get pods
kubectl top pods
kubectl logs POD_NAME
kubectl describe pod POD_NAME
kubectl get services
kubectl get endpointslices
```

## 9. Interview questions

1. What is observability?
2. What are logs, metrics, and traces?
3. What is the difference between a trace and a span?
4. Why is tracing useful for an AI application?
5. What does OpenTelemetry do?
6. What do Prometheus and Grafana do?
7. What is P95 latency?
8. How would you measure LLM latency?
9. How would you find slow RAG retrieval?
10. How do you connect FastAPI traces to Celery worker traces?
11. Why should user IDs not be metric labels?
12. How would you investigate a sudden jump in token use?

## 10. Scenario practice

Your system has:

- 500 users making requests at the same time;
- three FastAPI replicas;
- four Celery workers;
- PostgreSQL, Redis, and ChromaDB;
- an external LLM provider.

Users say document processing is slower than normal.

A useful observability plan:

1. **Logs:** record job creation, worker start, extraction, embedding, indexing, and failure events.
2. **Metrics:** track queue depth, queue wait time, task duration, worker failures, embedding latency, and database/vector-store latency.
3. **Traces:** connect the API request to the queued job and its worker operations where context propagation supports it.
4. **Provider monitoring:** track LLM/embedding latency, timeouts, rate limits, and errors.
5. **Alerts:** notify the team if the queue keeps growing, workers repeatedly fail, or processing time exceeds a target.
6. **Investigate:** use a job ID and trace to find which step became slow.
7. **Recover:** fix the bottleneck, scale workers carefully, or use a controlled retry strategy.

## 11. Day 33 checklist

- [ ] Installed and configured structured JSON logging.
- [ ] Added operation timing around an LLM call.
- [ ] Confirmed the Prometheus `/metrics` endpoint works.
- [ ] Installed OpenTelemetry packages.
- [ ] Created `config/telemetry_config.py`.
- [ ] Instrumented the existing FastAPI app.
- [ ] Added a span around RAG retrieval.
- [ ] Instrumented SQLAlchemy once per engine.
- [ ] Initialized Celery tracing inside the worker.
- [ ] Added custom LLM and RAG metrics.
- [ ] Tested the API and inspected logs.
- [ ] Wrote a sample incident and root-cause explanation.

## What comes next: Day 34

Day 34 covers production deployment and cloud infrastructure:

- cloud deployment architecture;
- managed PostgreSQL and Redis;
- object storage for uploads;
- load balancing and autoscaling;
- production environment settings;
- release and rollback strategies;
- cost and reliability planning.

The goal for Day 33 is to trace one RAG request from FastAPI through retrieval and LLM generation, find the slow part, and monitor the overall platform.
