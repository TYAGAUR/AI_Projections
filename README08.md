# Day 8: HTTP, REST APIs, JSON, and Backend Fundamentals

This guide explains Day 8 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Until now, Python programs ran mostly on one computer.

Backend engineering teaches applications to communicate over a network.

An AI Platform Engineer builds services that frontend applications, backend services, and model providers can use together.

Today, you will learn:

- client-server architecture;
- HTTP and HTTPS;
- REST APIs;
- HTTP methods;
- status codes;
- JSON;
- API testing.

## 1. Client-server architecture

Imagine a user enters:

> "What is Generative AI?"

The flow can look like this:

```text
User
  |
  v
React Frontend
  |
  | HTTP request
  v
FastAPI Backend
  |
  v
AI Model Service
  |
  v
LLM Provider
  |
  v
FastAPI Backend
  |
  | HTTP response
  v
React Frontend
  |
  v
User sees the answer
```

| Component | Responsibility |
|---|---|
| Client | Sends requests |
| Server | Processes requests |
| Database | Stores and retrieves data |
| AI provider | Generates model output |

Examples:

- frontend: React;
- backend: Python and FastAPI;
- database: PostgreSQL;
- AI provider: an OpenAI-compatible API.

## 2. What is HTTP?

HTTP means **Hypertext Transfer Protocol**.

It is a protocol that clients and servers use to communicate.

Example URL:

```text
https://api.example.com/models
```

| Part | Meaning |
|---|---|
| `https` | Protocol |
| `api.example.com` | Server or domain |
| `/models` | API endpoint |

### HTTP request

```text
GET /models HTTP/1.1
Host: api.example.com
Accept: application/json
```

### HTTP response

```text
HTTP/1.1 200 OK
Content-Type: application/json

{
  "models": ["GPT", "Claude", "Gemini"]
}
```

## 3. HTTP versus HTTPS

| Protocol | Meaning |
|---|---|
| HTTP | Sends information without transport encryption |
| HTTPS | Uses TLS to encrypt communication |

HTTPS protects data during transfer.

Production APIs should use HTTPS.

HTTPS does not automatically make every API secure.

The server still needs:

- authentication;
- authorization;
- input validation;
- secure configuration;
- logging controls.

## 4. REST APIs

REST means **Representational State Transfer**.

REST is an architectural style for designing APIs around:

- resources;
- HTTP methods;
- URLs;
- standard communication formats.

Example AI platform endpoints:

| Endpoint | Purpose |
|---|---|
| `/models` | Get all models |
| `/models/gpt` | Get GPT details |
| `/requests` | Submit an AI request |
| `/usage` | Get token usage |
| `/health` | Check application health |

## 5. HTTP methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve information | Get models |
| POST | Submit or create data | Submit an AI request |
| PUT | Replace a resource | Replace model configuration |
| PATCH | Update selected fields | Change model price |
| DELETE | Remove a resource | Delete a model |

Example:

```text
GET /models
```

returns model information.

```text
POST /requests
```

submits work for processing.

## 6. GET versus POST

### GET

```text
GET /models/gpt
```

normally retrieves information.

GET requests should not normally change server data.

### POST

```text
POST /requests
```

may create a record or start an operation.

Example JSON body:

```json
{
  "model": "gpt",
  "prompt": "Explain AI Platform Engineering"
}
```

## 7. HTTP status codes

Status codes tell the client what happened.

| Code | Meaning | Example |
|---|---|---|
| 200 | OK | Successful GET |
| 201 | Created | Resource created |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Valid identity but insufficient permissions |
| 404 | Not Found | Resource does not exist |
| 422 | Unprocessable Content | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server failure |
| 503 | Service Unavailable | Service temporarily unavailable |

Remember the categories:

```text
2xx -> success
3xx -> redirection
4xx -> client request problem
5xx -> server problem
```

### 401 versus 403

**401 Unauthorized**

The server cannot verify or accept the identity.

**403 Forbidden**

The identity is known or valid, but the requested action is not allowed.

## 8. JSON

JSON means **JavaScript Object Notation**.

It is a text format for sending structured data.

Example:

```json
{
  "model": "gpt",
  "provider": "OpenAI",
  "tokens": 1500,
  "estimated_cost": 0.003,
  "status": "success"
}
```

## 9. Python dictionary to JSON

Create `day8_json.py`:

```python
import json

ai_response = {
    "model": "GPT",
    "provider": "OpenAI",
    "tokens": 1500,
    "status": "success",
}

json_data = json.dumps(
    ai_response,
    indent=4,
)

print(json_data)
```

