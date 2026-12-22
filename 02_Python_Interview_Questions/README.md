# Python Interview Questions

Try each question before checking the answer. Difficulty is indicative and varies by role.

## 1. List vs tuple
A list is mutable; a tuple is immutable. Use a list for a collection that changes and a tuple for a fixed collection.

```python
items = [10, 20, 30]
items.append(40)
coordinates = (12.9, 77.6)
```

## 2. == vs is
`==` checks value equality; `is` checks object identity.

```python
a = [1, 2]
b = [1, 2]
print(a == b)  # True
print(a is b)  # False
```

## 3. Remove duplicates while preserving order
```python
values = [3, 1, 3, 2, 1, 4]
unique_values = list(dict.fromkeys(values))
print(unique_values)  # [3, 1, 2, 4]
```
Dictionaries preserve insertion order in modern Python.

## 4. Count item frequency
```python
from collections import Counter
values = ["A", "B", "A", "C", "B", "A"]
print(Counter(values))
```

## 5. What is a list comprehension?
A concise way to create a list from an iterable, optionally applying a condition.
```python
squares = [n ** 2 for n in range(1, 6)]
even_squares = [n ** 2 for n in range(1, 6) if n % 2 == 0]
```

## 6. append() vs extend()
`append()` adds its argument as one item; `extend()` adds each element from an iterable.
```python
a = [1, 2]
a.append([3, 4])  # [1, 2, [3, 4]]
b = [1, 2]
b.extend([3, 4])  # [1, 2, 3, 4]
```

## 7. *args vs **kwargs
`*args` collects extra positional arguments into a tuple; `**kwargs` collects keyword arguments into a dictionary.
```python
def describe(*args, **kwargs):
    print(args)
    print(kwargs)
describe("sales", "finance", region="APAC")
```

## 8. What is a lambda?
A small anonymous function containing one expression.
```python
records = [{"name": "A", "score": 80}, {"name": "B", "score": 95}]
sorted_records = sorted(records, key=lambda row: row["score"], reverse=True)
```

## 9. How do you handle exceptions?
```python
try:
    amount = float("not-a-number")
except ValueError:
    amount = 0.0
```
Catch specific exceptions; do not silently hide unexpected errors.

## 10. Shallow copy vs deep copy
A shallow copy creates a new outer object but shares nested objects. A deep copy recursively copies nested objects.
```python
import copy
original = [[1, 2], [3, 4]]
shallow = copy.copy(original)
deep = copy.deepcopy(original)
```

**Practice tip:** Test empty inputs, duplicates, unexpected types, and boundary cases.
