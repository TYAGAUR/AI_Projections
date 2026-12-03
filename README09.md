# Day 9: FastAPI Installation, Project Structure, and Your First API

This guide explains Day 9 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Day 9 moves from understanding APIs to building one.

You will create a local FastAPI application, run it in VS Code, and test it through:

- a browser;
- Swagger UI;
- ReDoc.

This application is the foundation of **AIPlatformGateway**.

## 1. What is FastAPI?

FastAPI is a Python framework for building APIs.

It provides:

- fast API development;
- automatic request validation;
- automatic API documentation;
- Python type-hint support;
- async endpoint support;
- integration with databases and AI providers.

## 2. Where FastAPI fits

```text
Frontend application
       |
       | HTTP request
       v
FastAPI backend
       |
       v
Business logic
       |
       +-- Model manager
       +-- Database
       `-- LLM provider
       |
       v
JSON response
       |
       v
Frontend application
```

FastAPI receives a request and coordinates the work needed to create a response.

## 3. Create a project folder

On Windows, a project folder might look like this:

```text
E:\AIDSML\ChtGpt\Day-09\Projects\AIPlatformGateway
```

Open the folder in VS Code.

Open the VS Code terminal and confirm that:

- the terminal is PowerShell;
- the current directory is the project folder.

## 4. Create a virtual environment

```powershell
python -m venv .venv
```

Activate it:

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run in the current terminal:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```powershell
.venv\Scripts\Activate.ps1
```

A virtual environment separates project dependencies from dependencies in other projects.

## 5. Install FastAPI

Upgrade pip:

```powershell
python -m pip install --upgrade pip
```

Install FastAPI with standard development tools:

```powershell
pip install "fastapi[standard]"
```

Verify the installation:

```powershell
pip show fastapi
```

The package should include FastAPI and Pydantic dependencies.

## 6. Create your first FastAPI application

Create `main.py`:

```python
from fastapi import FastAPI


app = FastAPI(
    title="AI Platform Gateway",
    description=(
        "Backend API for managing "
        "AI models and requests"
    ),
    version="1.0.0",
)


@app.get("/")
def home():
    return {
        "message": (
            "Welcome to AI Platform Gateway"
        ),
        "status": "running",
    }


@app.get("/health")
def health_check():
    return {
        "status": "healthy",
        "service": "AI Platform Gateway",
    }


@app.get("/about")
def about():
    return {
        "application": "AI Platform Gateway",
        "framework": "FastAPI",
        "language": "Python",
        "version": "1.0.0",
    }
```

## 7. Understand the code

| Code | Meaning |
|---|---|
| `FastAPI()` | Creates the application |
| `app` | Application instance |
| `@app.get("/")` | Registers a GET endpoint |
| `home()` | Function executed for `/` |
| `return` | Sends JSON-like Python data |
| `@app.get("/health")` | Registers the health endpoint |

### What is a decorator?

```python
@app.get("/health")
def health_check():
    pass
```

The decorator tells FastAPI:

> When a GET request arrives at `/health`, execute `health_check()`.

## 8. Run the application

Run:

```powershell
fastapi dev main.py
```

The development server is usually available at:

```text
http://127.0.0.1:8000
```

Open these URLs:

| Page | Address |
|---|---|
| Home | `http://127.0.0.1:8000/` |
| Health | `http://127.0.0.1:8000/health` |
| About | `http://127.0.0.1:8000/about` |
| Swagger UI | `http://127.0.0.1:8000/docs` |
| ReDoc | `http://127.0.0.1:8000/redoc` |

These URLs work only while the local server is running.

## 9. Test the health endpoint

Open:

```text
http://127.0.0.1:8000/docs
```

Then:

1. expand `GET /health`;
2. click **Try it out**;
3. click **Execute**;
4. inspect the response body;
5. inspect the response status code.

Expected body:

```json
{
  "status": "healthy",
  "service": "AI Platform Gateway"
}
```

Swagger UI allows you to test endpoints without a separate frontend.

## 10. Path parameters

A path parameter receives a value directly from the URL.

Add to `main.py`:

```python
@app.get("/models/{model_id}")
def get_model(model_id: int):
    return {
        "model_id": model_id,
        "message": (
            "Model details retrieved "
            "successfully"
        ),
    }
```

Test:

```text
http://127.0.0.1:8000/models/101
```

Response:

```json
{
  "model_id": 101,
  "message": "Model details retrieved successfully"
}
```

FastAPI reads `model_id: int` and automatically:

- converts the value to an integer;
- validates it;
- generates documentation.

