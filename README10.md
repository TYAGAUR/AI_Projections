# Day 10: FastAPI GET and POST Endpoints for an AI Request API

This guide explains Day 10 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Day 10 builds the first working version of **AIPlatformGateway**.

The API will support:

- listing AI models;
- retrieving one model;
- submitting an AI request;
- validating JSON request bodies;
- returning structured JSON responses.

This version uses simulated token counts. It does not yet call a real LLM provider.

## 1. GET versus POST

An API endpoint is a URL that another application uses to communicate with a backend.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | `GET /models` |
| GET | Retrieve one resource | `GET /models/gpt-4o` |
| POST | Submit data for processing or creation | `POST /requests` |

### GET example

```text
GET /models
```

returns the available model configuration.

### POST example

```text
POST /requests
```

with JSON such as:

```json
{
  "model": "gpt-4o",
  "prompt": "Explain Retrieval Augmented Generation",
  "max_tokens": 500
}
```

## 2. Open the existing project

Open:

```text
E:\AIDSML\ChtGpt\AI_Projections
```

or your existing `AIPlatformGateway` folder in VS Code.

Activate the virtual environment:

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

No need to reinstall FastAPI if it is already installed.

## 3. Project structure

Create:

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
|   |-- __init__.py
|   `-- request_schema.py
|-- config/
|   |-- __init__.py
|   `-- models_config.py
`-- requirements.txt
```

| Folder or file | Responsibility |
|---|---|
| `main.py` | Starts FastAPI |
| `api/` | Defines HTTP routes |
| `services/` | Contains business logic |
| `schemas/` | Defines request and response structures |
| `config/` | Stores model configuration |
| `requirements.txt` | Lists dependencies |

## 4. Model configuration

Create `config/models_config.py`:

```python
AVAILABLE_MODELS = {
    "gpt-4o": {
        "id": "gpt-4o",
        "name": "GPT-4o",
        "provider": "OpenAI",
        "type": "LLM",
        "status": "active",
    },
    "claude-3-5-sonnet": {
        "id": "claude-3-5-sonnet",
        "name": "Claude 3.5 Sonnet",
        "provider": "Anthropic",
        "type": "LLM",
        "status": "active",
    },
    "gemini-2.0-flash": {
        "id": "gemini-2.0-flash",
        "name": "Gemini 2.0 Flash",
        "provider": "Google",
        "type": "LLM",
        "status": "active",
    },
}
```

This is currently an in-memory Python dictionary.

It is not a database.

## 5. Pydantic request and response schemas

Create `schemas/request_schema.py`:

```python
from pydantic import BaseModel, Field


class AIRequest(BaseModel):
    model: str = Field(
        ...,
        description="AI model identifier",
    )

    prompt: str = Field(
        ...,
        min_length=1,
        description="Prompt submitted by the user",
    )

    max_tokens: int = Field(
        default=500,
        ge=1,
        le=4000,
        description="Maximum output tokens",
    )


class AIResponse(BaseModel):
    request_id: str
    model: str
    status: str
    input_tokens: int
    output_tokens: int
    total_tokens: int
    message: str
```

### Pydantic meanings

| Part | Meaning |
|---|---|
| `BaseModel` | Defines structured and validated data |
| `Field(...)` | Defines requirements and metadata |
| `...` | The field is required |
| `default=500` | Use 500 when absent |
| `ge=1` | Greater than or equal to 1 |
| `le=4000` | Less than or equal to 4000 |

For example, `max_tokens: 0` fails validation.

## 6. Business logic service

Create `services/model_service.py`:

```python
import uuid

from config.models_config import AVAILABLE_MODELS
from schemas.request_schema import (
    AIRequest,
    AIResponse,
)


def get_all_models():
    return list(AVAILABLE_MODELS.values())


def get_model_by_id(model_id: str):
    return AVAILABLE_MODELS.get(model_id)


def process_ai_request(request: AIRequest):
    model = get_model_by_id(request.model)

    if model is None:
        return None

    request_id = (
        f"req_{uuid.uuid4().hex[:8]}"
    )

    input_tokens = len(
        request.prompt.split()
    )

    output_tokens = min(
        request.max_tokens,
        max(
            1,
            int(input_tokens * 1.5),
        ),
    )

    total_tokens = (
        input_tokens + output_tokens
    )

    response = AIResponse(
        request_id=request_id,
        model=request.model,
        status="success",
        input_tokens=input_tokens,
        output_tokens=output_tokens,
        total_tokens=total_tokens,
        message=(
            "AI request processed successfully "
            "(simulation)"
        ),
    )

    return response
```

The workflow is:

1. receive an `AIRequest`;
2. check whether the model exists;
3. generate a request ID;
4. estimate input and output tokens;
5. return an `AIResponse`.

The token numbers are simulated.

This code does not call OpenAI, Anthropic, or Google.

## 7. API routes

Create `api/endpoints.py`:

```python
from fastapi import APIRouter, HTTPException

from schemas.request_schema import (
    AIRequest,
    AIResponse,
)
from services.model_service import (
    get_all_models,
    get_model_by_id,
    process_ai_request,
)


router = APIRouter()


@router.get("/models")
def list_models():
    models = get_all_models()

    return {
        "count": len(models),
        "models": models,
    }


@router.get("/models/{model_id}")
def retrieve_model(model_id: str):
    model = get_model_by_id(model_id)

    if model is None:
        raise HTTPException(
            status_code=404,
            detail="AI model not found",
        )

    return model


@router.post(
    "/requests",
    response_model=AIResponse,
)
def create_ai_request(request: AIRequest):
    response = process_ai_request(request)

    if response is None:
        raise HTTPException(
            status_code=404,
            detail=(
                "Requested AI model "
                "does not exist"
            ),
        )

    return response
```

