# Day 2: Python Data Structures and Request Counting

This guide explains Day 2 of the 45-day AI Platform Engineer plan in simple words. It is written for a 15-year-old learner.

## The big idea

An AI platform receives many kinds of data:

- model names;
- user IDs;
- token counts;
- configuration settings;
- request records.

Python gives us four main data structures for organizing this information:

1. list;
2. tuple;
3. set;
4. dictionary.

Today, you will learn when to use each structure and build a model-request counter.

## 1. List

A **list** keeps items in order.

```python
models = ["GPT", "Claude", "GPT"]
```

Lists:

- preserve order;
- allow duplicate values;
- can be changed after creation.

Change a list with methods such as:

```python
models.append("Gemini")
models.remove("Claude")
print(models)
```

Access a list item by position:

```python
first_model = models[0]
```

List positions begin at `0`.

Use a list when you need a sequence of requests or values.

## 2. Tuple

A **tuple** is also ordered, but it cannot normally be changed after creation.

```python
request = ("GPT", 120)
```

This tuple could represent:

- `"GPT"`: the model name;
- `120`: the token count.

```python
model_name = request[0]
token_count = request[1]
```

Tuples are useful for a fixed pair or record.

Because tuples are immutable, Python also uses them when data should remain unchanged.

## 3. Set

A **set** stores unique values.

```python
users = {"u101", "u102", "u101"}

print(users)
```

The duplicate `u101` appears only once:

```text
{"u101", "u102"}
```

Sets are useful for:

- unique users;
- unique model names;
- permission IDs;
- checking whether a value exists.

```python
if "u101" in users:
    print("User u101 is active")
```

Set order is not normally important.

## 4. Dictionary

A **dictionary** stores key-value pairs:

```python
usage = {
    "GPT": 120,
    "Claude": 80,
}

print(usage["GPT"])
```

Output:

```text
120
```

The key is `"GPT"`.

The value is `120`.

Dictionaries are useful for:

- counters;
- configuration;
- structured records;
- fast key lookups.

Example:

```python
request = {
    "model": "GPT",
    "input_tokens": 80,
    "output_tokens": 40,
}
```

## 5. Choose the right structure

| Structure | Best use |
|---|---|
| List | Ordered sequence |
| Tuple | Fixed ordered pair or record |
| Set | Unique values |
| Dictionary | Count or look up information by key |

AI-platform examples:

```text
List       -> requests received in time order
Tuple      -> (model_name, token_count)
Set        -> unique active users
Dictionary -> number of requests per model
```

## 6. Build a model-request counter

Suppose these requests arrive:

```python
requests = [
    "GPT",
    "Claude",
    "GPT",
    "Gemini",
    "GPT",
    "Claude",
]
```

Create an empty dictionary:

```python
model_count = {}
```

Loop through every request:

```python
for model_name in requests:
    existing_count = model_count.get(model_name, 0)
    model_count[model_name] = existing_count + 1
```

Full program:

```python
requests = [
    "GPT",
    "Claude",
    "GPT",
    "Gemini",
    "GPT",
    "Claude",
]

model_count = {}

for model_name in requests:
    model_count[model_name] = (
        model_count.get(model_name, 0) + 1
    )

print(model_count)
```

Expected result:

```python
{
    "GPT": 3,
    "Claude": 2,
    "Gemini": 1,
}
```

## 7. How the counter works

Each time a model appears:

1. `model_count.get(model_name, 0)` reads the old count.
2. If the model has not been seen, the default is `0`.
3. `+ 1` creates the new count.
4. The dictionary stores the new count under the model name.

First GPT request:

```text
missing -> 0 -> add 1 -> GPT: 1
```

Second GPT request:

```text
existing 1 -> add 1 -> GPT: 2
```

Third GPT request:

```text
existing 2 -> add 1 -> GPT: 3
```

## 8. Remove duplicate model names

Create a list:

```python
model_names = [
    "GPT",
    "Claude",
    "GPT",
    "Gemini",
]
```

Convert it to a set:

```python
unique_models = set(model_names)

print(unique_models)
```

The result contains each model only once.

## 9. Count model requests

```python
def count_requests(requests: list[str]) -> dict[str, int]:
    model_count = {}

    for model_name in requests:
        model_count[model_name] = (
            model_count.get(model_name, 0) + 1
        )

    return model_count


print(count_requests(requests))
```

Putting the logic in a function makes it reusable.

## 10. Find the most popular model

`max()` can find the model with the largest value.

```python
most_used_model = max(
    model_count,
    key=model_count.get,
)

print(most_used_model)
print(model_count[most_used_model])
```

For the example, the answer is:

```text
GPT
3
```

`model_count.get` tells `max()` to compare each model by its request count.

## 11. Interview questions

### Difference between a list and a tuple

A list is mutable.

That means it can be changed after creation.

A tuple is immutable.

That means it cannot normally be changed after creation.

Both preserve order and allow duplicate values.

### Why use a set instead of a list?

Use a set when:

- duplicates should be removed;
- you need to track unique values;
- membership checks are important.

### How does a dictionary work?

A dictionary uses key-value pairs:

```text
key -> value
```

For example:

```python
model_count["GPT"]
```

reads the value stored under the `"GPT"` key.

### Dictionary lookup complexity

Average dictionary lookup is **O(1)**.

This means it usually takes nearly constant time.

Worst-case lookup can take longer, but it is uncommon in normal Python dictionary usage.

## 12. Day 2 completion checklist

- [ ] Explain list, tuple, set, and dictionary
- [ ] Write a model-request counter
- [ ] Remove duplicate model names
- [ ] Count GPT, Claude, and Gemini requests
- [ ] Find the most popular model
- [ ] Explain dictionary lookup aloud
- [ ] Save the code in your Day 2 project folder
- [ ] Commit the working code to Git

## Final takeaway

Choose data structures based on the question:

```text
Do I need order?           -> list or tuple
Do I need unique values?   -> set
Do I need lookup by key?   -> dictionary
Do I need a fixed record?  -> tuple
Do I need a changeable sequence? -> list
```

Dictionaries are especially useful for counting AI platform usage and storing configuration values.
