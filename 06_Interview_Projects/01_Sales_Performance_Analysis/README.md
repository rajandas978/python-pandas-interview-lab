# Mini Project 1: Sales Performance Analysis

## Business scenario

A sales manager wants a concise view of sales performance across regions, product categories, customers, and time.

## Dataset

Use `datasets/sales_sample.csv` from the repository root. The dataset is intentionally small for learning. It is not representative of a production sales system.

## Business questions

1. What is total revenue and how many units were sold?
2. Which region and category contribute the most revenue?
3. Who are the highest-value customers?
4. How does revenue change by month?
5. Are there duplicate order IDs or missing values that need investigation?

## Suggested workflow

### 1. Load and inspect

```python
import pandas as pd

df = pd.read_csv("../../../datasets/sales_sample.csv", parse_dates=["order_date"])
print(df.shape)
print(df.info())
print(df.isna().sum())
print(df.duplicated().sum())
```

### 2. Prepare measures

```python
df["revenue"] = df["quantity"] * df["unit_price"]
```

### 3. Build summary tables

```python
regional = df.groupby("region", as_index=False).agg(
    revenue=("revenue", "sum"),
    orders=("order_id", "nunique")
)

category = df.groupby("category", as_index=False).agg(
    revenue=("revenue", "sum"),
    units=("quantity", "sum")
)

customer = df.groupby("customer_id", as_index=False).agg(
    revenue=("revenue", "sum"),
    orders=("order_id", "nunique")
).sort_values("revenue", ascending=False)
```

### 4. Validate

- Confirm the sum of regional revenue equals total revenue.
- Confirm the sum of category revenue equals total revenue.
- Confirm order counts use distinct order IDs.
- Document how missing and duplicate records are treated.

## Deliverables

- A Jupyter Notebook with code and explanations.
- A short executive summary of findings.
- Three summary tables or charts.
- A data-quality and assumptions section.

## Interview discussion

Be prepared to explain dataset grain, revenue calculation, aggregation logic, duplicate handling, and how you would scale this workflow to millions of rows.

## Extension

Add a customer lookup table and enrich the order data using a left merge. Validate the expected relationship between order lines and customers.
