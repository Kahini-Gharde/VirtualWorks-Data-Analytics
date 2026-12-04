# Task 4: Geospatial Data Analysis

Identifying regions with high customer demand but low seller presence, to find the best areas for business expansion.

- **Notebook:** `Task4_Geospatial_Analysis.ipynb`
- **Dataset:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)
- **Maps:** `map1_demand_heatmap.html`, `map2_seller_presence.html`, `map3_expansion_opportunities.html`
- **Chart:** `top_opportunities.png`

> The interactive maps do not render inside GitHub. Download the HTML files and open them in a browser, or view them in the Colab notebook.

## Method
- Cleaned geolocation data (removed coordinates outside Brazil) and averaged coordinates per zip prefix
- Demand = delivered orders and revenue per customer city
- Presence = number of sellers per city
- Opportunity = cities in the top 10% by orders with 0-2 sellers
- Visualised using Folium (demand heatmap, seller heatmap, opportunity map)

## Key Findings
- Highest demand region: __
- Sellers are concentrated in: __
- Most under-served states (highest orders per seller): __, __, __
- Number of high-demand, low-presence cities: __
- Top opportunity cities: __, __, __

## Expansion Recommendations
1. Onboard sellers in the top opportunity cities first
2. Set up warehouses or fulfilment points near under-served regions
3. Offer seller incentives in states with a high orders-per-seller ratio
4. Reduce delivery times in these regions to boost repeat orders

## Tools
Python, Pandas, Folium, Matplotlib, Seaborn, Google Colab

Maps can be viewed by opening the HTML files after download, or in the Colab notebook

