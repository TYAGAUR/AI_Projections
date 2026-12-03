# Day 4: Python Modules, Imports, and Error Handling

This guide explains Day 4 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

As a Python project grows, putting every function in one file becomes difficult.

Modules let you:

- split code into organized files;
- reuse functions;
- test smaller pieces;
- make the project easier to understand.

This lesson also teaches error handling with `try` and `except`.

## 1. What is a module?

A Python module is a `.py` file containing code such as:

- functions;
- variables;
- classes;
- constants.

It can be imported into another Python file.

## 2. Import a built-in module

Python includes many built-in modules.

For example, `random.choice()` selects one item from a list:

```python
import random

models = ["GPT", "Claude", "Gemini"]
selected_model = random.choice(models)

print(selected_model)
```

You can import only one function:

```python
from random import choice

models = ["GPT", "Claude", "Gemini"]

print(choice(models))
```

Both styles work.

Import the module normally when you may need several functions from it.

Import a specific function when the file uses only that function.

## 3. Create your own module

Create this folder:

```text
day3/
|-- model_utils.py
`-- main.py
```

The folder name is a learning example. It could also be named `day4`.

### `model_utils.py`

```python
def count_requests(model_requests):
    counts = {}

    for model in model_requests:
        model = model.lower()

        if model in counts:
            counts[model] += 1
        else:
            counts[model] = 1

    return counts


def most_used_model(counts):
    if not counts:
        return None

    return max(
        counts,
        key=counts.get,
    )


def calculate_total_requests(counts):
    return sum(counts.values())
```

This module contains all the reusable model-counting logic.

### `main.py`

```python
from model_utils import (
    calculate_total_requests,
    count_requests,
    most_used_model,
)

requests = [
    "GPT",
    "Claude",
    "GPT",
    "Gemini",
    "gpt",
]

counts = count_requests(requests)
most_used = most_used_model(counts)
total_requests = calculate_total_requests(counts)

print("Counts:", counts)
print("Most used:", most_used)
print("Total:", total_requests)
```

Run the program from the folder:

```powershell
python main.py
```

Expected output:

```text
Counts: {'gpt': 3, 'claude': 1, 'gemini': 1}
Most used: gpt
Total: 5
```

## 4. How imports work

```python
from model_utils import count_requests
```

means:

- open `model_utils.py`;
- find `count_requests`;
- make it available in `main.py`.

Your directory might look like this:

```text
day3/
|-- model_utils.py
`-- main.py
```

When you run `main.py`, Python finds `model_utils.py` in the same directory.

In larger projects, modules are organized into packages and more advanced import paths.

## 5. Why split code into modules?

Modules help an AI platform:

- separate API code;
- separate provider integrations;
- separate database code;
- reuse validation logic;
- keep configuration in one area;
- test each responsibility independently.

Example structure:

```text
app/
|-- api/
|-- services/
|-- db/
|-- schemas/
`-- core/
```

## 6. Exceptions

An exception is a runtime error.

For example, this may fail:

```python
tokens = int(input("Enter token count: "))
print(tokens)
```

If the user enters `"hello"`, `int()` raises `ValueError`.

Without handling, the program stops and displays an error.

## 7. Handle errors with try and except

```python
try:
    tokens = int(
        input("Enter token count: ")
    )
    print("Token count:", tokens)
except ValueError:
    print("Please enter a whole number.")
```

How it works:

1. `try` begins code that might fail.
2. Python tries to convert the input to an integer.
3. If conversion fails, `except ValueError` handles the error.
4. The program can continue instead of crashing.

### Valid input

If the user enters:

```text
250
```

The output is:

```text
Token count: 250
```

### Invalid input

If the user enters:

```text
hello
```

The output is:

```text
Please enter a whole number.
```

## 8. Total request count

```python
def calculate_total_requests(counts):
    return sum(counts.values())
```

Example:

```python
counts = {
    "gpt": 3,
    "claude": 1,
    "gemini": 1,
}

print(calculate_total_requests(counts))
```

Output:

```text
5
```

`counts.values()` provides:

```text
3, 1, 1
```

`sum()` adds them together.

## 9. Practice task 1

Add this function to `model_utils.py`:

```python
def calculate_total_requests(counts):
    return sum(counts.values())
```

Then import it in `main.py`.

Print the result after the request counts.

## 10. Practice task 2

Ask for token count input repeatedly until the value is valid:

```python
while True:
    try:
        tokens = int(
            input("Enter token count: ")
        )

        if tokens < 0:
            print("Token count cannot be negative.")
            continue

        print("Token count:", tokens)
        break

    except ValueError:
        print("Please enter a whole number.")
```

This example:

- handles text input;
- rejects negative numbers;
- repeats until the input is valid.

## 11. Interview questions

### What is a Python module?

A module is a Python file containing reusable code.

It can contain:

- functions;
- variables;
- classes;
- constants.

### Why split code into modules?

Modules improve:

- organization;
- reuse;
- testing;
- maintenance;
- team ownership.

In an AI platform, provider calls, RAG logic, configuration, authentication, and database code can be maintained separately.

### What is an exception?

An exception is an error that occurs while a program runs.

`try` and `except` let the program respond to expected exceptions instead of stopping suddenly.

Other useful examples include:

- `FileNotFoundError`;
- `ZeroDivisionError`;
- `ValueError`;
- provider timeout exceptions;
- database connection exceptions.

Catch only errors that the code can handle.

Do not catch every exception silently.

## 12. Day 4 checklist

- [ ] Create `model_utils.py`
- [ ] Create `main.py`
- [ ] Import the own-module functions
- [ ] Print request counts
- [ ] Print the most-used model
- [ ] Add `calculate_total_requests()`
- [ ] Print the total request count
- [ ] Test valid token input
- [ ] Test invalid token input
- [ ] Commit the working code

## Final takeaway

Modules and error handling make Python programs easier to organize and maintain.

The important pattern is:

```text
One module provides reusable functions
  -> another module imports those functions
  -> try and except handles expected failures
  -> the application can continue safely
```
