# Mini Project 2: Customer Analytics

## Business scenario
A retail business wants to understand customer value, repeat purchasing, and engagement.

## Dataset
Use datasets/customer_orders_sample.csv. It is synthetic and intended for learning.

## Objectives
1. Profile customers and orders.
2. Calculate observed-period revenue per customer.
3. Identify repeat customers.
4. Calculate recency and order frequency.
5. Create transparent value segments.
6. Recommend additional data needed for retention analysis.

## Starter code
```python
import pandas as pd

orders = pd.read_csv("datasets/customer_orders_sample.csv", parse_dates=["order_date"])
orders["revenue"] = orders["quantity"] * orders["unit_price"]

summary = orders.groupby("customer_id", as_index=False).agg(
    revenue=("revenue", "sum"),
    orders=("order_id", "nunique"),
    first_order=("order_date", "min"),
    last_order=("order_date", "max")
)
analysis_date = orders["order_date"].max() + pd.Timedelta(days=1)
summary["recency_days"] = (analysis_date - summary["last_order"]).dt.days
```

## Analysis tasks
- Rank customers by observed revenue.
- Compare order frequency by region.
- Calculate monthly active customers.
- Create segments with documented thresholds.
- Check duplicate order IDs, missing customer IDs, and invalid quantities.
- Explain why churn cannot be reliably measured without a defined activity rule and observation window.

## Deliverables
A reproducible notebook, customer-level summary CSV, two or three charts, and a one-page management summary.

## Interview discussion
Explain observed value versus predictive lifetime value, cohort analysis, retention definitions, data leakage, and customer key quality.
