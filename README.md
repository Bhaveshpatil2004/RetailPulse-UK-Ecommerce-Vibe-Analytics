# Vibe Analysis — Interactive E-Commerce Dashboard

Data Analyst portfolio project: raw business data → cleaned star schema → interactive HTML dashboard.

## Quick Start (Windows + Chrome)

1. Unzip `Interactive_Dashboard_Project.zip` anywhere on your laptop.
2. Open the folder `Interactive_Dashboard_Project/dashboard/`.
3. Double-click `index.html` (or right-click → Open with → Google Chrome).

No install, no server, no internet required after download.  
Chart.js is included locally. All data is embedded in the HTML.

## Project Structure

```
Interactive_Dashboard_Project/
├── README.md
├── dashboard/
│   ├── index.html          ← Open this file in Chrome
│   └── chart.umd.min.js    ← Chart.js v4.4.1 (offline)
├── data/
│   ├── cleaned/            ← Star-schema tables
│   │   ├── fact_orders.csv
│   │   ├── dim_customer.csv
│   │   ├── dim_product.csv
│   │   └── dim_date.csv
│   └── raw/                ← Original source CSVs
│       ├── orders.csv
│       ├── customers.csv
│       ├── products.csv
│       └── data_dictionary.csv
└── docs/
    └── DATA_MODEL.md
```

## Dashboard Features

- **KPI cards:** Revenue, Profit, Orders, Customers + MoM growth %
- **Monthly Revenue & Profit** trend chart
- **Revenue by Category** doughnut chart
- **Profit by Region** bar chart
- **Top 10 Products** table (revenue, profit, margin, units)
- **Filters:** Year, Region, Category (live update)
- **Reset Filters** button
- Fully responsive (desktop / tablet / mobile)
- Cancelled orders excluded from metrics

## Data Model (Star Schema)

| Table | Type | Grain | Rows |
|-------|------|-------|------|
| fact_orders | Fact | Order line item | 4,352 |
| dim_customer | Dimension | Customer | 800 |
| dim_product | Dimension | Product SKU | 20 |
| dim_date | Dimension | Calendar day | 304 |

**Period:** January 2026 – October 2026 (UK e-commerce)

## How Metrics Are Calculated

- **Revenue / Profit:** Sum of `total_revenue_gbp` / `net_profit_gbp` from non-cancelled line items
- **Orders:** Count of distinct `order_id`
- **Customers:** Count of distinct `customer_id`
- **Margin:** Profit ÷ Revenue × 100
- **MoM growth:** Latest month vs previous month within the current filter selection

## Notes

- The dashboard HTML embeds the analytical dataset so it runs offline.
- Cleaned CSVs are provided for further analysis in Excel, Python, or Power BI.
- Original raw files are included for reproducibility.
