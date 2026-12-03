# VirtualWorks Data Analytics Internship

Data Analytics internship tasks completed at VirtualWorks.
By Kahini Gharde, B.Tech CSE (AI & DS), Ramdeobaba University, Nagpur.

## Tasks

| Task | Topic | Dataset | Status |
|------|-------|---------|--------|
| 1 | Data Cleaning & Structural Validation | Netflix Titles | Done |
| 2 | Customer Churn Analysis | Bank Customer Churn | Pending |
| 3 | Web Traffic Analytics | Clickstream Data | Pending |
| 4 | Geospatial Data Analysis | Olist E-Commerce | Pending |
| 5 | Interactive Dashboard | Olist E-Commerce | Pending |

## Task 1: Data Cleaning

- **Notebook:** `Task1_Data_Cleaning.ipynb`
- **Cleaned data:** `netflix_cleaned.csv`
- **Original data:** 8,807 rows, 12 columns
- **Cleaned data:** 8,807 rows, 17 columns

### What was done
- Checked for duplicate rows (none found)
- Filled missing values in director, cast, country, rating and duration
- Fixed 3 rows where duration was in the rating column
- Converted `date_added` to datetime format
- Added new columns: `year_added`, `month_added`, `duration_value`, `duration_unit`, `primary_country`

## Tools
Python, Pandas, Google Colab
