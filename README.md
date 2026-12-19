# Retail Sales BI Dashboard (2024)

A Business Intelligence analysis of one year of retail sales data. Raw transactions were cleaned with Python (pandas) and turned into an interactive Power BI dashboard that answers five business questions about regions, product categories, salespeople, and monthly trends.

Course project for Decision Support Systems, University of Khartoum, 2026.

![Dashboard overview: KPI cards, revenue and profit by region, and profit by salesperson](images/dashboard_1.png)

![Dashboard filtered to the East region and the Accessories category: every chart updates to the selection](images/dashboard_2.png)

*Top: the dashboard overview. Bottom: the same dashboard with the region and category filters applied.*

## My role

I contributed to every stage of the project and carried out most of the work: data cleaning in pandas, dashboard design in Power BI, analysis of the results, and the written report.

## Business questions

1. Which regions generate the highest revenue and profit, and which are underperforming?
2. Which products and categories are the most and least profitable?
3. Are there seasonal or monthly patterns in 2024?
4. How does salesperson performance vary?
5. How might profit change if marketing budget were shifted toward the best-performing region or product?

## Data

[Global Superstore Sales Dataset](https://www.kaggle.com/datasets/akelvarghese/global-superstore-sales-dataset) from Kaggle: a simulated dataset made for sales-analysis practice, with 2,000 records and 10 fields (date, region, product, category, salesperson, units sold, unit price, revenue, cost, profit) covering 1 January to 31 December 2024. The data is not included in this repository, so download it from Kaggle.

## Data cleaning (Python, pandas)

- Standardised inconsistent casing and typos in the text fields, leaving four regions and eight products.
- Checked for duplicates and found none.
- Converted 3 negative `Units_Sold` values to absolute values as sign errors, and kept negative profits as genuine losses.
- Filled 79 missing `Cost` and 79 missing `Profit` values with the column median.
- Labelled missing Region, Product, and Salesperson values (39, 40, and 40) as "Unknown" instead of removing them.
- Removed 79 records that were missing `Units_Sold` or `Unit_Price`, because revenue could not be recalculated.
- Result: 1,921 records with no missing values.
- Added a Month field and a Profit Margin % field.

## Dashboard (Power BI)

- Four KPI cards: total revenue (21M), total profit (5.23M), units sold (19K), and average profit margin (25%).
- Revenue and profit by region (bar chart).
- Revenue and profit by month (line chart).
- Profit by salesperson (donut chart).
- Profit by category (bar chart).
- Region and category filters that update every chart.

## Key findings

- **Regions:** West leads (about 5.60M revenue and 1.40M profit), but profit margins are almost identical across the four regions (about 25.0% to 25.6%), so differences come from sales volume, not efficiency.
- **Categories:** Electronics contributes about half of total profit and is roughly 1.9 times Accessories and 2.1 times Office.
- **Months:** revenue peaks in August, but profit peaks in June and varies much less, so high-revenue months are not always the most profitable.
- **Salespeople:** Grace has the highest profit (about 748K) and Alice the lowest among named salespeople (about 513K), a gap of roughly 235K.
- **Budget reallocation:** raising West's margin to the average of the other regions would add less than 1% to West's profit, so shifting budget toward Electronics is the stronger lever.

## Recommendations

1. Prioritise inventory and marketing for Electronics, and review Office pricing and assortment.
2. Grow sales volume in lower-revenue regions instead of chasing margin improvements.
3. Track profit and costs monthly, not only revenue.
4. Recognise top salespeople and give targeted support to lower performers.

## Limitations

- The dataset is simulated, so patterns may not reflect a real retail business.
- Median imputation and the "Unknown" labels are judgement calls that affect the totals slightly.
- The data has no marketing spend, promotions, or competitor information, so it shows what happened, not why.
- It covers a single year, so seasonal patterns cannot be confirmed.
- The what-if estimates are directional, not guaranteed outcomes.

## Tools

Python, pandas, Kaggle Notebooks, Power BI

## Repository contents

- The Kaggle notebook with the data cleaning steps
- images/: dashboard screenshots
