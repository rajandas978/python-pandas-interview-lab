# Advanced Pandas Interview Questions

## 1. agg() vs transform()
agg() reduces each group to summary rows. transform() returns values aligned to original rows.
```python
df["region_total"] = df.groupby("region")["revenue"].transform("sum")
df["region_share"] = df["revenue"] / df["region_total"]
```

## 2. Find duplicate business keys
```python
duplicates = df[df.duplicated(subset=["order_id"], keep=False)]
```
Confirm table grain first: order-line tables may contain multiple rows per order.

## 3. Keep the latest record per customer
```python
latest = df.sort_values("updated_at").drop_duplicates("customer_id", keep="last")
```

## 4. Running total by customer
```python
df = df.sort_values(["customer_id", "order_date"])
df["running_revenue"] = df.groupby("customer_id")["revenue"].cumsum()
```

## 5. Top two products per category
```python
ranked = df.assign(rank=df.groupby("category")["revenue"].rank(method="dense", ascending=False))
top_two = ranked[ranked["rank"] <= 2]
```

## 6. pivot() vs pivot_table()
pivot() requires unique index/column combinations. pivot_table() can aggregate duplicate combinations.

## 7. Validate a merge
```python
result = orders.merge(customers, on="customer_id", how="left",
                      validate="many_to_one", indicator=True)
print(result["_merge"].value_counts())
```

## 8. Reduce memory usage
Read only needed columns, use appropriate numeric/date types, consider category dtype for repeated labels, and process large files in chunks where possible. Measure memory before and after.

## 9. Avoid chained assignment
Use explicit .loc assignment:
```python
df.loc[df["revenue"] < 0, "revenue"] = 0
```

## 10. Calculate a time-based rolling total
```python
daily = df.groupby("order_date")["revenue"].sum().sort_index()
rolling_7d = daily.rolling("7D").sum()
```
The index must be datetime-like.

## 11. apply(), map(), and elementwise operations
Series.map() maps values. DataFrame.apply() applies along an axis. For elementwise DataFrame operations, current Pandas versions provide DataFrame.map(); older versions used applymap().

## 12. When should you avoid Pandas?
For data exceeding available memory or distributed workloads, consider SQL pushdown, Spark, or another engine suited to the scale.

## Practical challenge
Given transactions, filter completed records, handle duplicate transaction IDs using a documented rule, calculate daily revenue, create a rolling 7-day total, rank customers, and reconcile totals.