`json.dumps()` converts a Python object into a JSON text string.

## 10. JSON to Python dictionary

Create `day8b_json.py`:

```python
import json

json_data = """
{
    "model": "GPT",
    "tokens": 1500,
    "status": "success"
}
"""

python_data = json.loads(json_data)

print(python_data["model"])
print(python_data["tokens"])
```

Output:

```text
GPT
1500
```

| Function | Purpose |
|---|---|
| `json.dumps()` | Convert Python object to JSON string |
| `json.loads()` | Convert JSON string to Python object |
| `json.dump()` | Write JSON to a file |
| `json.load()` | Read JSON from a file |

## 11. Call a public API with Python

Install the `requests` package:

```powershell
pip install requests
```

Create `day8_api_client.py`:

```python
import requests

url = (
    "https://jsonplaceholder.typicode.com/posts/1"
)

try:
    response = requests.get(
        url,
        timeout=10,
    )

    print(
        "Status Code:",
        response.status_code,
    )

    response.raise_for_status()

    data = response.json()

    print("Post Title:", data["title"])
    print("Post Body:", data["body"])

except requests.exceptions.Timeout:
    print("Request timed out.")

except requests.exceptions.HTTPError as error:
    print("HTTP Error:", error)

except requests.exceptions.RequestException as error:
    print("API connection failed:", error)
```

This public API is only for practice.

It is not an AI provider.

### What it teaches

- `requests.get()` sends an HTTP GET request;
- `status_code` reports the HTTP status;
- `raise_for_status()` raises an error for unsuccessful responses;
- `response.json()` converts JSON into a Python object;
- `timeout=10` limits how long the request waits.

## 12. AI Platform API design

Suggested endpoints:

| Method | Endpoint | Function |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/models` | List models |
| GET | `/models/{model_id}` | Get model details |
| POST | `/requests` | Submit AI request |
| GET | `/usage` | View token usage |

## 13. Design a POST request

Endpoint:

```text
POST /requests
```

Request body:

```json
{
  "model": "gpt",
  "prompt": "Explain Retrieval Augmented Generation",
  "max_tokens": 500
}
```

Expected response:

```json
{
  "request_id": "req_001",
  "model": "gpt",
  "status": "success",
  "input_tokens": 120,
  "output_tokens": 350,
  "total_tokens": 470
}
```

The token values in this response are illustrative.

A model service would calculate or return real usage values.

Before contacting the provider, the backend should validate:

- model name exists;
- `max_tokens` is positive;
- prompt is not empty;
- the user has permission;
- the request stays within quota;
- input size is allowed.

## 14. Interview questions

### What is an API?

An API is an interface that allows applications to communicate and exchange data.

### What is REST?

REST is an architectural style based on:

- resources;
- standard HTTP methods;
- URLs;
- conventional status codes;
- interchangeable data formats.

### PUT versus PATCH

PUT usually replaces a resource.

PATCH updates selected fields.

### What is JSON?

JSON is a text-based format used for API requests and responses.

### HTTP versus HTTPS

HTTPS uses TLS encryption.

HTTP alone does not provide transport encryption.

### What is HTTP 429?

HTTP 429 means too many requests were sent in a given period.

The backend or provider applied rate limiting.

### What should happen after HTTP 429?

A client or backend should:

- read the retry instruction if provided;
- use a bounded wait;
- use exponential backoff;
- not retry endlessly;
- return or expose a clear rate-limit error;
- adjust model routing or capacity if appropriate.

### 401 versus 403

- 401: missing or invalid authentication;
- 403: authentication succeeded but permission is denied.

### What is a REST endpoint?

A URL through which a client accesses one API resource or operation.

## 15. Day 8 challenge

Answer these aloud:

1. A frontend sends `POST /requests`.
   Explain the request flow until a response arrives.
2. An AI provider returns HTTP 429.
   How should the backend handle it?
3. Why use JSON instead of sending Python dictionaries directly?

## 16. Day 8 checklist

- [ ] Explain client-server architecture
- [ ] Explain HTTP and HTTPS
- [ ] Explain GET, POST, PUT, PATCH, and DELETE
- [ ] Memorize 2xx, 4xx, and 5xx categories
- [ ] Convert Python dictionaries to JSON
- [ ] Convert JSON to Python dictionaries
- [ ] Call a public API
- [ ] Handle timeout and HTTP errors
- [ ] Design the five AI platform endpoints

## Final takeaway

Backend APIs allow separate applications to communicate.

The key path is:

```text
Client
  -> HTTP request
  -> backend validation
  -> database or AI provider
  -> backend response
  -> JSON
  -> client
```
