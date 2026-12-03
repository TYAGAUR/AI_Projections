# Day 30: Process Documents in the Background

This guide explains Day 30 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Reading a big document, splitting it into chunks, creating embeddings, and saving them can take a long time.

If FastAPI does all that before replying, the user's browser may wait too long or time out.

Instead, FastAPI can accept the document, create a job, and respond right away. A separate **worker** does the slow work in the background.

```text
User uploads a document
        |
        v
FastAPI saves the file and creates a job
        |
        +----> Returns a job ID quickly
        |
        v
Redis holds a task message
        |
        v
Celery worker processes the file
        |
        +----> Saves chunks to the vector database
        +----> Updates job status in PostgreSQL
        |
        v
User checks the job status
```

## 1. Why use a background worker?

Document processing may need to:

1. receive and check a file;
2. extract its text;
3. split text into chunks;
4. ask an embedding service to create vectors;
5. save the vectors;
6. update the processing status.

Some steps call outside services and may take seconds or minutes.

FastAPI should handle quick web requests. Celery workers should handle long tasks.

## 2. Celery parts

Celery is a Python task-queue system.

| Part | Simple meaning | In this project |
|---|---|---|
| Producer | Sends a task | FastAPI |
| Broker | Holds tasks until a worker can take them | Redis |
| Worker | Performs the task | Celery process |
| Result backend | Stores temporary task results/status | Redis |
| Job database | Stores durable application job records | PostgreSQL |

Example:

```python
process_document.delay(job_id)
```

FastAPI sends the task message, and a worker picks it up later.

The **broker** and **result backend** have different jobs, even if they use the same Redis server:

- Redis database 0: broker messages;
- Redis database 1: Celery results.

PostgreSQL stores the durable job history. Do not treat Celery's result backend as the permanent business record.

## 3. Install packages and configure Redis

Install the Python packages:

```powershell
python -m pip install celery redis
```

Add these to `requirements.txt`:

```text
celery
redis
```

If Redis is already running from Day 29, there is no need to install another Redis server.

When running FastAPI and Celery directly on Windows, use:

```dotenv
REDIS_URL=redis://localhost:6379/0
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/1
```

Inside Docker Compose, use the Redis service name instead of `localhost`:

```dotenv
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/1
```

Inside a container, `localhost` means that container itself. `redis` is the Compose service hostname.

## 4. Project files

Add files like these to your existing project:

```text
AIPlatformGateway/
|-- api/
|   |-- jobs.py
|   |-- documents.py
|   `-- requests.py
|-- config/
|   |-- database.py
|   `-- redis_config.py
|-- models/
|   |-- job_model.py
|   |-- user_model.py
|   `-- request_model.py
|-- schemas/
|   `-- job_schema.py
|-- services/
|   |-- document_processor.py
|   |-- vector_store.py
|   `-- job_service.py
|-- tasks/
|   |-- __init__.py
|   |-- celery_app.py
|   `-- document_tasks.py
|-- main.py
|-- requirements.txt
|-- docker-compose.yml
`-- .env
```

Keep your existing app, router, database, and lifespan configuration.

## 5. Configure the Celery app

Create `tasks/celery_app.py`:

```python
import os

from celery import Celery
from dotenv import load_dotenv

load_dotenv()

BROKER_URL = os.getenv(
    "CELERY_BROKER_URL",
    "redis://localhost:6379/0"
)

RESULT_BACKEND = os.getenv(
    "CELERY_RESULT_BACKEND",
    "redis://localhost:6379/1"
)

