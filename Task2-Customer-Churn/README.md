# Task 2: Customer Churn Analysis

Analysis of bank customer data to find why customers leave (churn) and how to improve retention.

- **Notebook:** `Task2_Customer_Churn_Analysis.ipynb`
- **Dataset:** Bank Customer Churn Modelling (Kaggle), 10,000 customers
- **Target column:** `Exited` (1 = churned, 0 = stayed)

## What was done
- Checked data quality (missing values, duplicates) and removed unused ID columns
- Calculated the overall churn rate
- Compared churn by geography, gender, age group, number of products, activity status, balance and credit score
- Built a Random Forest model to find the most important churn factors

## Key Findings
- Overall churn rate: __%
- Highest churn region: __
- Age group with highest churn: __
- Inactive members churn __ times more than active members
- Top factors behind churn: __, __, __

## Retention Suggestions
1. Target inactive customers with offers and reminders
2. Create loyalty plans for the high-churn age group
3. Improve service in regions with high churn
4. Investigate why customers with 3+ products leave
5. Assign relationship managers to high-balance customers

## Tools
Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Google Colab
