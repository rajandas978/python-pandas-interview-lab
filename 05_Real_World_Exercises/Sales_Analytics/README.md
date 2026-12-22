# Sales Analytics Exercises

Use the sample file at `datasets/sales_sample.csv`. Each row represents an order line. Revenue is defined for these exercises as:

`revenue = quantity * unit_price`

## Load and prepare

```python
import pandas as pd

df = pd.read_csv("../../datasets/sales_sample.csv", parse_dates=["order_date"])
df["revenue"] = df["quantity"] * df["unit_price"]
```

## Exercise 1: Overall performance

**Question:** What are total revenue, total units sold, number of order IDs, and number of unique customers?

**Expected approach:**

```python
metrics = {
    "total_revenue": df["revenue"].sum(),
    "units_sold": df["quantity"].sum(),
    "orders": df["order_id"].nunique(),
    "customers": df["customer_id"].nunique()
}
print(metrics)
```

**Check your result:** Revenue should be calculated at the order-line grain before aggregation.

## Exercise 2: Revenue by region

**Question:** Which region generated the highest revenue?

```python
by_region = (
    df.groupby("region", as_index=False)
      .agg(total_revenue=("revenue", "sum"))
      .sort_values("total_revenue", ascending=False)
)
print(by_region)
```

**Follow-up:** How would you calculate each region's percentage contribution to total revenue?

## Exercise 3: Category performance

**Question:** Compare revenue and units sold by product category.

```python
by_category = (
    df.groupby("category", as_index=False)
      .agg(
          revenue=("revenue", "sum"),
          units=("quantity", "sum")
      )
      .sort_values("revenue", ascending=False)
)
```

## Exercise 4: Customer value

**Question:** Rank customers by total revenue.

```python
customer_value = (
    df.groupby("customer_id", as_index=False)
      .agg(total_revenue=("revenue", "sum"),
           order_count=("order_id", "nunique"))
      .sort_values("total_revenue", ascending=False)
)
```

**Follow-up:** What changes if an order can contain multiple line items? Why should order count use `nunique()`?

## Exercise 5: Monthly trend

**Question:** Calculate revenue by month.

```python
monthly = (
    df.assign(month=df["order_date"].dt.to_period("M").astype(str))
      .groupby("month", as_index=False)
      .agg(revenue=("revenue", "sum"))
      .sort_values("month")
)
```

## Validation checklist

- [ ] Revenue is quantity multiplied by unit price.
- [ ] Order counts use distinct order IDs.
- [ ] Customer counts use distinct customer IDs.
- [ ] Grouped totals reconcile to the overall total.
- [ ] Date columns are parsed as dates, not plain strings.

## Stretch challenge

Create a single summary table with region, category, revenue, units, distinct orders, and revenue share. Explain the grain of the resulting table.
