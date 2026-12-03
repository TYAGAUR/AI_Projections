# Day 22: Put the AI App in Docker

This guide explains Day 22 of the 45-day AI Platform Engineer plan in simple words. It is made for a 15-year-old learner.

## The big idea

Docker packages an application and all of its required software into a repeatable environment called a **container**.

Today, you will containerize the AI Platform Gateway and run it together with PostgreSQL.

After completing the lesson, you should be able to start both parts with one command instead of starting Python and PostgreSQL separately.

## Docker is like a lunch box

Think of Docker like preparing a complete lunch in a special lunch box:

| Docker item | Simple comparison |
|---|---|
| Dockerfile | The recipe |
| Image | The packaged lunch recipe and ingredients |
| Container | A lunch box currently in use |
| Volume | A fridge or storage box that keeps food |
| Docker network | A table where containers can talk |
| Docker Compose | A coordinator that opens and connects every lunch box |

An **image** is reusable. A **container** is a running instance of an image.

## Why Docker is useful

Your platform may contain:

- FastAPI;
- PostgreSQL;
- ChromaDB;
- Redis;
- background workers;
- OpenAI integration.

Setting these up separately on a new computer can be difficult. Docker makes the setup repeatable.

If the container is recreated on another computer, it should contain the same Python version and dependencies.

Docker does not automatically fix:

- wrong API credentials;
- database permissions;
- network configuration;
- secrets;
- application bugs.

## Step 1: Start Docker Desktop

On Windows 11:

1. Open Docker Desktop from the Start menu.
2. Wait until Docker Engine is running.
3. Open a PowerShell terminal in VS Code.

Check Docker:

```bash
docker --version
```

Check Docker Compose:

```bash
docker compose version
```

Check the engine:

```bash
docker info
```

Do not continue if `docker info` says it cannot connect to the Docker daemon.

If necessary:

- start Docker Desktop;
- wait for the engine;
- enable the WSL 2 backend.

## Step 2: Add Docker files

Keep the existing application files. Add these three files to the project root:

```text
AIPlatformGateway/
|-- api/
|-- config/
|-- models/
|-- schemas/
|-- services/
|-- prompts/
|-- tests/
|-- chroma_db/
|-- logs/
|-- main.py
|-- requirements.txt
|-- .env
|-- .gitignore
|-- Dockerfile
|-- .dockerignore
`-- docker-compose.yml
```

## Step 3: Update `requirements.txt`

Make sure these packages exist:

```text
fastapi
uvicorn[standard]
sqlalchemy
psycopg[binary]
python-dotenv
PyJWT
pwdlib[argon2]
python-multipart
openai
chromadb
numpy
pypdf
python-docx
pytest
```

The Docker image uses Python 3.12. This does not change your local Python installation.

## Step 4: Create the Dockerfile

Create a file named exactly `Dockerfile`.

```dockerfile
# Use a stable Python runtime
FROM python:3.12-slim

# Prevent Python from writing bytecode files
ENV PYTHONDONTWRITEBYTECODE=1

# Display Python logs immediately
ENV PYTHONUNBUFFERED=1

# Set the application directory
WORKDIR /app

# Install dependencies before copying application code
COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

# Copy the application source code
COPY . .

# Create directories used by the application
RUN mkdir -p /app/chroma_db /app/logs

# FastAPI runs on port 8000
EXPOSE 8000

# Start FastAPI
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Important Dockerfile instructions

| Instruction | Meaning |
|---|---|
| `FROM` | Chooses the base operating system and Python |
| `WORKDIR` | Sets the folder used inside the image |
| `COPY` | Copies files into the image |
| `RUN` | Runs a command while building the image |
| `EXPOSE` | Documents the container port |
| `CMD` | Starts the app when the container runs |

Use `0.0.0.0` instead of `127.0.0.1` so the app can accept connections from outside the container.

## Step 5: Create `.dockerignore`

Create `.dockerignore` in the project root:

```text
.venv/
venv/
__pycache__/
*.pyc
*.pyo

.env
.env.*

.git/
.gitignore

chroma_db/
*.db

logs/
*.log

.pytest_cache/
.mypy_cache/
.coverage

.vscode/
.idea/
.DS_Store
Thumbs.db
```

This prevents:

- virtual environments;
- cache files;
- local databases;
- logs;
- secrets;
- Git files

from entering the Docker build.