celery_app = Celery(
    "ai_platform",
    broker=BROKER_URL,
    backend=RESULT_BACKEND,
    include=["tasks.document_tasks"]
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    task_acks_late=True,
    task_reject_on_worker_lost=True,
    worker_prefetch_multiplier=1,
    result_expires=3600,
    broker_connection_retry_on_startup=True
)
```

In plain language:

- JSON is used to send task data;
- task start times are tracked;
- results expire from Redis after an hour;
- a worker does not reserve too many tasks at once;
- messages can be sent again if a worker is lost.

These settings do **not** guarantee that a task runs exactly once. A task may run more than once after a failure, so task code must be **idempotent**.

Create an empty `tasks/__init__.py` so Python recognizes `tasks` as a package.

## 6. Save job status in PostgreSQL

Users need to know if their document is queued, processing, complete, or failed. Store that information in PostgreSQL.

Create `models/job_model.py` with a `DocumentJob` model. It should contain:

| Field | What it stores |
|---|---|
| `id` | Unique job ID |
| `user_id` | Owner of the job |
| `filename` | Original file name |
| `file_path` | Where the worker can read the saved file |
| `status` | `queued`, `processing`, `retrying`, `completed`, or `failed` |
| `result` | Success details, such as number of chunks |
| `error` | Failure details |
| `created_at` | When the job was created |
| `updated_at` | When its status last changed |

Import the model before existing `Base.metadata.create_all(...)` runs:

```python
from models.job_model import DocumentJob
```

For a learning project, `create_all()` can create the table. Use database migrations, such as Alembic, for production schema changes.

## 7. Build the document task

Create `tasks/document_tasks.py`. The task should:

1. receive a job ID;
2. load the job from PostgreSQL;
3. mark it `processing`;
4. read the saved file;
5. extract text;
6. split the text into chunks;
7. create embeddings and index the chunks;
8. mark the job `completed` or `failed`.

A simplified outline:

```python
from celery import shared_task


@shared_task(
    bind=True,
    name="tasks.process_document",
    autoretry_for=(ConnectionError, TimeoutError),
    retry_backoff=True,
    retry_jitter=True,
    retry_kwargs={"max_retries": 3}
)
def process_document(self, job_id: str):
    # Load the job from PostgreSQL.
    # If already complete, avoid repeating successful work.
    # Mark it processing.
    # Read the file, extract text, chunk, embed, and index.
    # Save completed status, or record failure and raise.
    ...
```

The sample uses synchronous SQLAlchemy and document services inside the worker. Adapt it to the actual functions in your project.

### Important: match your existing service formats

Earlier lessons may make `extract_document_text()` return a list of page records, while `chunk_text()` expects a string. The vector indexer may expect chunk dictionaries with page numbers and chunk indexes.

Do not pass incompatible values between those functions. Convert the extracted pages into text/chunks in the format your existing vector-store function expects. Keep page and source metadata if your RAG system needs it.

### Retries are not exactly-once

If a worker indexes 15 chunks, then crashes before marking the job complete, Celery may deliver the task again.

Use stable IDs and safe upserts so retries do not create duplicate vectors. For example:

```python
chunk_id = f"{document_id}:{chunk_index}"
```

Also consider task time limits, file-size limits, memory limits, and cleanup of temporary files.

## 8. Create the job API

Create `api/jobs.py` with two endpoints:

| Method and path | Purpose |
|---|---|
| `POST /jobs/documents` | Upload a file and queue processing |
| `GET /jobs/{job_id}` | Check processing status |

The upload endpoint should:

1. require an authenticated user;
2. accept only allowed file types;
3. enforce a file-size limit;
4. save the file somewhere both API and worker can access;
5. create a PostgreSQL job owned by the user;
6. send the job ID to Celery;
7. return the job ID without waiting for processing.

Use HTTP **202 Accepted**. It means “we accepted your job; it may still be running.”

An example response:

```json
{
  "job_id": "8c2a1f47-6f4c-4a4e-a1f8-123456789abc",
  "filename": "company_policy.pdf",
  "status": "queued",
  "message": "Document submitted for background processing."
}
```

The status endpoint must check both the job ID and the logged-in user's ID. A user must not be able to inspect another person's job.

Example status flow:

```text
queued -> processing -> completed
                    \-> retrying -> processing
                                 \-> failed
```

### Important reliability gap

A simple upload endpoint may:

1. save the job to PostgreSQL;
2. then publish a task to Redis.

If Redis fails between those steps, PostgreSQL has a queued job but no worker receives it.

A production solution is the **transactional outbox pattern**:

1. save the job and an outbox message in the same database transaction;
2. a separate publisher finds unpublished messages;
3. it sends them to the broker;
4. it records that they were sent;
5. workers safely handle duplicate deliveries.

## 9. Store uploads where both processes can reach them

FastAPI saves the file, but the Celery worker processes it. Both must be able to read the same file.

For local Docker Compose, a shared volume can work:

```yaml
volumes:
  - uploads_data:/app/uploads
