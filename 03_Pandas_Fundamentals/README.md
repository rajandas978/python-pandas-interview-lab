# Pandas Fundamentals for Data Analysts

Pandas is a Python library for working with labeled tabular data. Install it with:

```bash
python -m pip install pandas
```

## 1. Load a dataset

```python
import pandas as pd

df = pd.read_csv("datasets/sales_sample.csv")
df["order_date"] = pd.to_datetime(df["order_date"])
df["revenue"] = df["quantity"] * df["unit_price"]
```

## 2. Inspect the data

```python
df.head()
df.tail()
df.shape
df.columns
df.dtypes
df.info()
df.describe(include="all")
```

Questions to ask:
- How many rows and columns are present?
- Which columns contain missing values?
- Are dates and numeric values stored with appropriate data types?
- Does each row represent the expected business grain?

## 3. Select columns and rows

```python
# One column returns a Series
regions = df["region"]

# Multiple columns return a DataFrame
subset = df[["order_id", "region", "quantity", "unit_price"]]

# Label-based filtering
north_orders = df.loc[df["region"] == "North"]

# Position-based selection
first_three_rows = df.iloc[:3]
```

## 4. Filter with multiple conditions

```python
filtered = df.loc[
    (df["region"].isin(["North", "West"])) &
    (df["revenue"] >= 100)
]
```

Use parentheses around each condition when combining Pandas boolean expressions with `&` or `|`.

## 5. Create and transform columns

```python
df["revenue"] = df["quantity"] * df["unit_price"]
df["large_order"] = df["revenue"] >= 500
```

For conditional labels:

```python
import numpy as np

df["order_band"] = np.where(df["revenue"] >= 500, "High", "Standard")
```

## 6. Missing values and duplicates

```python
df.isna().sum()
df.duplicated().sum()

# Remove exact duplicate rows
df = df.drop_duplicates()

# Fill only when the business meaning supports it
df["quantity"] = df["quantity"].fillna(0)
```

Do not automatically replace missing values with zero. A missing value may mean unknown, not applicable, or not yet recorded.

## 7. Sort data

```python
df.sort_values(["region", "revenue"], ascending=[True, False])
```

## 8. Group and aggregate

```python
regional_summary = (
    df.groupby("region", as_index=False)
      .agg(
          total_revenue=("revenue", "sum"),
          average_order_revenue=("revenue", "mean"),
          order_count=("order_id", "nunique")
      )
)
```

Always confirm whether the requested count is a row count or a distinct business-entity count.

## 9. Merge DataFrames

```python
customers = pd.DataFrame({
    "customer_id": ["C001", "C002"],
    "customer_segment": ["Retail", "Business"]
})

enriched = df.merge(customers, on="customer_id", how="left", validate="many_to_one")
```

The `validate` argument can help detect unexpected key relationships. Check unmatched rows after a merge:

```python
enriched = df.merge(customers, on="customer_id", how="left", indicator=True)
print(enriched["_merge"].value_counts())
```

## 10. Reshape and pivot

```python
pivot = pd.pivot_table(
    df,
    index="region",
    columns="category",
    values="revenue",
    aggfunc="sum",
    fill_value=0
)
```

## 11. Dates

```python
df["order_month"] = df["order_date"].dt.to_period("M")
df["order_weekday"] = df["order_date"].dt.day_name()
```

## 12. Performance and good practice

- Prefer vectorized operations over row-by-row Python loops.
- Select only the columns needed for a task.
- Use appropriate data types for large datasets.
- Avoid chained assignment; use `.loc` for explicit updates.
- Validate row counts, keys, nulls, and totals after transformations.

## Practice tasks

1. Calculate revenue for every order line.
2. Find total revenue by region and category.
3. Identify the highest-revenue order.
4. Count unique customers by region.
5. Merge a customer lookup and identify unmatched customers.
6. Create a monthly revenue summary.
