# Task 3: Web Traffic Analytics

Analysis of website clickstream data to understand user behavior, engagement and drop-off points.

- **Notebook:** `Task3_Web_Traffic_Analytics.ipynb`
- **Dataset:** Clickstream data for online shopping (UCI / Kaggle), an online clothing store

## What was done
- Cleaned column names and built a date column from year, month and day
- Calculated page views, sessions, clicks per session and bounce rate
- Analysed traffic trends by month and weekday
- Found the most viewed categories, products and countries
- Built a drop-off funnel showing how many users reach the Nth click
- Identified exit categories and exit pages
- Mapped user journeys from entry category to exit category (heatmap and Sankey diagram)

## Note on session duration
The dataset has no timestamps, so session duration is not available. Clicks per session is used as the engagement measure instead.

## Key Findings
- Total page views: __, sessions: __
- Average clicks per session: __, bounce rate: __%
- Most viewed category: __
- Biggest drop-off happens at click number __
- Most users exit from category: __

## Suggestions
1. Improve the landing page to reduce bounce rate
2. Add "similar items" recommendations before the drop-off point
3. Promote best-selling products on the entry pages
4. Improve pages with the highest exit rate
5. Run campaigns during peak traffic months

## Tools
Python, Pandas, Matplotlib, Seaborn, Plotly, Google Colab