Try:

```text
http://127.0.0.1:8000/models/hello
```

FastAPI should return a validation error because `"hello"` is not an integer.

## 11. Query parameters

Query parameters appear after `?` in a URL.

Add:

```python
@app.get("/search")
def search_models(
    provider: str = "OpenAI",
):
    return {
        "provider": provider,
        "message": "Searching AI models",
    }
```

Try:

```text
http://127.0.0.1:8000/search
```

The default provider is `OpenAI`.

Then:

```text
http://127.0.0.1:8000/search?provider=Anthropic
```

Response:

```json
{
  "provider": "Anthropic",
  "message": "Searching AI models"
}
```

| Parameter | Example |
|---|---|
| Path parameter | `/models/101` |
| Query parameter | `/search?provider=OpenAI` |

Use path parameters to identify a resource.

Use query parameters to search or customize a request.

## 12. Project structure

Create a professional folder layout:

```text
AIPlatformGateway/
|-- main.py
|-- api/
|   |-- __init__.py
|   `-- endpoints.py
|-- services/
|   |-- __init__.py
|   `-- model_service.py
|-- schemas/
|   `-- __init__.py
|-- config/
|   `-- __init__.py
`-- requirements.txt
```

Create `requirements.txt`:

```text
fastapi[standard]
```

Folder responsibilities:

| Folder or file | Responsibility |
|---|---|
| `main.py` | Application entry point |
| `api/` | HTTP routes |
| `services/` | Business logic |
| `schemas/` | Request and response validation |
| `config/` | Application settings |
| `requirements.txt` | Project dependencies |

For today, keep the application in `main.py`.

The folders establish the structure for later lessons.

## 13. Uvicorn and ASGI

### Uvicorn

Uvicorn is an ASGI server that runs FastAPI applications.

FastAPI handles application logic.

Uvicorn handles incoming HTTP connections and communication with the application server.

### ASGI

ASGI means **Asynchronous Server Gateway Interface**.

It is the interface between asynchronous Python web applications and web servers.

An ASGI server can run FastAPI concurrently while other I/O operations are waiting.

## 14. Interview questions

### What is FastAPI?

FastAPI is a Python framework for building APIs.

It uses:

- Python type hints;
- automatic validation;
- generated OpenAPI documentation;
- async support.

### What is Uvicorn?

Uvicorn is an ASGI server that runs asynchronous Python web applications.

### What is ASGI?

ASGI is a standard that lets asynchronous Python web applications communicate with web servers.

### What is a FastAPI decorator?

A decorator such as `@app.get()` registers a Python function as an endpoint.

### What is Swagger UI?

Swagger UI is interactive API documentation.

It can:

- list endpoints;
- show request models;
- show responses;
- send test requests.

### Path parameter versus query parameter

Path parameter:

```text
/models/101
```

It identifies a resource.

Query parameter:

```text
/search?provider=OpenAI
```

It usually searches or customizes a request.

### Why use a virtual environment?

It isolates dependencies and Python package versions for one project.

This prevents one project from changing packages used by another project.

### Why is FastAPI useful for AI applications?

FastAPI provides:

- request validation;
- API routing;
- async support;
- easy model-service integration;
- database integration;
- generated documentation.

## 15. Day 9 assessment

Answer these aloud:

1. What happens internally when you run `fastapi dev main.py`?
2. What is the difference between `@app.get()` and `@app.post()`?
3. Why separate `api/` and `services/`?

### Short answers

1. FastAPI loads `main.py`, finds endpoints, starts Uvicorn and the development server, then accepts local HTTP requests.
2. `@app.get()` registers retrieval; `@app.post()` registers submission or creation.
3. API code handles HTTP concerns. Services contain reusable business logic.

## 16. Day 9 checklist

- [ ] Create the project folder
- [ ] Create and activate `.venv`
- [ ] Install `fastapi[standard]`
- [ ] Build `main.py`
- [ ] Add home, health, and about endpoints
- [ ] Run `fastapi dev main.py`
- [ ] Test Swagger UI
- [ ] Add a path parameter
- [ ] Add a query parameter
- [ ] Create `requirements.txt`
- [ ] Create the proposed folder structure

## What comes next

Day 10 will add:

- GET model listings;
- GET model details;
- POST AI model requests;
- request bodies;
- response JSON;
- Swagger testing.

## Final takeaway

FastAPI turns Python functions into HTTP endpoints.

The core pattern is:

```text
Browser or client
  -> HTTP request
  -> FastAPI route
  -> Python function
  -> business service
  -> JSON response
```
