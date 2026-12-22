# Python Fundamentals for Data Analysts

This section builds the Python skills used in data analysis, automation, and technical interviews. Run the examples in a Python 3 environment or Jupyter Notebook.

## 1. Variables and basic data types

Python variables refer to objects. Common built-in types include `int`, `float`, `str`, and `bool`.

```python
employee_count = 125
average_salary = 72500.50
department = "Analytics"
is_active = True

print(type(employee_count))
print(type(average_salary))
```

Convert values explicitly when reading external data:

```python
raw_amount = "1250.75"
amount = float(raw_amount)
```

## 2. Strings

Strings are immutable sequences of characters.

```python
name = "  lumindata analytics  "
clean_name = name.strip().title()
print(clean_name)

text = "Data Analyst"
print(text.lower())
print(text.replace("Analyst", "Engineer"))
print(text.split())
```

Useful interview practice:
- Reverse a string.
- Count vowels and consonants.
- Check whether a string is a palindrome.
- Find the first non-repeating character.

## 3. Lists, tuples, sets, and dictionaries

| Collection | Ordered | Mutable | Allows duplicates | Typical use |
|---|---|---|---|---|
| List | Yes | Yes | Yes | Sequence of records |
| Tuple | Yes | No | Yes | Fixed group of values |
| Set | No guaranteed positional order | Yes | No | Unique values |
| Dictionary | Insertion order | Yes | Keys are unique | Key-value lookup |

```python
regions = ["North", "South", "North"]
unique_regions = set(regions)

employee = {"id": 101, "name": "Asha", "team": "BI"}
print(employee["name"])
employee["team"] = "Data"
```

## 4. Conditions and loops

```python
sales = [1200, 800, 2500, 400]

for amount in sales:
    if amount >= 1000:
        print("Target met:", amount)
    else:
        print("Below target:", amount)
```

Use `enumerate()` when you need an index and value together:

```python
for index, amount in enumerate(sales, start=1):
    print(index, amount)
```

## 5. Comprehensions

```python
sales = [1200, 800, 2500, 400]
high_sales = [amount for amount in sales if amount >= 1000]
squared = {number: number ** 2 for number in range(1, 5)}
```

Prefer a normal loop when a comprehension becomes difficult to read.

## 6. Functions

```python
def calculate_revenue(quantity, unit_price):
    """Return revenue for a single order line."""
    return quantity * unit_price

print(calculate_revenue(3, 250))
```

Use default and keyword arguments thoughtfully:

```python
def apply_discount(amount, discount_rate=0.10):
    return amount * (1 - discount_rate)

print(apply_discount(1000, discount_rate=0.15))
```

## 7. Exceptions

```python
def safe_float(value):
    try:
        return float(value)
    except (TypeError, ValueError):
        return None

print(safe_float("120.5"))
print(safe_float("unknown"))
```

Do not use broad exception handling unless you can recover meaningfully from the error.

## 8. Working with files

```python
import csv

with open("datasets/sales_sample.csv", newline="", encoding="utf-8") as file:
    rows = list(csv.DictReader(file))

print(rows[0])
```

The `with` statement ensures that the file is closed after use.

## 9. Useful built-ins

Practise `len()`, `sum()`, `min()`, `max()`, `sorted()`, `zip()`, `enumerate()`, `any()`, and `all()`.

```python
scores = [72, 91, 84, 65]
print(sum(scores) / len(scores))
print(sorted(scores, reverse=True))
print(any(score < 70 for score in scores))
```

## 10. Practice tasks

1. Find the second-largest distinct number in a list.
2. Count word frequency in a sentence.
3. Convert a list of employee dictionaries into a dictionary keyed by employee ID.
4. Find common elements between two lists.
5. Write a function that validates a numeric sales amount.
6. Read the sample sales CSV and calculate total line revenue using the csv module.

**Interview habit:** Explain your assumptions, complexity where relevant, and how your code handles empty or invalid input.
