# Personal Expense & Budget Analyzer
### Student Pocket Money & Canteen Tracker

A command-line Python tool that helps students track daily spending, compare it with a monthly budget, and get rule-based alerts before they overspend.

**Course:** Computational Thinking and Programming (2026CSAE100)
**University:** Bennett University, School of Computer Science Engineering and Technology
**Academic Year:** 2026–27

## Team

| Name | Enrollment No. | Contribution |
|------|----------------|--------------|
| Satyam Singh | S26CSEU2136 | Budget alert system and conditional statements |
| Om Singh | S26CSEU1955 | Dictionaries, totals/aggregation, exception handling |
| Adil Saifi | S26CSEU2125 | Main menu loop and user input handling |

## Problem Statement

University students on a fixed monthly allowance often lose track of spending on canteen food, travel and miscellaneous items, and run out of money before the month ends. This tool makes spending visible and warns users early.

## Features

- **Record expenses** with amount, category and optional note (auto-dated)
- **Expense summary** table with total vs. monthly budget
- **Budget alerts** (nested decision logic):
  - `SAFE` – under 80% of budget
  - `ALERT` – 80% to 100% of budget used
  - `WARNING` – budget exceeded (shows the deficit)
- **Data analysis & insights** – category-wise totals, percentage share, ASCII bar chart, highest-spending category, average per entry
- **Persistence** – every expense is appended to `expenses_data.csv`
- **Input validation** with `try/except` (no crashes on bad input)

## Getting Started

**Requirements:** Python 3.8+ (standard library only, no installs needed)

```bash
git clone https://github.com/<your-username>/personal-expense-budget-analyzer.git
cd personal-expense-budget-analyzer
python budget_analyser.py
```

## Usage

```
=== Personal Expense & Budget Analyzer (Milestone 2) ===
Enter your monthly pocket money budget (e.g., 5000): 5000

--- Main Menu ---
1. Add Expense
2. View Expense Summary
3. Check Budget Alert
4. Data Analysis & Insights
5. Exit
```

### Sample output (Budget: Rs. 5000)

```
--- Category-wise Data Analysis & Visual Chart ---
Category     | Total (Rs.) | Share (%) | Visual Bar
------------------------------------------------------------
Canteen      |      800.00 |     19.0% | ###
Travel       |     1200.00 |     28.6% | #####
Shopping     |     2200.00 |     52.4% | ##########

--- Key Insights ---
1. Highest Spending Category : Shopping (Rs. 2200.00)
2. Average Expense per Entry : Rs. 1400.00
3. Total Transactions        : 3
```

After adding a Rs. 1500 "Books" expense:

```
Current Total Expense: Rs. 5700.00 (114.0% of budget)
*** WARNING: Budget Limit Exceeded! ***
You are over budget by Rs. 700.00.
```

## Design

### Object-oriented structure

| Class | Role |
|-------|------|
| `Transaction` | Base class; protected `_amount`, `_category`, `_date` with getters |
| `Expense` | Inherits `Transaction`; adds `note` and `display()` |
| `BudgetAnalyzer` | Manager; private `__monthly_budget`, holds a list of `Expense` objects |

### Why OOP + dictionary aggregation?
Compared with parallel lists, storing `Expense` objects and aggregating by category in a dictionary avoids index-mismatch bugs and gives single-pass O(n) category totals.

### Budget alert decision tree

```
total_expense > 0 ?
├── No  -> "No expenses added yet. Full budget is available!"
└── Yes -> total_expense > monthly_budget ?
           ├── Yes -> WARNING: Budget Limit Exceeded!
           └── No  -> usage_percent >= 80 ?
                      ├── Yes -> ALERT: 80% or more used
                      └── No  -> SAFE
```

## Python Concepts Used

Variables & data types · conditionals · `while`/`for` loops · lists & dictionaries · functions · file handling (CSV) · exception handling · `os`, `csv`, `datetime` libraries · OOP (classes, encapsulation, inheritance)

## Testing

| # | Input | Expected | Result |
|---|-------|----------|--------|
| 1 | Add expense 150, "Canteen" | Expense added | Pass |
| 2 | Option 2 (Summary) | Shows total 150.0 | Pass |
| 3 | Add 6000 "Shopping" (budget 5000), then Option 3 | Budget exceeded warning | Pass |
| 4 | Amount = `ABC` | "Invalid input" message | Pass |
| 5 | Option 4 (Analysis) | Table, bar chart, highest category | Pass |

## Future Improvements

- GUI with Tkinter
- Interactive pie/bar charts with Matplotlib
- Load previous `expenses_data.csv` entries on startup

## Acknowledgements

- Official Python documentation (docs.python.org)
- Bennett University course materials
- Generative AI (Gemini) used for understanding error handling and code structuring, as permitted by faculty

## License

Released under the MIT License (see `LICENSE`).
