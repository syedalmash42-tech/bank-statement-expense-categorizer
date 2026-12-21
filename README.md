# Bank Statement Expense Categorizer

Excel dashboard that reads bank-statement narrations and automatically sorts
every transaction into a category — Food, Groceries, Shopping, Bills, Travel,
Rent, Health, Entertainment, Education and more.

![Preview](bank-statement-preview.png)

## Features
1. **This Month vs Last Month compare** — every category's change in ₹ and %
2. **Budget limits with red warnings** — cross a limit and the category shows
   a red ⚠ OVER BUDGET alert (limits are editable yellow cells)
3. **UPI recognition** — PhonePe / GPay / Paytm narrations are categorised by
   merchant keyword, with a separate **Paid Via** column naming the app
4. **Top 5 expenses** — the current month's five biggest spends, automatically
5. **12-month trend chart** — income vs expenses bars with a savings line

## How to use
1. Open `Bank-Statement-Expense-Categorizer.xlsx`
2. Paste your statement's Date, Description, Debit and Credit into the yellow
   cells on the **Statement & Categories** sheet (two months of data gives the
   month-vs-month compare automatically)
3. Category, Paid Via, dashboard, budget alerts, Top 5 and charts update on
   their own

## Excel skills shown
- Nested `IF` + `SEARCH`/`ISNUMBER` keyword-matching formulas
- `SUMIFS` / `COUNTIFS` month-wise summary with `EDATE` + `TEXT` month keys
- `LARGE` + `INDEX`/`MATCH` Top 5, conditional-formatting budget alerts
- KPI dashboard, clustered bar + pie + combo trend charts, filters,
  frozen panes, print setup

> All figures are **SAMPLE DATA** for demonstration, not a real bank statement.

---
**Sasuke** — final-year B.Com (Accounting & Finance), Dhanbad.
GitHub: https://github.com/syedalmash42-tech
