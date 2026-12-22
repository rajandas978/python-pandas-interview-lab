# SQL + Python + Pandas Integrated Practice

## Scenario
An analyst needs revenue and distinct order/customer counts by region.

Assume an orders table with order_id, order_date, customer_id, region, quantity, unit_price, and status.

## Step 1 — Aggregate in SQL
```sql
SELECT region,
       COUNT(DISTINCT order_id) AS order_count,
       COUNT(DISTINCT customer_id) AS customer_count,
       SUM(quantity * unit_price) AS revenue
FROM orders
WHERE status = 'COMPLETED'
GROUP BY region
ORDER BY revenue DESC;
```

## Step 2 — Retrieve detail rows safely
```python
import pandas as pd
from sqlalchemy import create_engine, text

# Configure credentials securely outside source control.
engine = create_engine(DB_CONNECTION_STRING)
query = text("""
    SELECT order_id, order_date, customer_id, region, quantity, unit_price
    FROM orders
    WHERE status = :status
""")
with engine.connect() as connection:
    orders = pd.read_sql(query, connection,
                         params={"status": "COMPLETED"},
                         parse_dates=["order_date"])
orders["revenue"] = orders["quantity"] * orders["unit_price"]
```
Never commit passwords or secrets.

## Step 3 — Analyse in Pandas
```python
regional = orders.groupby("region", as_index=False).agg(
    revenue=("revenue", "sum"),
    orders=("order_id", "nunique"),
    customers=("customer_id", "nunique")
)
customer_rank = orders.groupby("customer_id", as_index=False).agg(
    revenue=("revenue", "sum")
).sort_values("revenue", ascending=False)
```

## Step 4 — Reconcile
Compare SQL and Pandas results using identical filters, date boundaries, currency rules, and grain. Investigate differences rather than forcing totals to match.

## Interview questions
1. What belongs in SQL versus Pandas?
2. Why use parameterized SQL?
3. How can duplicate join keys inflate revenue?
4. How would you handle a result larger than memory?
5. What validation checks make the workflow auditable?

## Stretch task
Add a date range, export the regional summary to CSV, and create a validation report with row counts, null counts, and revenue reconciliation.
