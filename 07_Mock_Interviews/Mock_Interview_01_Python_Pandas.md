# Mock Interview 01 — Python & Pandas

**Suggested time:** 45 minutes  
**Level:** Beginner to intermediate  
**Instructions:** Answer verbally first, then write code. Do not look up solutions during the timed attempt.

## Section A — Python concepts (10 minutes)

1. Explain the difference between a list, tuple, set, and dictionary.
2. What is the difference between `==` and `is`?
3. Explain `*args` and `**kwargs`.
4. What is a list comprehension? When would you avoid one?
5. How would you count the frequency of values in a list?

## Section B — Python coding (10 minutes)

1. Write a function that returns the second-largest distinct number in a list.
2. Given a sentence, return the frequency of each word without considering case.
3. Remove duplicates from a list while preserving the original order.

## Section C — Pandas concepts (10 minutes)

1. What is the difference between a Series and a DataFrame?
2. Explain `loc` versus `iloc`.
3. How do you identify and handle missing values?
4. Explain `groupby()` with an example.
5. Explain the difference between `merge()` and `concat()`.

## Section D — Practical case (15 minutes)

You receive a sales DataFrame with columns `order_id`, `order_date`, `customer_id`, `region`, `quantity`, and `unit_price`.

Tasks:
1. Create a revenue column.
2. Calculate revenue by region.
3. Count distinct orders by region.
4. Find the top five customers by revenue.
5. Explain how you would check for duplicate records and missing values.

## Evaluation rubric

| Area | Points |
|---|---:|
| Python concepts | 20 |
| Python coding correctness | 25 |
| Pandas concepts | 20 |
| Practical case and validation | 25 |
| Communication and explanation | 10 |
| **Total** | **100** |

## Interviewer review

- Did the candidate clarify assumptions?
- Is the code readable and appropriately structured?
- Were edge cases considered?
- Were distinct counts used where required?
- Were totals and join results validated?
- Could the candidate explain the business meaning of the output?

**Suggested interpretation:** 85–100 strong; 70–84 good foundation; 50–69 needs targeted practice; below 50 revisit fundamentals. This is a practice rubric, not an industry-standard benchmark.
