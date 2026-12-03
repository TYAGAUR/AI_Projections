# Day 7: Python Revision and AI Model Management Platform

This guide explains Week 1 and Day 7 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Day 7 is the first weekly assessment.

It combines the skills learned on Days 1–6:

- Python basics;
- data structures;
- functions;
- modules;
- classes;
- exceptions;
- logging.

You will build a small **AI Model Management Platform** that:

- stores model information;
- lists available models;
- accepts a model selection;
- validates token usage;
- estimates cost;
- records success and failure logs.

This project is a simulator. It does not yet call a real LLM or provide an HTTP API.

## 1. Quick revision

### Data structures

```python
models = [
    "GPT",
    "Claude",
    "Gemini",
]

model_info = {
    "name": "GPT",
    "provider": "OpenAI",
}

unique_models = set(models)
```

- list: ordered sequence;
- dictionary: key-value information;
- set: unique values.

### Functions

```python
def calculate_cost(tokens, price):
    return (tokens / 1000) * price
```

A function receives input and may return a result.

### OOP

```python
class AIModel:
    def __init__(self, name):
        self.name = name

    def display(self):
        return self.name


model = AIModel("GPT")
print(model.display())
```

- class: blueprint;
- object: created instance;
- constructor: initial setup;
- method: action belonging to the class.

### Exceptions

```python
try:
    tokens = int("500")
except ValueError:
    print("Invalid input")
```

`try` contains risky code.

`except` handles an expected error.

## 2. Project structure

Create:

```text
AI_Model_Management/
|-- main.py
|-- models.py
|-- model_manager.py
|-- config.py
|-- logger.py
`-- logs/
    `-- app.log
```

Each file has a clear responsibility.

## 3. Central configuration

Create `config.py`:

```python
APP_NAME = "AI Model Management Platform"

AVAILABLE_MODELS = {
    "gpt": {
        "provider": "OpenAI",
        "price_per_1000_tokens": 0.002,
    },
    "claude": {
        "provider": "Anthropic",
        "price_per_1000_tokens": 0.003,
    },
    "gemini": {
        "provider": "Google",
        "price_per_1000_tokens": 0.001,
    },
}
```

These prices are placeholders. They are not live provider prices.

Central configuration keeps model names and prices outside the core application logic.

## 4. Model class

Create `models.py`:

```python
class AIModel:
    def __init__(
        self,
        name,
        provider,
        price,
    ):
        self.name = name
        self.provider = provider
        self.price = price

    def calculate_cost(self, tokens):
        if (
            not isinstance(tokens, int)
            or isinstance(tokens, bool)
        ):
            raise TypeError(
                "Tokens must be an integer."
            )

        if tokens <= 0:
            raise ValueError(
                "Tokens must be greater than zero."
            )

        return (tokens / 1000) * self.price

    def get_details(self):
        return {
            "name": self.name,
            "provider": self.provider,
            "price": self.price,
        }
```

Why reject booleans?

In Python, `True` behaves like the integer `1`.

A token count is not a Boolean value, so `True` should be rejected.

## 5. Logging configuration

Create `logger.py`:

```python
import logging
import os

os.makedirs("logs", exist_ok=True)

logging.basicConfig(
    filename="logs/app.log",
    level=logging.INFO,
    format=(
        "%(asctime)s - "
        "%(levelname)s - "
        "%(message)s"
    ),
)

logger = logging.getLogger("AIPlatform")
```

The application records activity in `logs/app.log`.

## 6. Model manager

Create `model_manager.py`:

```python
from config import AVAILABLE_MODELS
from logger import logger
from models import AIModel


class ModelManager:
    def __init__(self):
        self.models = {}
        self.load_models()

    def load_models(self):
        for name, details in AVAILABLE_MODELS.items():
            model = AIModel(
                name=name,
                provider=details["provider"],
                price=(
                    details[
                        "price_per_1000_tokens"
                    ]
                ),
            )
            self.models[name] = model

        logger.info(
            "AI models loaded successfully"
        )

    def list_models(self):
        return list(self.models.keys())

    def get_model(self, model_name):
        model_name = model_name.lower()

        if model_name not in self.models:
            raise ValueError(
                f"Model {model_name} is unavailable"
            )

        return self.models[model_name]

    def process_request(
        self,
        model_name,
        tokens,
    ):
        model = self.get_model(model_name)
        cost = model.calculate_cost(tokens)

        logger.info(
            "Request processed: "
            "model=%s tokens=%s cost=%s",
            model_name,
            tokens,
            cost,
        )

        return {
            "model": model.name,
            "provider": model.provider,
            "tokens": tokens,
            "estimated_cost": round(cost, 6),
            "status": "success",
        }
```

