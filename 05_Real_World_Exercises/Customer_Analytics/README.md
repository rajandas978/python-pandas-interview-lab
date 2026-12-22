# Customer Analytics Exercises

Dataset: datasets/customer_orders_sample.csv. Each row is one order. Revenue = quantity * unit_price.

## Load data
```python
import pandas as pd
df = pd.read_csv("datasets/customer_orders_sample.csv", parse_dates=["order_date"])
df["revenue"] = df["quantity"] * df["unit_price"]
```

## 1. Observed customer revenue
This is revenue during the sample period, not predictive customer lifetime value.
```python
customer = (
    df.groupby("customer_id", as_index=False)
      .agg(observed_revenue=("revenue", "sum"),
           order_count=("order_id", "nunique"),
           first_order=("order_date", "min"),
           last_order=("order_date", "max"))
)
```

## 2. Repeat customers
```python
repeat_customers = customer[customer["order_count"] > 1]
```

## 3. Recency from a fixed analysis date
```python
analysis_date = df["order_date"].max() + pd.Timedelta(days=1)
customer["recency_days"] = (analysis_date - customer["last_order"]).dt.days
```

## 4. Simple value segments
Thresholds are illustrative and should be agreed with business stakeholders.
```python
customer["segment"] = pd.cut(customer["observed_revenue"],
    bins=[-1, 500, 1500, float("inf")],
    labels=["Low", "Medium", "High"])
```

## 5. Monthly active customers
```python
df["month"] = df["order_date"].dt.to_period("M")
monthly = df.groupby("month")["customer_id"].nunique().rename("active_customers").reset_index()
```

## Discussion
- Why is observed revenue not predictive CLV?
- How should refunds and cancellations be handled?
- What business definition determines an active customer?
- What additional data is required for cohort retention?
- Why is a distinct order count different from a row count?

Deliver a notebook, customer summary, segment definitions, quality checks, and a short business interpretation.