## 8. Important route pieces

### APIRouter

`APIRouter` organizes endpoints in separate modules.

The routes are not required to stay inside `main.py`.

### `@router.get`

Defines a GET endpoint.

### `@router.post`

Defines a POST endpoint.

### `HTTPException`

Creates an HTTP error response.

Example:

```python
raise HTTPException(
    status_code=404,
    detail="AI model not found",
)
```

### `response_model`

```python
response_model=AIResponse
```

ensures the response follows the `AIResponse` Pydantic structure.

FastAPI may also filter output fields according to the response model.

## 9. Main application

Create `main.py`:

```python
from fastapi import FastAPI

from api.endpoints import router


app = FastAPI(
    title="AI Platform Gateway",
    description=(
        "API for managing AI models "
        "and processing AI requests"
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


app.include_router(router)
```

`app.include_router(router)` connects the endpoint module to the main application.

## 10. Dependencies

Create `requirements.txt`:

```text
fastapi[standard]
pydantic
```

## 11. Run the application

From the project directory:

```powershell
fastapi dev main.py
```

Open:

```text
http://127.0.0.1:8000/docs
```

## 12. Test GET /models

In Swagger:

1. find `GET /models`;
2. click **Try it out**;
3. click **Execute**.

Expected response:

```json
{
  "count": 3,
  "models": [
    {
      "id": "gpt-4o",
      "name": "GPT-4o",
      "provider": "OpenAI",
      "type": "LLM",
      "status": "active"
    }
  ]
}
```

The other two models should also appear.

## 13. Test GET /models/{model_id}

Enter:

```text
gpt-4o
```

Response:

```json
{
  "id": "gpt-4o",
  "name": "GPT-4o",
  "provider": "OpenAI",
  "type": "LLM",
  "status": "active"
}
```

Try:

```text
unknown-model
```

Expected status:

```text
404 Not Found
```

## 14. Test POST /requests

In Swagger:

1. find `POST /requests`;
2. click **Try it out**;
3. paste a request body.

Example:

```json
{
  "model": "gpt-4o",
  "prompt": "Explain Retrieval Augmented Generation",
  "max_tokens": 500
}
```

Example response:

```json
{
  "request_id": "req_a1b2c3d4",
  "model": "gpt-4o",
  "status": "success",
  "input_tokens": 4,
  "output_tokens": 6,
  "total_tokens": 10,
  "message": "AI request processed successfully (simulation)"
}
```

The request ID is random.

The actual token counts come from real provider usage in a later implementation.

## 15. Test invalid requests

### Invalid model

```json
{
  "model": "invalid-model",
  "prompt": "Explain AI",
  "max_tokens": 100
}
```

Expected:

```text
404 Not Found
```

### Empty prompt

```json
{
  "model": "gpt-4o",
  "prompt": "",
  "max_tokens": 100
}
```

Expected:

```text
422 Unprocessable Content
```

The Pydantic `min_length=1` rule rejects the prompt.

### Invalid token limit

```json
{
  "model": "gpt-4o",
  "prompt": "Explain AI",
  "max_tokens": 5000
}
```

Expected:

```text
422 Unprocessable Content
```

The `le=4000` rule rejects the value.

## 16. Status codes

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | Successful GET or POST |
| 201 | Created | Resource creation |
| 404 | Not Found | Invalid model ID |
| 422 | Validation error | Invalid prompt or token limit |
| 500 | Unexpected server failure | Unhandled backend exception |

This POST currently returns `200`.

If it creates a stored request resource, returning `201` may be more semantically accurate.

## 17. Interview questions

### GET versus POST

GET retrieves information.

POST submits data for processing or resource creation.

### What is a request body?

A request body contains JSON or another structured payload sent by the client.

FastAPI validates it using Pydantic models.

### What is Pydantic?

Pydantic is a Python validation and serialization library.

FastAPI uses it to:

- validate request bodies;
- produce API schemas;
- structure responses.

### What is APIRouter?

`APIRouter` keeps endpoints in organized modules rather than placing every route in `main.py`.

### 404 versus 422

- 404: the requested resource was not found;
- 422: the submitted data failed validation.

### Why separate business logic?

Benefits:

- easier testing;
- reusable services;
- clearer responsibilities;
- smaller HTTP route functions;
- simpler maintenance.

## 18. Coding exercises

### Exercise 1: Model count

Create:

```text
GET /models/count
```

Response:

```json
{
  "total_models": 3
}
```

### Exercise 2: Filter by provider

Create:

```text
GET /models/provider/OpenAI
```

It should return only OpenAI models.

Loop through:

```python
AVAILABLE_MODELS.values()
```

### Exercise 3: Prompt validation

Create:

```text
POST /requests/validate
```

Accept:

```json
{
  "prompt": "Explain AI Platform Engineering"
}
```

Return:

```json
{
  "valid": true,
  "prompt_length": 32
}
```

Create a Pydantic model for this request.

Remember to count characters with `len()` or words with `.split()`, and state which definition you chose.

## 19. Day 10 checklist

- [ ] Create the modular project structure
- [ ] Add model configuration
- [ ] Add Pydantic request and response models
- [ ] Implement `GET /models`
- [ ] Implement `GET /models/{model_id}`
- [ ] Implement `POST /requests`
- [ ] Test successful requests
- [ ] Test invalid model IDs
- [ ] Test empty prompts
- [ ] Test invalid token limits
- [ ] Complete at least one exercise

## Final takeaway

Day 10 introduces a complete request flow:

```text
FastAPI route
  -> Pydantic validation
  -> Service function
  -> Configuration lookup
  -> Structured AIResponse
  -> HTTP JSON response
```