The manager is responsible for:

- loading models;
- listing models;
- selecting a model;
- processing a request.

## 7. Application entry point

Create `main.py`:

```python
from config import APP_NAME
from logger import logger
from model_manager import ModelManager


def main():
    print("=" * 45)
    print(APP_NAME)
    print("=" * 45)

    manager = ModelManager()

    print("\nAvailable Models:")
    for model in manager.list_models():
        print("-", model)

    model_name = input("\nSelect model: ")

    try:
        tokens = int(
            input("Enter token count: ")
        )

        response = manager.process_request(
            model_name,
            tokens,
        )

        print("\nRequest Result")
        print("-" * 30)

        for key, value in response.items():
            print(f"{key}: {value}")

    except (ValueError, TypeError) as error:
        logger.exception("Request failed")
        print("Error:", error)

    except Exception:
        logger.exception(
            "Unexpected application failure"
        )
        print("Something went wrong.")


if __name__ == "__main__":
    main()
```

## 8. Test the application

### Successful request

Input:

```text
Select model: gpt
Enter token count: 5000
```

Expected:

```text
model: gpt
provider: OpenAI
tokens: 5000
estimated_cost: 0.01
status: success
```

Calculation:

```text
5000 / 1000 = 5
5 * 0.002 = 0.01
```

### Invalid model

Input:

```text
Select model: unknown
Enter token count: 500
```

Expected:

```text
Model unknown is unavailable
```

### Invalid tokens

Input:

```text
Select model: claude
Enter token count: -100
```

Expected:

```text
Tokens must be greater than zero.
```

## 9. Platform building blocks

| Component | Platform concept |
|---|---|
| `AIModel` | Model abstraction |
| `ModelManager` | Model registry and selection |
| `config.py` | Central configuration |
| `logger.py` | Observability |
| Validation | Input protection |
| `main.py` | Application entry point |

This application has no real LLM API call yet.

It is a foundation for later FastAPI, authentication, provider integration, databases, and RAG features.

## 10. Interview questions

### List, tuple, set, dictionary

| Structure | Feature |
|---|---|
| List | Ordered and changeable |
| Tuple | Ordered and immutable |
| Set | Unique values |
| Dictionary | Key-value lookup |

### Function versus method

A function stands independently.

A method belongs to a class and is normally called through an object.

### Class, object, constructor, inheritance

- class: blueprint;
- object: instance;
- constructor: initialization;
- inheritance: child reuse of parent behavior.

### Return versus print

`return` gives a value to the caller.

`print()` displays a value to the terminal.

Returned values can be used by other code.

### How exception handling works

`try` contains risky code.

`except` handles expected error types.

`raise` generates an application error.

`finally` performs cleanup when needed.

### Why logging matters

Logging records:

- timestamps;
- event severity;
- request outcomes;
- error details;
- operational activity.

Production services need persistent, searchable records instead of only terminal messages.

### Why separate configuration?

Configuration can be changed without rewriting business logic.

This makes model prices, provider settings, and application names easier to manage.

### Why use a model manager?

A model manager centralizes:

- model registration;
- model lookup;
- provider metadata;
- request validation;
- usage processing;
- failure logging.

## 11. Important design scenario

Your platform has three AI models.

The user should:

1. select a model;
2. submit token usage;
3. estimate cost;
4. receive success or failure.

A strong answer mentions:

- a model registry;
- model abstraction;
- input validation;
- a selection function;
- exception handling;
- logging;
- separation of responsibilities.

## 12. Week 1 assessment

- [ ] Build the project structure
- [ ] Create the model class
- [ ] Create the model manager
- [ ] Add central configuration
- [ ] Add logging
- [ ] Test a successful request
- [ ] Test an unknown model
- [ ] Test negative token count
- [ ] Explain all interview questions
- [ ] Commit the project

## What comes next

Week 2 starts FastAPI backend engineering:

| Day | Topic |
|---|---|
| 8 | HTTP, REST, and JSON |
| 9 | FastAPI installation and structure |
| 10 | GET and POST endpoints |
| 11 | Pydantic validation |
| 12 | Async provider calls |
| 13 | SQL and database integration |
| 14 | Complete backend API |

## Final takeaway

Week 1 builds the Python foundation:

```text
Variables
  -> Data structures
  -> Functions
  -> Modules
  -> Classes
  -> Exceptions
  -> Logging
  -> Organized project
```