```

Mount that same volume in both the API and worker services, and set:

```yaml
UPLOAD_DIR: /app/uploads
```

For production Kubernetes, use object storage such as an S3-compatible service or cloud storage. Do not assume that separate Pods share a local disk.

## 10. Run FastAPI and Celery

You need separate running processes:

1. Redis;
2. FastAPI;
3. a Celery worker.

### Local learning on Windows

Terminal 1:

```powershell
uvicorn main:app --reload
```

Terminal 2:

```powershell
celery -A tasks.celery_app:celery_app worker --loglevel=info --pool=solo
```

The `solo` pool is useful for Windows learning because it uses one worker process. Production Linux containers should use an appropriate worker pool and concurrency setting.

If the worker cannot import the app, check:

- the terminal is in the project root;
- `tasks/__init__.py` exists;
- Celery and other packages are installed;
- the Celery app import path is correct.

### Docker Compose worker

Add a worker service to your existing Compose file:

```yaml
  worker:
    build: .
    container_name: ai-platform-worker
    command: >
      celery -A tasks.celery_app:celery_app
      worker --loglevel=info --concurrency=2
    env_file:
      - .env
    environment:
      DATABASE_URL: postgresql+psycopg://postgres:${POSTGRES_PASSWORD}@db:5432/ai_platform_db
      REDIS_URL: redis://redis:6379/0
      CELERY_BROKER_URL: redis://redis:6379/0
      CELERY_RESULT_BACKEND: redis://redis:6379/1
      UPLOAD_DIR: /app/uploads
    volumes:
      - uploads_data:/app/uploads
    depends_on:
      redis:
        condition: service_healthy
      db:
        condition: service_healthy
    restart: unless-stopped
```

Add the same volume to the API service and declare it at the top level:

```yaml
volumes:
  uploads_data:
