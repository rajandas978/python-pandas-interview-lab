# Pandas Interview Questions

Install Pandas with `python -m pip install pandas`.

```python
import pandas as pd
```

## 1. Series vs DataFrame
A Series is a one-dimensional labeled array. A DataFrame is a two-dimensional labeled table.
```python
scores = pd.Series([80, 90, 85], name="score")
students = pd.DataFrame({"name": ["Asha", "Ben"], "score": [80, 90]})
```

## 2. How do you inspect a DataFrame?
```python
df.head()
df.shape
df.info()
df.describe(include="all")
df.dtypes
```

## 3. Filter rows
```python
high_value = df.loc[df["sales"] > 1000]
```
Use `.loc` for label-based selection and `.iloc` for position-based selection.

## 4. Select multiple columns
```python
subset = df[["customer_id", "sales"]]
```

## 5. Identify and handle missing values
```python
df.isna().sum()
df_clean = df.dropna(subset=["customer_id"])
df["sales"] = df["sales"].fillna(0)
```
Filling missing sales with zero is a business assumption, not a universal rule.

## 6. Remove duplicate rows
```python
df = df.drop_duplicates()
df = df.drop_duplicates(subset=["order_id"], keep="last")
```

## 7. Group and aggregate
```python
summary = (
    df.groupby("region", as_index=False)
      .agg(total_sales=("sales", "sum"),
           average_sales=("sales", "mean"),
           order_count=("order_id", "nunique"))
)
```

## 8. merge(), join(), and concat()
- `merge()` combines DataFrames using columns or indexes.
- `join()` is a convenient method that joins primarily on indexes by default.
- `concat()` combines objects along an axis.
```python
orders_customers = orders.merge(customers, on="customer_id", how="left")
combined = pd.concat([jan_sales, feb_sales], ignore_index=True)
```

## 9. Sort a DataFrame
```python
df_sorted = df.sort_values(["region", "sales"], ascending=[True, False])
```

## 10. Create a pivot table
```python
pivot = pd.pivot_table(df, index="region", columns="category",
                       values="sales", aggfunc="sum", fill_value=0)
```

**Interview practice:** Explain join types, duplicate keys, missing-value assumptions, data types, and how you validate row counts after transformations.
