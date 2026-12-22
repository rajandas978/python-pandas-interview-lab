# Python Coding Challenge Set 01

Attempt each challenge before checking the solution. Try to state time and space complexity for the larger problems.

## 1. Second-largest distinct number
**Task:** Return the second-largest distinct value. Return `None` if fewer than two distinct values exist.

```python
def second_largest(values):
    unique_values = sorted(set(values), reverse=True)
    return unique_values[1] if len(unique_values) > 1 else None
```

## 2. First non-repeating character
**Task:** Return the first character that appears exactly once, or `None`.

```python
from collections import Counter

def first_unique_char(text):
    counts = Counter(text)
    for char in text:
        if counts[char] == 1:
            return char
    return None
```

## 3. Anagram check
**Task:** Check whether two strings contain the same characters with the same frequencies. This version ignores case and spaces.

```python
from collections import Counter

def are_anagrams(first, second):
    normalize = lambda value: value.replace(" ", "").lower()
    return Counter(normalize(first)) == Counter(normalize(second))
```

## 4. Flatten a one-level nested list
**Task:** Convert a list of lists into one list.

```python
def flatten_once(nested):
    return [item for group in nested for item in group]
```

## 5. Find common elements
**Task:** Return unique common values, preserving the order from the first list.

```python
def common_values(first, second):
    second_set = set(second)
    return list(dict.fromkeys(value for value in first if value in second_set))
```

## 6. Group words by first letter
**Task:** Return a dictionary where each key is the first character and each value is the words beginning with it.

```python
from collections import defaultdict

def group_by_first_letter(words):
    result = defaultdict(list)
    for word in words:
        if word:
            result[word[0].lower()].append(word)
    return dict(result)
```

## 7. Validate numeric values
**Task:** Convert a value to float, returning `None` when conversion fails.

```python
def to_number(value):
    try:
        return float(value)
    except (TypeError, ValueError):
        return None
```

## 8. Count words
**Task:** Count words case-insensitively.

```python
from collections import Counter

def count_words(sentence):
    return Counter(sentence.lower().split())
```

## 9. Merge two dictionaries and sum common numeric keys
**Task:** Keys found in both dictionaries should have their values added.

```python
def sum_dictionary_values(first, second):
    result = first.copy()
    for key, value in second.items():
        result[key] = result.get(key, 0) + value
    return result
```

## 10. Split values into even and odd
**Task:** Return two lists: even numbers and odd numbers.

```python
def split_even_odd(values):
    even = [value for value in values if value % 2 == 0]
    odd = [value for value in values if value % 2 != 0]
    return even, odd
```

## Self-review checklist
- [ ] Tested empty input.
- [ ] Tested duplicate values.
- [ ] Tested negative numbers where relevant.
- [ ] Tested invalid or unexpected input where relevant.
- [ ] Can explain the approach without reading the code.