Most importantly, do not copy `.env` into the image. It contains:

- database passwords;
- OpenAI API keys;
- JWT secrets.

## Step 6: Configure `.env`

Keep your existing local settings and add PostgreSQL settings:

```dotenv
# Existing local development database URL
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/ai_platform_db

# Docker PostgreSQL configuration
POSTGRES_USER=postgres
POSTGRES_PASSWORD=REPLACE_WITH_A_STRONG_URL_SAFE_PASSWORD
POSTGRES_DB=ai_platform_db

# OpenAI
OPENAI_API_KEY=YOUR_ACTUAL_OPENAI_API_KEY
OPENAI_MODEL=gpt-5.5
OPENAI_TIMEOUT=30
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

# JWT
JWT_SECRET_KEY=YOUR_LONG_RANDOM_JWT_SECRET
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# RAG
RAG_MIN_SIMILARITY=0.55
```

Replace every placeholder with a real secret.

Create a random URL-safe password:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

An API key for ChatGPT and API billing are separate concepts.

## Step 7: Create `docker-compose.yml`

Docker Compose will start two services:

1. `api`: the FastAPI application;
2. `db`: PostgreSQL.

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile

    container_name: ai_platform_api

    ports:
      - "8000:8000"

    env_file:
      - .env

    environment:
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB:-ai_platform_db}

    volumes:
      - chroma_data:/app/chroma_db
      - logs_data:/app/logs

    depends_on:
      db:
        condition: service_healthy

    restart: unless-stopped

  db:
    image: postgres:16

    container_name: ai_platform_db

    environment:
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB:-ai_platform_db}

    ports:
      - "5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U ${POSTGRES_USER:-postgres} -d ${POSTGRES_DB:-ai_platform_db}
      interval: 10s
      timeout: 5s
      retries: 5

    restart: unless-stopped

volumes:
  postgres_data:
  chroma_data:
  logs_data:
```

## Container communication

The browser enters through:

```text
http://localhost:8000
```

The API container starts FastAPI and exposes port `8000`.

The PostgreSQL container has:

```text
service name: db
port: 5432
```

Inside the API container, use:

```text
postgresql+psycopg://POSTGRES_USER:PASSWORD@db:5432/ai_platform_db
```

Do not use `localhost` for PostgreSQL inside the API container.

Inside a container, `localhost` means that container itself. The Docker network lets containers find each other by service name.

In this setup:

- `db` means the PostgreSQL container;
- `8000` means FastAPI;
- Docker DNS helps containers find each other.

## Step 8: Validate Compose

Open a terminal in the project folder.

Check the final configuration:

```bash
docker compose config
```

This command can display resolved environment values, so do not share its output publicly.

## Step 9: Build and start the app

Run:

```bash
docker compose up --build
```

The first build may take several minutes.

The process is:

1. download `python:3.12-slim`;
2. install Python dependencies;
3. build the API image;
4. download `postgres:16`;
5. initialize PostgreSQL;
6. wait until PostgreSQL passes its health check;
7. start FastAPI.

Keep the terminal open while the containers run.

## Step 10: Verify running containers

Open a second terminal:

```bash
docker compose ps
```

Expected services:

| Container | Status |
|---|---|
| `ai_platform_api` | Running |
| `ai_platform_db` | Running and healthy |

View API logs:

```bash
docker compose logs api
```

View database logs:

```bash
docker compose logs db
```

Follow API logs continuously:

```bash
docker compose logs -f api
```

Press `Ctrl+C` to stop following logs. The containers keep running.

## Step 11: Test the application

### Test Swagger

Open:

```text
http://localhost:8000/docs
```

You should see the existing FastAPI endpoints.

### Test a health endpoint

Open:

```text
http://localhost:8000/health
```

If the project uses a different endpoint, test the existing one instead.

### Test PostgreSQL

Run:

```bash
docker compose exec db pg_isready -U postgres -d ai_platform_db
```

Expected result:

```text
accepting connections
```

### Test RAG

1. Register or sign in.
2. Upload a PDF or TXT document.
3. Test `/documents/search`.
4. Test `/rag/ask`.
5. Check that source information is returned.

## Step 12: Understand volumes

Docker containers can be recreated, and their internal files can be lost.

Named volumes preserve important data:

| Volume | Stores |
|---|---|
| `postgres_data` | PostgreSQL database records |
| `chroma_data` | ChromaDB vectors |
| `logs_data` | Application logs |

Stop the application:

```bash
docker compose down
```

Start it again:

```bash
docker compose up
```

Previously uploaded documents and database records should still exist.

Be careful: this command deletes data:

```bash
docker compose down -v
```

The `-v` flag removes named volumes.

Do not run it unless you intentionally want to erase the database and vector data.

## Step 13: Update `.gitignore`

Make sure `.gitignore` includes:

```gitignore
.venv/
venv/
__pycache__/
*.pyc

