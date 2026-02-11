# CloudKitchens Churn Analysis (Data Analyst Project)

## Overview
This project analyzes customer churn using sample CloudKitchens datasets. The goal is to identify:
- overall churn rate
- top churn reasons
- churn rate by customer segment
- relationship between product usage and churn

## Datasets
The analysis uses 3 CSV files:
- `oa_churn_requests_sample.csv` (churn requests + churn reasons)
- `oa_account_dimensions_sample.csv` (account attributes like segment)
- `oa_product_activity_sample.csv` (daily product feature usage)

> If data is not included in this repo, place the CSV files inside a local `data/` folder.

## Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Project Workflow
1. Load datasets
2. Clean data (missing values, duplicates, date conversion)
3. Create churn flag (`is_churned`)
4. Merge datasets using `account_id`
5. Analyze churn reasons + churn by segment
6. Analyze feature usage vs churn
7. Monthly churn trend analysis

## Key Insights
- Overall churn rate was high (~78% in the churn requests dataset).
- Top churn reasons included Sales, Onboarding, Customer Success, and External factors.
- Retained customers showed consistently higher product feature usage.
- Usage of features like Order Aggregation and Order Management was noticeably higher in non-churned accounts.

## How to Run
### Option A: Jupyter Notebook
1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/cloudkitchens-churn-analysis.git
   cd cloudkitchens-churn-analysis
