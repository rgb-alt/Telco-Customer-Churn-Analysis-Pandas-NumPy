# Telco-Customer-Churn-Analysis-Pandas-NumPy

# Telco Customer Churn Analysis

A Pandas and NumPy business analysis of customer churn for a telecommunications company. The notebook walks through the customer base, churned customers, revenue at risk, customer segmentation, and retention recommendations.

## Business Problem

Management wants to understand:

- Who is leaving the company
- Which customer groups are most at risk
- Where the business should focus retention efforts

## Dataset

**File:** `Telco-Customer-Churn.csv`

The dataset contains one row per customer (7,009 customers, 21 columns). Key columns include:

| Column | Description |
|---|---|
| `customerID` | Unique customer identifier |
| `gender`, `SeniorCitizen`, `Partner`, `Dependents` | Demographic information |
| `tenure` | Months the customer has stayed with the company (0 to 72) |
| `PhoneService`, `MultipleLines`, `InternetService` | Phone and internet service details |
| `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` | Add-on services |
| `Contract` | Month-to-month, One year, or Two year |
| `PaperlessBilling`, `PaymentMethod` | Billing details |
| `MonthlyCharges` | Current monthly charge |
| `TotalCharges` | Cumulative charges to date |
| `Churn` | Whether the customer left (Yes or No) |

## Requirements

- Python 3.x
- pandas
- numpy
- Jupyter Notebook or JupyterLab

Install the dependencies with:

```bash
pip install pandas numpy jupyter
```

## How to Run

1. Place `Telco-Customer-Churn.csv` in the same folder as the notebook.
2. Open `Telco Customer Churn Analysis.ipynb` in Jupyter.
3. Run all cells from top to bottom (Kernel → Restart & Run All).

The original `data` DataFrame is not modified. Working copies are made with `.copy()` where needed.

## Notebook Structure

| Part | Topic | Key Techniques |
|---|---|---|
| 0 | Load the data | `read_csv`, `copy` |
| 1 | Get to know the customer base | `head`, `tail`, `shape`, `info`, `describe`, `unique` |
| 2 | Churned customers | Boolean filtering, column selection, multiple conditions |
| 3 | NumPy for customer metrics | `to_numpy`, `mean`, `median`, Boolean arrays, revenue at risk |
| 4 | Customer segmentation | `groupby`, `pivot_table` |
| 5 | Retention strategy | Churn profiling, month-to-month deep dive, recommendation |
| Optional | Tenure groups | NumPy masks for New, Established, and Long-term customers |

## Key Findings

- **Customer base:** 7,009 customers. Monthly charges range from about $18 to $118, with an average of about $65.
- **High-value churn:** 904 churned customers were paying more than $80 per month.
- **Early churn:** 1,030 customers churned within their first 12 months.
- **Revenue at risk:** Churned customers represent about $138,487 in lost monthly recurring revenue, with an average charge of about $74.46.
- **Contract type:** Month-to-month contracts have the highest average monthly charge (about $66.38) but the shortest average tenure (about 18 months). Two-year contracts have the longest average tenure (about 57 months).
- **Churn by contract:** Month-to-month contracts account for the most churned customers (1,647), compared with 165 for one-year and 48 for two-year contracts.
- **Tenure groups:** The established group (13 to 48 months) is the largest with 2,607 customers. The long-term group (over 48 months) has the highest average monthly charge at about $73.93.

## Recommendation

Start the retention campaign with **month-to-month customers in their first year**. They churn fastest and make up a large share of the base. Before launching, analyze churn drivers such as internet service type, payment method, and support history.

## Limitations

- Revenue at risk uses a simplified assumption: losing a customer means losing one month of their current charge.
- The analysis is descriptive. It shows where churn occurs, not why it occurs.
- Averages can hide differences within groups, so further analysis is recommended before acting on these results.