.env
.env.*

chroma_db/
logs/
*.log

.pytest_cache/
.coverage

.vscode/
.idea/
```

Never commit:

- `.env`;
- database passwords;
- OpenAI API keys;
- JWT secrets.

## Common Docker problems

| Error | Likely cause | Solution |
|---|---|---|
| Cannot connect to daemon | Docker Engine stopped | Start Docker Desktop |
| Port 8000 already allocated | Another app uses port 8000 | Stop it or change the host port |
| Port 5432 already allocated | Local PostgreSQL uses it | Map port `5433:5432` |
| Password authentication failed | Credentials do not match | Check `.env` and the database volume |
| Connection refused to `localhost:5432` | Wrong container hostname | Use `db:5432` |
| Module not found | Missing dependency | Add it to `requirements.txt` and rebuild |
| OpenAI authentication error | Invalid or missing API key | Check `OPENAI_API_KEY` |

### Change the host PostgreSQL port

```yaml
ports:
  - "5433:5432"
```

The API should still connect using:

```text
db:5432
```

Only Windows host connections use port `5433`.

Changing `POSTGRES_PASSWORD` in `.env` does not change the password inside an already initialized PostgreSQL volume.

## Docker interview questions

### What is an image?

An image is an immutable package containing code, dependencies, and runtime configuration.

### What is a container?

A container is a running instance of an image.

### What is Docker Compose?

Docker Compose starts and coordinates multiple containers using one YAML file.

### Why use volumes?

Volumes preserve data outside a container.

### Why use `db` instead of `localhost`?

Inside the API container, `localhost` means the API container. Docker Compose provides DNS for service names, so the API connects to PostgreSQL using `db`.

### `docker stop` or `docker compose down`?

- `docker stop`: stops a named container;
- `docker compose down`: stops and removes Compose containers and the Compose network;
- named volumes usually remain.

### What does `.dockerignore` do?

It keeps unnecessary and sensitive files out of the Docker build context.

### How would you scale the API?

Options include:

- run multiple API containers;
- place a load balancer in front;
- scale only stateless components;
- keep PostgreSQL and vector storage shared;
- use Redis for caching;
- limit rate and token usage;
- monitor CPU, memory, latency, and failures.

## Day 22 completion checklist

- [ ] Docker Desktop is running.
- [ ] `docker info` works.
- [ ] Created `requirements.txt`.
- [ ] Created `Dockerfile`.
- [ ] Created `.dockerignore`.
- [ ] Created `docker-compose.yml`.
- [ ] Configured PostgreSQL credentials.
- [ ] Started the app with `docker compose up --build`.
- [ ] Verified both containers with `docker compose ps`.
- [ ] Opened Swagger at `http://localhost:8000/docs`.
- [ ] Tested PostgreSQL connectivity.
- [ ] Uploaded a document and tested RAG.
- [ ] Restarted containers and verified persistence.
- [ ] Checked that `.env` is excluded from Git.

## Final assessment

Without looking at your notes, explain:

1. the Docker build and startup process;
2. why PostgreSQL uses `db` instead of `localhost`;
3. what happens to data when a container is recreated;
4. why `.env` should not enter the image;
5. how you would scale the API for 500 users.

## Scenario

Your app works on one laptop but fails on another machine.

The second machine has:

- a different Python version;
- missing packages;
- different PostgreSQL settings.

Docker solves environment and dependency differences.

Docker does not automatically solve:

- secrets;
- database credentials;
- network rules;
- persistent storage configuration;
- model API availability;
- application deployment settings.

You must still supply environment variables and configure deployment infrastructure.

## What comes next: Day 23

Day 23 introduces Redis caching.

You will learn how to:

- cache repeated LLM responses;
- avoid unnecessary API calls;
- reduce response latency;
- store temporary data;
- set cache expiration with TTL;
- connect Redis to FastAPI and Docker Compose.
