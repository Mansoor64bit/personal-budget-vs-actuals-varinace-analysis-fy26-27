# Personal Budget vs Actuals — FY 2026-27

A personal finance tracker that plans a full financial year (April 2026 – March 2027) and tracks real transactions against that plan, month by month. Built around a first-year working professional in a metro city (India), but the structure works for anyone.

## 🎯 Core idea

At its heart, this project isn't really about one person's rent and groceries — it's a small, self-contained demonstration of two ideas that show up in every serious financial model, from a household budget to a company's board pack:

1. **Financial modeling** — turning a plan into structured numbers. The **Budget** tab is a forecast: it takes assumptions (a salary step-up in October, a bonus in March, a fixed rent, etc.) and turns them into a 12-month projection, built entirely with formulas so the plan updates itself if an assumption changes.
2. **Variance analysis** — checking the plan against reality, and explaining the gap. The **Actual** tab captures what really happened, and the **Dashboard** tab does the classic Budget vs Actual comparison: absolute variance (₹) and percentage variance (%), the same mechanic used in corporate management accounts to flag whether a line item is on track, ahead, or behind.

Everything else in this repo — the categories, the rupee figures, the specific months — is just a realistic, relatable example to make those two concepts easy to see in action.

> 💰 FY plan: **₹7,00,400 income** · **₹5,66,220 expenses** · **₹1,34,180 planned savings** (≈19% savings rate)
> 📅 3 months of real data logged so far (Apr–Jun 2026) — running about **12% behind** the quarter's savings target.

---

## 📁 What's in this repo

| File | Description |
|---|---|
| `Personal_Budget_vs_Actuals_FY26-27.xlsx` | The full Excel tracker — Dashboard, Budget, and Actual tabs. |
| `report/Personal_Budget_vs_Actuals_Report.docx` | A written summary report walking through the annual plan, the April snapshot, and 3 months of actuals. |
| `screenshots/` | PNG snapshots of the key tabs, for quick viewing without opening Excel. |

---

## 🧮 What's inside the Excel file

The workbook has 3 tabs:

1. **Dashboard Start** – Pick any month from a dropdown and see Budget vs Actual side by side, with ₹ and % variance, plus two charts (Income comparison, Expense breakdown).
2. **Budget** – The full 12-month plan for FY2026-27: 4 income lines, 15 expense categories, monthly and cumulative savings. Includes a salary increment and SIP step-up from October, plus a Diwali bonus and year-end bonus.
3. **Actual** – A running transaction log (Date, Month, Category, Description, Amount) — the place to log every real transaction as the year goes on. April, May, and June 2026 are already filled in as a worked example.

## 📈 Key numbers at a glance

| Metric | Value |
|---|---|
| Full-year budgeted income | ₹7,00,400 |
| Full-year budgeted expenses | ₹5,66,220 |
| Full-year budgeted savings | ₹1,34,180 (~19% savings rate) |
| April actual savings vs budget | ₹5,550 vs ₹5,740 (-3.3%) |
| 3-month actual savings (Apr–Jun) | ₹16,000 vs ₹18,120 budgeted (-12%) |
| Top actual expense category | Rent / PG Accommodation (26% of 3-month spend) |

## 🛠 How to use

1. Download `Personal_Budget_vs_Actuals_FY26-27.xlsx` and open it in Excel (or Google Sheets / LibreOffice).
2. Go to the **Budget** tab first and replace every blue-font cell with your own real numbers — that's your plan for the year.
3. Every time money comes in or goes out, log it as a new row in the **Actual** tab. The Category dropdown must match the list in column H.
4. Go to **Dashboard Start**, pick a month from the yellow cell, and instantly see how you did against plan.
5. Read `report/Personal_Budget_vs_Actuals_Report.docx` for a plain-English walkthrough of the numbers and what they mean.

## 📝 Notes

- All figures currently in the workbook are **illustrative** — a sample first-year professional's budget, not your real numbers. Overwrite the blue cells in the Budget tab before using this for yourself.
- The Actual tab is only populated through June 2026. The Dashboard is only useful for months that have been logged — keep it updated monthly.
- Discretionary categories (dining out, shopping, gym & grooming, festivals/gifts) were the main source of overspend in the first two months — worth watching if you're trying to hit a savings target.

## ⚠️ Disclaimer

This is a personal budgeting template for educational/organisational use, not financial advice. Please adapt the categories and numbers to your own situation.

---
*Built as a simple Budget → Actual → Variance loop: plan the year once, log transactions as they happen, and let the Dashboard do the comparison automatically.*
