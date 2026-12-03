# Day 1: Start the AI Platform Gateway

This guide explains Day 1 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Day 1 is not about watching many AI videos. It is about opening VS Code and writing Python.

You will begin building **AIPlatformGateway**, a project that will grow over 45 days.

The platform will eventually:

- receive API requests;
- authenticate users;
- call AI model providers;
- process documents;
- search with embeddings;
- use PostgreSQL and Redis;
- run background work;
- use Docker and CI/CD;
- record logs and performance metrics.

Today, you will create the project and write three basic Python programs.

## 1. Create the project

In VS Code, create a folder:

```text
ai-platform-gateway/
```

Open a terminal inside the folder.

On Windows, create a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

A virtual environment keeps this project's Python packages separate from Python packages used by other projects.

It is a useful habit to activate it before installing packages.

## 2. What is a virtual environment?

Imagine a shelf of tools.

Each project can have its own shelf:

```text
Project A shelf: FastAPI 0.110
Project B shelf: FastAPI 0.115
```

This prevents one project from breaking because another project installed a different package version.

Never confuse the virtual environment folder with source code that should be committed.

Add `.venv/` to `.gitignore`.

## 3. Suggested project structure

Start small. Do not create every folder immediately.

```text
ai-platform-gateway/
|-- app/
|   |-- main.py
|   |-- api/
|   |   `-- routes/
|   |-- core/
|   |   |-- config.py
|   |   |-- security.py
|   |   `-- logging.py
|   |-- services/
|   |   |-- llm_service.py
|   |   |-- provider_router.py
|   |   `-- rag_service.py
|   |-- db/
|   |   |-- models.py
|   |   `-- session.py
|   `-- schemas/
|       `-- requests.py
|-- tests/
|-- .github/
|   `-- workflows/
|-- .env.example
|-- .gitignore
|-- Dockerfile
|-- requirements.txt
`-- README.md
```

Create folders only when you need them.

For Day 1, the useful minimum is:

```text
ai-platform-gateway/
|-- main.py
|-- .gitignore
`-- README.md
```

You will expand the structure in later days.

## 4. Calculator

A calculator is a good first Python exercise because it uses:

- functions;
- parameters;
- `if` statements;
- an invalid-operation check;
- return values.

Create `calculator.py`:

```python
def calculate(
    left: float,
    operator: str,
    right: float,
) -> float:
    if operator == "+":
        return left + right

    if operator == "-":
        return left - right

    if operator == "*":
        return left * right

    if operator == "/":
        if right == 0:
            raise ValueError("Cannot divide by zero.")
        return left / right

    raise ValueError("Unsupported operator.")


print(calculate(10, "+", 5))
print(calculate(10, "/", 2))
```

Run it:

```powershell
python calculator.py
```

## 5. Word-frequency counter

A dictionary stores key-value pairs.

Example:

```text
"gpt-4": 3
"claude": 1
"local-model": 2
```

Create `model_usage.py`:

```python
def count_models(model_names: list[str]) -> dict[str, int]:
    counts: dict[str, int] = {}

    for model_name in model_names:
        counts[model_name] = counts.get(model_name, 0) + 1

    return counts


model_requests = [
    "fast-model",
    "quality-model",
    "fast-model",
    "fast-model",
]

print(count_models(model_requests))
```

Expected result:

```python
{
    "fast-model": 3,
    "quality-model": 1,
}
```

Use `.get()` because the model name may appear for the first time.

## 6. Token usage statistics

An AI request may contain input and output token counts.

Create `token_usage.py`:

```python
def calculate_token_usage(
    token_counts: list[int],
) -> tuple[int, float]:
    if not token_counts:
        return 0, 0.0

    total = sum(token_counts)
    average = total / len(token_counts)

    return total, average


request_tokens = [120, 300, 180, 400]

total, average = calculate_token_usage(request_tokens)

print("Total:", total)
print("Average:", average)
```

The result is:

```text
Total: 1000
Average: 250.0
```

In a real platform, input and output tokens may need separate measurements because they can have different costs.

## 7. Explain Python structures

### List

A list is ordered and changeable:

```python
models = ["fast", "quality"]
models.append("embedding")
```

### Tuple

A tuple is ordered and cannot be changed:

```python
coordinates = (10, 20)
```

### Set

A set contains unique values:

```python
allowed_models = {"fast", "quality"}
```

### Dictionary

A dictionary maps keys to values:

```python
model_cost = {
    "fast": 0.001,
    "quality": 0.02,
}
```

## 8. Initialize Git

Create a `.gitignore`:

```text
.venv/
__pycache__/
.env
*.pyc
```

Then initialize and commit:

```powershell
git init
git add .
git commit -m "Initialize AI Platform Gateway"
```

If Git prompts for identity, configure a name and email. Do not commit API keys or `.env` files.

## 9. Important interview questions

### How would you organize a Python application?

Separate:

- API routes;
- configuration;
- database code;
- schemas;
- services;
- tests.

Do not put every function in one file.

### How does async I/O improve throughput?

Async I/O allows a process to do other work while a network or database operation waits.

It does not make CPU-heavy work faster.

Blocking calls inside async code can cancel the benefit.

### How would you handle database failures?

- use explicit timeouts;
- prevent retry storms;
- return a controlled error;
- log a correlation ID;
- track connection and outage metrics;
- use backup or failover mechanisms when required.

### How would you test a service that uses an external LLM?

- mock the provider in ordinary unit tests;
- test validation;
- test provider timeout;
- test malformed responses;
- test retry behavior;
- add a few controlled integration tests;
- never store a real API key in test code.

## 10. Other interview topics

You should eventually be able to explain:

- what happens between a user prompt and an LLM response;
- quality, latency, and cost trade-offs;
- how to debug incorrect RAG answers;
- retrieval evaluation versus answer evaluation;
- why an AI gateway is useful;
- model routing and quotas;
- tenant isolation;
- provider outages and fallback models;
- Docker and Kubernetes;
- production monitoring.

You do not need complete answers on Day 1. Start by writing code and explaining the basics.

## 11. Useful official resources

Use a small set of official references:

- Python tutorial: syntax, data structures, functions, classes, and exceptions;
- FastAPI tutorial: routes, validation, dependencies, and testing;
- Docker getting started: images, containers, ports, and volumes;
- Kubernetes tutorials: Pods, Services, Deployments, probes, and scaling;
- OpenAI API documentation: model calls, structured output, embeddings, and errors.

Do not switch to a new course whenever the current exercise becomes difficult.

## Day 1 checklist

- [ ] Create the project folder
- [ ] Create and activate a virtual environment
- [ ] Write a calculator using functions and conditions
- [ ] Write a model-name frequency counter
- [ ] Calculate total and average token usage
- [ ] Explain every program aloud
- [ ] Create a Git repository
- [ ] Commit the working code

## Final takeaway

Day 1 prepares you for the rest of the plan by establishing:

- a Python workspace;
- a virtual environment;
- a basic project structure;
- Git usage;
- functions;
- conditions;
- dictionaries;
- lists;
- tuples;
- sets;
- error handling;
- token-usage calculations.

The key is to become someone who can write code, explain architecture, troubleshoot errors, and defend engineering decisions.