```

Preserve the rest of your Compose setup, including the database and Redis services.

Start and inspect:

```powershell
docker compose up --build -d
docker compose logs -f worker
docker compose logs -f api
```

## 11. Test the complete flow

Open:

```text
http://localhost:8000/docs
```

Sign in and authorize Swagger.

1. Use `POST /jobs/documents` to upload a PDF, DOCX, or TXT.
2. Copy the returned `job_id`.
3. Watch worker logs to see the task start.
4. Use `GET /jobs/{job_id}` to check its status.
5. Wait for `completed`.
6. Ask a question with the existing `/rag/ask` endpoint.
7. Sign in as a different user and try to read the first user's job; it should return `404`.

You now may have both:

- `/jobs/documents`: asynchronous upload;
- `/documents/upload`: the earlier synchronous upload.

Avoid indexing the same file through both unless your system deliberately handles duplicate versions.

## 12. Retries and exponential backoff

Temporary problems happen:

- an AI provider times out;
- Redis briefly disconnects;
- a vector database is temporarily unreachable.

**Exponential backoff** means waiting longer before each retry, rather than retrying rapidly:

```text
First attempt: immediately
Retry 1:       about 1 second later
Retry 2:       about 2 seconds later
Retry 3:       about 4 seconds later
```

The actual waits depend on configuration and jitter.

Retry only errors that may be temporary. Do not retry permanent problems such as:

- unsupported file type;
- invalid document;
- bad request data.

Classify errors from the actual provider SDK. The example's `ConnectionError` and `TimeoutError` list may not include every temporary OpenAI SDK error.

Job status should show `retrying` while a retry is expected, and `failed` when retries are exhausted or the error is permanent.

## 13. Failed jobs and dead-letter queues

If a document keeps failing, save its failure details so someone can investigate it.

A **dead-letter queue (DLQ)** is a place to send messages that still fail after allowed retries.

This lesson's PostgreSQL job table is a basic failed-job record. Production systems may add:

- a dedicated failed-task queue;
- alerts and failure monitoring;
- an admin process for safe reprocessing;
- a broker with dead-letter features.

Redis as a Celery broker does not automatically give you the same native dead-letter exchange behavior as RabbitMQ. Retries alone do not create a DLQ.

## 14. Idempotency: make retries safe

**Idempotent** means that running a task more than once does not create unintended extra effects.

Example problem:

1. Worker creates 15 vector chunks.
2. Worker crashes before saving `completed` in PostgreSQL.
3. Celery sends the task again.
4. The same chunks might be inserted twice.

Ways to prevent duplicates:

- use a stable document ID;
- use stable chunk IDs such as `document_id:chunk_index`;
- upsert instead of inserting new random IDs each time;
- track document versions;
- replace or remove old chunks when re-indexing;
- check whether that document version is already indexed.

Celery's late acknowledgment can help work get retried after a worker crash, but it makes idempotency even more important. Design for at-least-once delivery, not exactly-once execution.

## 15. Scale workers separately

If thousands of documents arrive, add workers without necessarily adding API servers:

```text
FastAPI API Pods:     receive user requests
Celery Worker Pods:   process document jobs
Redis:                holds task messages
PostgreSQL:           stores users and job status
Vector database:      stores searchable embeddings
```

Monitor:

| Measurement | Why it matters |
|---|---|
| Queue depth | Number of waiting tasks |
| Queue wait time | How long tasks wait before starting |
| Task duration | Time needed to process a job |
| Worker utilization | Whether workers are busy |
| Failure and retry count | Whether the process or dependencies are unstable |
| Embedding latency | How quickly embeddings are generated |

Do not scale workers using CPU alone. Workers may spend time waiting for an external API.

Too many workers can overload PostgreSQL, the vector database, or the AI provider. Tune concurrency carefully. In Kubernetes, scale API and worker Deployments independently, and consider queue-depth metrics for worker autoscaling.

## 16. Production reliability review

| Learning setup | Production improvement |
|---|---|
| Redis broker | Properly configured highly available broker |
| PostgreSQL job table | Durable lifecycle, recovery, and audit history |
| Shared local volume | Object storage |
| Simple exception retries | Classify temporary and permanent errors |
| Basic completed-status check | Idempotency keys and stable upserts |
| Failed status | Alerts, dead-letter handling, controlled reprocessing |
| Save job, then publish | Transactional outbox |
| Fixed worker count | Scale using queue and workload metrics |
| Worker logs | Metrics, traces, and alerts |

## 17. Interview questions

Try to answer these in your own words:

1. What is Celery?
2. What are a producer, broker, and worker?
3. Why use Redis as a broker?
4. How are broker and result backend different?
5. Why should document processing happen outside the HTTP request?
6. What does HTTP 202 mean?
7. How do you track a job's status?
8. What is exponential backoff?
9. What is a dead-letter queue?
10. What is idempotent task execution?
11. What does `task_acks_late` do?
12. Why pass a file path or object-storage key instead of a huge file in a task message?
13. How do you scale workers separately from API Pods?
14. What happens if a worker crashes during embedding generation?
15. What is the transactional outbox pattern?

## 18. Day 30 checklist

- [ ] Installed Celery and Redis Python packages.
- [ ] Created `tasks/celery_app.py`.
- [ ] Created the PostgreSQL job model.
- [ ] Registered the job model with SQLAlchemy.
- [ ] Created the document-processing Celery task.
- [ ] Matched extraction, chunk, and indexing data formats.
- [ ] Created and registered `api/jobs.py`.
- [ ] Started Redis, FastAPI, and a Celery worker.
- [ ] Uploaded a test document using `POST /jobs/documents`.
- [ ] Saw the job ID and `queued` status.
- [ ] Watched the worker process the job.
- [ ] Checked `completed` or `failed` status.
- [ ] Tested RAG retrieval after completion.
- [ ] Tested user isolation for job status.
- [ ] Explained retry, idempotency, and failure handling.

## Example interview explanation

> FastAPI handles short web requests and sends long document-processing jobs to Celery. Redis holds the task messages, and separate workers extract text, create chunks, and generate embeddings. PostgreSQL stores durable job status so a user can check progress. I use bounded retries with backoff, make tasks idempotent, record failures, and monitor queue depth. In Kubernetes, API and worker workloads are separate so they can be scaled independently.

## What comes next: Day 31

Day 31 covers reliability when external LLM services have problems:

- circuit breakers;
- timeout, retry, and fallback choices;
- exponential backoff and jitter;
- preventing retry storms;
- provider health checks;
- model routing and fallback options.

The Day 30 goal is to upload a document, receive a job ID quickly, let a separate worker process it, and check its final status in PostgreSQL.
