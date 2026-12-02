# Personal Budget

An Excel-based personal budget planner and tracker for organizing monthly income, expenses and savings, recording transactions and reviewing budget performance through an interactive dashboard.

## File

| File | Purpose |
| --- | --- |
| `Personal_Budget.xlsx` | Complete budget workbook with planning, tracking, dashboard, settings and calculation sections. |

## Workbook Contents

### Settings

Configure the starting year, late-income shift rule and dashboard savings-rate calculation.

- Set the budget starting year once in the general settings.
- Optionally shift income received on or after a selected day of the month to the following month.
- Choose whether the dashboard savings rate uses savings divided by income or the income remaining after expenses.

![Personal Budget](screenshots/1.png)

### Budget Planning

Plan income, expenses and savings for the configured year and the following year.

The workbook includes sample categories for:

- **Income:** Employment (Net), Side Hustle (Net), Dividends
- **Expenses:** Housing, Utilities, Groceries, Transportation, Insurances, Clothing, Body Care & Medicine, Media, Fun & Vacation
- **Savings:** Emergency Fund, Retirement Account, Stock Portfolio, Sinking Fund Down Payment, Sinking Fund Rest

Each category has monthly values and annual totals. The workbook also calculates an amount available for allocation after planned expenses and savings are deducted from income.

![Personal Budget](screenshots/2.png)

### Budget Tracking

Use the `Tracking` table to record actual transactions. Each record includes:

- Date
- Transaction type
- Category
- Amount
- Optional details
- Running balance
- Effective date

Tracked transactions can be used for income, expenses and savings. Late-income settings may affect the effective date used for monthly reporting.

![Personal Budget](screenshots/3.png)

### Budget Dashboard

The dashboard provides year and period filters plus summary views of the budget and actual transactions.

It contains:

- Interactive year and period selections
- Tracked-income, expense, savings and balance summaries
- Doughnut charts for income, expense and savings distribution
- A monthly or annual budget-versus-tracking comparison chart

The supporting `Calculations` sheet performs dashboard calculations and supplies chart data. `Dropdown Data` contains lookup values used by the workbook controls.

![Personal Budget](screenshots/4.png)

## How to Use

1. Open `Personal_Budget.xlsx` in Microsoft Excel.
2. On `Settings`, set the starting year and confirm the late-income and savings-rate options.
3. On `Budget Planning`, replace the sample values and category names with the categories and amounts that fit your budget.
4. On `Budget Tracking`, enter actual income, expense and savings transactions in the `Tracking` table.
5. Open `Budget Dashboard`, select the required year and period, and review the summaries and charts.

## Excel Features

- Excel tables and structured references
- Monthly and annual formulas
- Named ranges and dropdown selections
- Conditional formatting
- Dashboard charts
- Late-income effective-date logic
- Dynamic dashboard calculations

Microsoft Excel is recommended; some formulas, structured references and data-validation features may not display or calculate correctly in spreadsheet applications with limited Excel compatibility.

## Notes

- The workbook contains sample planning values and sample tracking records. Review and replace them before relying on the dashboard for personal financial decisions.
- Keep category names consistent between the planning and tracking sheets so that dashboard summaries can match records correctly.
- Enter transactions as positive amounts; the workbook uses the selected transaction type to classify each amount.
