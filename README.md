# Workora Python Development - Task 6

## Spending Analysis with Pandas

This project was completed as part of the Workora Python Development Internship.

## Objective

Clean and analyze student expense data from August to November 2026 using Python, Pandas and Matplotlib.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code

## Data Cleaning

- Removed unnecessary spaces from 2 rows.
- Standardized 67 dates.
- Cleaned currency symbols and commas in 19 rows.
- Corrected category names in 41 rows.
- Removed 16 rows with missing amounts.
- Removed 4 duplicate records.

## Results

- Original records: 237
- Clean records: 217
- Total spending: Rs 236,905
- Average monthly spending: Rs 59,226.25
- Total categories: 8
- Cleaning fixes logged: 6

## Monthly Spending

| Month | Amount (Rs) |
|---|---:|
| August 2026 | 61,250 |
| September 2026 | 54,635 |
| October 2026 | 59,320 |
| November 2026 | 61,700 |
| Total | 236,905 |

## Key Findings

1. November recorded the highest spending at Rs 61,700.
2. September recorded the lowest spending at Rs 54,635.
3. Shopping was the largest category, accounting for 23% of spending.
4. Shopping and groceries together accounted for approximately 42% of total spending.
5. Health was the smallest expense category at Rs 6,105.

## Visualizations

### Monthly Spending

![Monthly Spending](chart-monthly-total.png)

### Category Spending Share

![Category Spending](chart-category-share.png)

## Project Files

- 2-spending-analysis.ipynb - Analysis notebook
- python_expenses_messy_v1.csv - Original dataset
- python_expenses_clean.csv - Cleaned dataset
- fix-log.csv - Data cleaning log
- chart-monthly-total.png - Monthly spending chart
- chart-category-share.png - Category spending chart

## How to Run

Install the required libraries:

    pip install pandas matplotlib notebook

Open the notebook and run all cells.

## Validation

All 10 final validation checks passed successfully.

## Author

Saurabh Sawant

Workora Python Development Internship

