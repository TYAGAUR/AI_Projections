# Day 3: Python Functions and Reusable Code

This guide explains Day 3 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

A function is a named block of code that performs a specific job.

Instead of repeating the same code, put it in a function and call the function whenever needed.

```python
def greet(name):
    return f"Hello, {name}!"


message = greet("AI Engineer")
print(message)
```

This program prints:

```text
Hello, AI Engineer!
```

## 1. Function parts

```python
def greet(name):
    return f"Hello, {name}!"
```

| Part | Meaning |
|---|---|
| `def` | Starts a function definition |
| `greet` | Function name |
| `name` | Parameter |
| `"AI Engineer"` | Argument passed to the function |
| `return` | Sends a result back to the caller |

A **parameter** is the variable name in the function definition.

An **argument** is the value passed into it when the function is called.

## 2. Parameters and return values

```python
def add(a, b):
    return a + b


result = add(10, 5)
print(result)
```

Output:

```text
15
```

Use `return` when the caller needs the result.

Use `print()` when you only want to display information.

For example:

```python
def double(number):
    return number * 2


answer = double(4)
print(answer + 1)
```

The returned value can be used in other calculations.

If a function only prints and has no `return`, it returns `None`:

```python
def say_hello():
    print("Hello")


result = say_hello()
print(result)
```

Output:

```text
Hello
None
```

## 3. Default arguments

A default argument is used when the caller does not provide a value.

```python
def estimate_cost(
    tokens,
    price_per_1000=0.002,
):
    return (tokens / 1000) * price_per_1000


print(estimate_cost(2000))
print(estimate_cost(2000, 0.01))
```

The first call uses the default price:

```text
4.0
```

Wait: `(2000 / 1000) * 0.002` equals `0.004`, not `4.0`.

The code above demonstrates the calculation, but 2000 divided by 1000 is `2`, and `2 * 0.002` is `0.004`.

The second call uses `0.01`:

```text
0.02
```

Default arguments are useful for optional configuration values.

## 4. Count AI model requests

Create `model_counter.py`.

```python
def count_requests(model_requests):
    request_counts = {}

    for model in model_requests:
        if model in request_counts:
            request_counts[model] += 1
        else:
            request_counts[model] = 1

    return request_counts


def find_most_used_model(request_counts):
    if not request_counts:
        return None

    return max(
        request_counts,
        key=request_counts.get,
    )


models = [
    "GPT",
    "Claude",
    "GPT",
    "Gemini",
    "GPT",
    "Claude",
]

counts = count_requests(models)
most_used = find_most_used_model(counts)

print("Request counts:", counts)
print("Most-used model:", most_used)
```

Output:

```text
Request counts: {'GPT': 3, 'Claude': 2, 'Gemini': 1}
Most-used model: GPT
```

## 5. Why split the code into two functions?

Each function has one main job:

| Function | Responsibility |
|---|---|
| `count_requests()` | Count requests for each model |
| `find_most_used_model()` | Find the model with the largest count |

Small functions are easier to:

- read;
- test;
- reuse;
- update;
- debug.

## 6. Practice exercise 1: Calculate an average

Write `calculate_average(numbers)`.

It should:

- return `None` for an empty list;
- otherwise return the average.

Example solution:

```python
def calculate_average(numbers):
    if not numbers:
        return None

    return sum(numbers) / len(numbers)


print(calculate_average([10, 20, 30]))
print(calculate_average([]))
```

## 7. Practice exercise 2: Count words

Write `count_tokens(text)`.

This exercise uses `split()`:

```python
def count_tokens(text):
    words = text.split()
    return len(words)


print(count_tokens("AI platforms serve many applications"))
```

The result is `5`.

In real LLM systems, "tokens" may not be exactly the same as words. This exercise counts words, not provider-specific tokens.

## 8. Practice exercise 3: Case-insensitive model counting

Update `count_requests()` so `"GPT"` and `"gpt"` use the same key.

```python
def count_requests(model_requests):
    request_counts = {}

    for model in model_requests:
        normalized_model = model.lower()

        request_counts[normalized_model] = (
            request_counts.get(normalized_model, 0) + 1
        )

    return request_counts


models = ["GPT", "gpt", "Claude", "claude"]

print(count_requests(models))
```

Output:

```python
{
    "gpt": 2,
    "claude": 2,
}
```

## 9. Interview questions

### Parameter versus argument

**Parameter:** the variable name in a function definition.

**Argument:** the value passed when calling the function.

Example:

```python
def add(a, b):  # a and b are parameters
    return a + b


add(10, 5)     # 10 and 5 are arguments
```

### Why use return instead of print?

`return` makes the result available to other code.

`print()` only displays output.

Example:

```python
def calculate_average(numbers):
    return sum(numbers) / len(numbers)


average = calculate_average([10, 20, 30])
print(average * 2)
```

The returned value can be used again.

### What does a function return without return?

It returns `None`.

```python
def show_message():
    print("Ready")


result = show_message()
print(result)
```

The second `print()` displays `None`.

## 10. Day 3 checklist

- [ ] Explain `def`
- [ ] Explain parameters
- [ ] Explain arguments
- [ ] Explain `return`
- [ ] Explain the difference between `return` and `print`
- [ ] Run `day3_model_counter.py`
- [ ] Complete at least two practice tasks
- [ ] Save the code
- [ ] Commit the code to Git

## Final takeaway

Functions turn repeated code into reusable building blocks.

For the AI platform, functions can represent:

- model request counting;
- token cost estimation;
- provider calls;
- input validation;
- document chunk counting;
- result formatting.
