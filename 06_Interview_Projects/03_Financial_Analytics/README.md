# Mini Project 3: Financial Performance Analytics with Python & Pandas

## Business scenario
You are a Data Analyst supporting a growing services and software business. Finance leadership wants a reliable view of revenue, operating expenses, profitability, cost drivers, and monthly performance.

## Dataset
Use datasets/financial_transactions_sample.csv. It is synthetic practice data. Each row is a financial transaction. Amounts are in fictional currency units; no tax, accrual, or accounting policy assumptions are implied.

Important fields:
- transaction_id: unique transaction identifier
- transaction_date: transaction date
- transaction_type: Revenue or Expense
- category and department: classification dimensions
- amount: positive transaction amount
- payment_status: Completed, Pending, or Cancelled

For the core analysis, include Completed transactions only. Keep Pending and Cancelled records visible in data-quality and reconciliation checks; do not silently discard them.

## Business questions
1. What are completed revenue, expenses, and net operating result?
2. How does revenue and expense change month by month?
3. Which expense categories contribute most to total expenses?
4. Which departments incur the highest expenses?
5. What is the revenue mix between Product Sales and Services?
6. How much value is pending or cancelled?
7. Do monthly totals reconcile to the overall totals?

## Start here
Open notebooks/03_Financial_Analytics_Project.ipynb and run each cell in order.

## Required deliverables
- Reproducible notebook with clearly named calculations.
- Monthly financial summary.
- Expense category and department analysis.
- At least two charts.
- A short management summary with findings, limitations, and recommendations.

## Analytical definitions
- Completed revenue = sum of Amount where transaction type is Revenue and status is Completed.
- Completed expenses = sum of Amount where transaction type is Expense and status is Completed.
- Net operating result = completed revenue minus completed expenses.
- Expense share = category expense divided by total completed expenses.
- Revenue growth = current month revenue divided by previous month revenue, minus one. If the previous month is zero, show missing rather than infinity.

This is a learning exercise, not accounting, audit, tax, or investment advice.
