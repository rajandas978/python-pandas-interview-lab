# Financial Analytics — Practical Exercises

Dataset: datasets/financial_transactions_sample.csv. Values are fictional. Use Completed transactions for the headline performance metrics.

## Load and inspect
```python
import pandas as pd

df = pd.read_csv("datasets/financial_transactions_sample.csv",
                 parse_dates=["transaction_date"])
print(df.shape)
print(df.dtypes)
print(df.isna().sum())
print(df["payment_status"].value_counts(dropna=False))
```

## Exercise 1 — Build the completed transaction base
Filter Completed transactions and check for duplicate transaction IDs.
```python
completed = df.loc[df["payment_status"].eq("Completed")].copy()
assert completed["transaction_id"].is_unique
```

## Exercise 2 — Calculate revenue, expenses, and net result
```python
revenue = completed.loc[completed["transaction_type"].eq("Revenue"), "amount"].sum()
expenses = completed.loc[completed["transaction_type"].eq("Expense"), "amount"].sum()
net_result = revenue - expenses
print({"revenue": revenue, "expenses": expenses, "net_result": net_result})
```

## Exercise 3 — Monthly performance
Create monthly revenue, expenses, and net result. Ensure revenue and expenses are separate measures before calculating the net result.
```python
completed["month"] = completed["transaction_date"].dt.to_period("M")
monthly = completed.pivot_table(index="month", columns="transaction_type",
                                 values="amount", aggfunc="sum", fill_value=0)
monthly["Net Result"] = monthly.get("Revenue", 0) - monthly.get("Expense", 0)
```

## Exercise 4 — Expense mix
Calculate expense by category and each category's percentage of total completed expenses.
```python
expense_mix = (completed[completed["transaction_type"].eq("Expense")]
               .groupby("category")["amount"].sum().sort_values(ascending=False))
expense_share = 100 * expense_mix / expense_mix.sum()
```

## Exercise 5 — Revenue mix
Compare Product Sales and Services revenue. Which stream contributes more?

## Exercise 6 — Pending and cancelled exposure
Quantify pending revenue, pending expenses, and cancelled transaction amounts separately. Do not include these in completed financial totals.

## Exercise 7 — Reconciliation
Confirm monthly revenue sums to total completed revenue and monthly expenses sum to total completed expenses. Explain any difference if your own transformations change the grain.

## Interview discussion
- Why should pending transactions not be included in completed revenue?
- Why is net operating result here not necessarily statutory operating profit?
- How could refunds, discounts, taxes, and foreign currencies affect the model?
- What checks would you run before publishing a finance dashboard?
