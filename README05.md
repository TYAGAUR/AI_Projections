# Day 5: Python Classes and Object-Oriented Programming

This guide explains Day 5 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

Object-Oriented Programming, or **OOP**, organizes code around:

- **classes**, which are blueprints;
- **objects**, which are instances made from those blueprints;
- **attributes**, which store information;
- **methods**, which perform actions.

OOP is useful for organizing model clients, API services, database operations, configuration, and reusable platform logic.

## 1. Class and object

Think of a class as an architectural blueprint.

The blueprint defines:

- what information an object has;
- what actions it can perform.

An object is one actual item built from that blueprint.

```text
AIModel class
  |
  +-- GPT object
  +-- Claude object
  `-- Gemini object
```

## 2. Create a basic class

Create `day45_oop.py`:

```python
class AIModel:
    def __init__(
        self,
        name,
        provider,
        version,
    ):
        self.name = name
        self.provider = provider
        self.version = version

    def display_info(self):
        print("Model Name:", self.name)
        print("Provider:", self.provider)
        print("Version:", self.version)


model1 = AIModel("GPT", "OpenAI", "Latest")
model2 = AIModel("Claude", "Anthropic", "Latest")

model1.display_info()
print("----------------")
model2.display_info()
```

Expected output:

```text
Model Name: GPT
Provider: OpenAI
Version: Latest
----------------
Model Name: Claude
Provider: Anthropic
Version: Latest
```

## 3. Understand each OOP word

| Term | Meaning |
|---|---|
| Class | A blueprint for creating objects |
| Object | One instance created from a class |
| `AIModel` | The class name |
| `__init__()` | Constructor that initializes an object |
| `self` | Refers to the current object |
| Attribute | Information stored on an object |
| Method | A function defined inside a class |
| `model1` | One AIModel object |
| `model2` | Another AIModel object |

### `__init__`

Python calls `__init__()` automatically when an object is created.

```python
model1 = AIModel(
    "GPT",
    "OpenAI",
    "Latest",
)
```

This passes values into the constructor.

### `self`

`self` means "this object".

Inside the class:

```python
self.name
```

refers to the `name` belonging to the object being used.

For `model1`, `self.name` is `"GPT"`.

For `model2`, `self.name` is `"Claude"`.

## 4. Attributes and methods

Attributes store information:

```python
self.name
self.provider
self.version
```

Methods perform actions:

```python
def display_info(self):
    print("Model Name:", self.name)
```

A method is similar to a regular function, but it belongs to a class and usually works with `self`.

## 5. Token-cost calculator

Classes can also perform calculations.

```python
class AIModel:
    def __init__(
        self,
        name,
        cost_per_1000_tokens,
    ):
        self.name = name
        self.cost_per_1000_tokens = (
            cost_per_1000_tokens
        )

    def calculate_cost(self, tokens):
        return (
            tokens / 1000
        ) * self.cost_per_1000_tokens


gpt = AIModel("GPT", 0.002)

tokens = 3000
cost = gpt.calculate_cost(tokens)

print("Total Tokens:", tokens)
print("Total Cost: $", round(cost, 4))
```

If `cost_per_1000_tokens` is `0.002`, the calculation is:

```text
3000 / 1000 = 3
3 * 0.002 = 0.006
```

The displayed cost could be approximately:

```text
0.006
```

The prices in these lessons are illustrative. They are not actual provider prices.

## 6. Inheritance

Inheritance lets a child class reuse and extend functionality from a parent class.

```python
class AIModel:
    def __init__(self, name):
        self.name = name

    def run(self):
        print(self.name, "is running")


class OpenAIModel(AIModel):
    def generate_response(self):
        print("Generating response using OpenAI")


class ClaudeModel(AIModel):
    def generate_response(self):
        print("Generating response using Claude")
```

Create objects:

```python
gpt = OpenAIModel("GPT")
claude = ClaudeModel("Claude")

gpt.run()
gpt.generate_response()

claude.run()
claude.generate_response()
```

Output:

```text
GPT is running
Generating response using OpenAI
Claude is running
Generating response using Claude
```

The parent `AIModel` defines `run()`.

Both child classes inherit it.

### Benefits of inheritance

Inheritance reduces duplication when child classes share behavior.

However, do not create deep inheritance chains unnecessarily.

Composition, where one object contains another object, is often more flexible.

## 7. Mini-project: AI Model Manager

Create this folder:

```text
Day5_AI_Model_Manager/
|-- main.py
`-- ai_model.py
```

### `ai_model.py`

```python
class AIModel:
    def __init__(
        self,
        name,
        provider,
        cost_per_1000_tokens,
    ):
        self.name = name
        self.provider = provider
        self.cost_per_1000_tokens = (
            cost_per_1000_tokens
        )

    def calculate_cost(self, tokens):
        return (
            tokens / 1000
        ) * self.cost_per_1000_tokens

    def display_info(self):
        print("Model:", self.name)
        print("Provider:", self.provider)
        print(
            "Cost per 1000 tokens:",
            self.cost_per_1000_tokens,
        )
```

### `main.py`

```python
from ai_model import AIModel


gpt = AIModel(
    "GPT",
    "OpenAI",
    0.002,
)

claude = AIModel(
    "Claude",
    "Anthropic",
    0.003,
)

gpt.display_info()
tokens = 5000
cost = gpt.calculate_cost(tokens)
print("Tokens:", tokens)
print("Estimated Cost: $", round(cost, 4))

print("-------------------")

claude.display_info()
cost = claude.calculate_cost(tokens)
print("Tokens:", tokens)
print("Estimated Cost: $", round(cost, 4))
```

Expected output:

```text
Model: GPT
Provider: OpenAI
Cost per 1000 tokens: 0.002
Tokens: 5000
Estimated Cost: $ 0.01
-------------------
Model: Claude
Provider: Anthropic
Cost per 1000 tokens: 0.003
Tokens: 5000
Estimated Cost: $ 0.015
```

## 8. OOP in AI applications

OOP can organize:

- model clients;
- provider adapters;
- request schemas;
- configuration objects;
- API services;
- database models;
- usage calculators;
- document-processing workers.

Example classes:

```text
LLMProvider
  |
  +-- OpenAIProvider
  `-- LocalProvider

DocumentProcessor
VectorStore
UsageCalculator
TenantContext
```

Good class design keeps each class responsible for one clear idea.

## 9. Interview questions

### What is a class?

A class is a blueprint used to create objects.

### What is an object?

An object is one instance of a class.

### What is `self`?

`self` refers to the current object.

It allows methods to access that object's attributes.

### What is a constructor?

`__init__()` is the constructor.

It initializes an object's attributes when it is created.

### What is inheritance?

Inheritance allows a child class to reuse and extend functionality from a parent class.

### Why use OOP in AI applications?

OOP helps organize:

- model clients;
- API services;
- database operations;
- configuration;
- provider differences;
- reusable business logic.

OOP is not always the best answer. Simple functions may be better for simple tasks.

## 10. Day 5 checklist

- [ ] Create `day45_oop.py`
- [ ] Create an AIModel object
- [ ] Explain `class`
- [ ] Explain `object`
- [ ] Explain `__init__`
- [ ] Explain `self`
- [ ] Add a cost calculation method
- [ ] Create an inheritance example
- [ ] Complete the AI Model Manager project
- [ ] Run and explain the output

## Final takeaway

OOP organizes information and actions around objects.

The main relationship is:

```text
Class -> blueprint
Object -> actual instance
Attributes -> stored information
Methods -> actions
Constructor -> initial setup
Inheritance -> shared parent behavior
```
