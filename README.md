# Global Sales Analysis & ABC Segmentation (Google Sheets)

Sales analysis of a global company operating across online and offline channels during 2010–2017, from raw transaction logs to an interactive dashboard and multi-criteria ABC assortment segmentation.

- **Author:** Bohdan Baran
- **Data Period:** 2010–2017
- **Workbook:** [View in Google Sheets](https://docs.google.com/spreadsheets/d/19L3tCHhgE1BjrALgkAoqtXdneZZC7YaKetHwlBsQWiQ/edit?usp=sharing)

---

## Business Problem & Objective

The company sells products across 12 categories in dozens of countries through two channels (`online` and `offline`), but raw transaction logs did not answer basic management questions: which categories and markets are actually profitable, whether shipping speed impacts profit, and which products should be prioritized in procurement.

**Objective:** Build a complete analytical model in Google Sheets and perform a Pareto-based ABC assortment analysis to identify priority product groups.

---

## Tech Stack & Methods

- **Data Processing & Transformation:** Google Sheets (formulas, lookup tables)
- **Analytical Calculations:** `QUERY()`, Pivot Tables
- **Visualization:** Built-in Google Sheets charts, geographic choropleth map

### Key Formulas & Techniques
- `INDEX/MATCH` combined with `IFERROR` to pull attributes from lookup tables (country, region, sub-region, category) by code, flagging missing matches as `"Unknown"`.
- `QUERY()` for grouping, filtering, and sorting aggregated datasets.
- `WEEKDAY()` and `CHOOSE()` to classify order days of the week.
- Multi-dimensional Pivot Tables: `Category × Year`, `Category × Month`, `Country × Time`, and `Region × Metrics`.
- **3-Axis ABC Analysis:** Ranking products by cumulative percentage across three separate metrics (Profit, Revenue, Units Sold), assigning `A/B/C` tiers and a composite segment code.
- Geographic choropleth map to visualize regional sales distribution.

---

## Key Findings

- **Core Metrics:** Total net profit reached **$501.8M** on **$1,704.6M** in revenue across **46 countries**, **1,330 orders**, and **6.58M units sold**. The split between Online and Offline channels is nearly even (**49.4% / 50.6%**).
- **Data Quality Anomaly:** The `"Unknown"` country category ranks in the **top 3 by profit**. This is a systemic data-logging issue that distorts true geographic performance and requires a source-system audit.
- **ABC Assortment Segmentation:** Financial performance relies on four `AAA`-class categories: **Cosmetics**, **Office Supplies**, **Household**, and **Baby Food**. Meanwhile, **Fruits** and **Beverages** (`CCA` class) generate operational load with minimal profit contribution, making them primary candidates for assortment review.
- **Logistics Does Not Drive Profitability:** Correlation analysis of `Total Profit` vs. `Days to Ship` showed that delivery speed is not a primary profit driver. Even shipping delays of up to 250 days did not significantly reduce margins, and Asia consistently records the longest shipping lead times while maintaining stable profitability.
- **Stockout Detection:** Zero profit for **Office Supplies** in 2011 and 2016 correlates with critical shipping delays (over 40 days), pointing to inventory stockouts rather than a drop in demand.
- **Seasonality & Trends:** **Cosmetics** experienced a sharp decline starting in February 2016, driven by a gradual loss of market share in Ukraine (since 2014) and a sudden halt in sales in Andorra. Overall annual sales show a gradual downward trend. By day of the week, Saturday and Monday are the least productive, while order activity peaks on Friday.

---

## Business Recommendations

1. **Investigate Market Anomalies:** Identify the root causes behind the halt in Andorra sales and the declining share of Ukraine in the Cosmetics segment.
2. **Optimize Inventory Management:** Review supply chains for Office Supplies to prevent zero-stock periods.
3. **Conduct a Data Quality Audit:** Trace the source of `"Unknown"` country records and fix country capture logic at the data collection stage.
4. **Set a Logistics Threshold:** Cap shipping lead times at 30 days for priority `AAA`-class categories.
5. **Stimulate Low-Activity Days:** Introduce promotional incentives to lift order volume on Mondays.

---

## Workbook Structure

- `Countries` - Lookup table of countries, regions, and sub-regions
- `events` - Raw transaction logs with calculated columns (`Total Revenue`, `Total Cost`, `Total Profit`, `Days to Ship`, `Weekday`)
- `products` - Lookup table of product categories
- `Основні метрики` - Core company KPIs and category breakdown
- `dynamics` - Sales trends by year, month, weekday, and country
- `Shipment Analysis` - Shipping lead-time analysis by region and category
- `Sales Channel` - Online vs. Offline sales channel comparison
- `ABC_Analysis` - Three-metric ABC assortment segmentation
- `dashboard` - Executive interactive dashboard with category and country filters
- `geography` - Geographic sales distribution with a choropleth map

---

## Dashboard Overview

The interactive dashboard (with Category and Country filters) includes:
- KPI cards (`Number of Sales`, `Profit`, `Total Revenue`, `Total Cost`, `Units Sold`, `Number of Countries`)
- Profit breakdown by product category and sales channel
- Shipping lead-time analysis across categories and regions
- Sales dynamics by year, month, and day of the week
- Pareto ABC curves for Profit and Revenue
- Geographic choropleth map of sales distribution
