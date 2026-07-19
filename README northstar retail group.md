# NorthStar Retail Group — Enterprise BI Dashboard Suite

End-to-end Business Intelligence system for a simulated multinational retailer — from a 13-table MySQL data warehouse through 8 interactive Power BI dashboards covering sales, product, customer, inventory, supplier, logistics, and HR analytics.

## Problem Statement

Retail organizations generate operational data across disconnected functions — sales, inventory, procurement, customer behavior, HR — and rarely have one coherent system tying them together for decision-making. This project simulates being the analytics team for **NorthStar Retail Group**, a multinational retailer (Electronics, Fashion, Home & Living, Grocery; online + physical stores across 4 regions), and answers eight distinct stakeholder questions with one shared, properly modeled data foundation:

| Stakeholder | Question the dashboard answers |
|---|---|
| CEO / Leadership | Are we growing, and is that growth profitable? |
| Sales Directors | Which regions/channels are hitting targets? |
| Category Managers | Which products drive margin, not just volume? |
| Marketing/CRM | Who are the best customers, and who's at risk of leaving? |
| Supply Chain | Do we have enough stock, and where's the risk? |
| Procurement | Which suppliers are reliable vs. risky? |
| Ops/Customer Service | Why are things returned, and is delivery working? |
| HR | Are we retaining good people? |

## Tech Stack

- **Database:** MySQL 8.0 (star schema — 7 dimension tables, 6 fact tables, ~233K rows)
- **BI Tool:** Power BI Desktop (Power Query, Data Modeling, DAX)
- **Data volume:** 13 tables · 143 columns · 233,746 rows (core fact table alone: 120,000 transactions)

## Methodology

1. **Data modeling** — designed a star schema from scratch, starting from real stakeholder questions rather than an existing dataset. Determined fact-table grain deliberately (e.g. `fact_sales` at line-item level, `fact_inventory` at weekly snapshot level) rather than defaulting to maximum granularity.
2. **SQL layer** — schema DDL with enforced foreign keys, systematic data validation (null checks, orphaned FK checks, business-logic outlier checks), a view-based cleaning layer, and analytical queries using window functions (`LAG`, `RANK`, `NTILE`, `PARTITION BY`).
3. **Power BI data model** — connected to MySQL (Import mode), built and individually audited every relationship (cardinality, cross-filter direction), marked the official date table.
4. **DAX** — 40+ measures across foundational KPIs, time intelligence (`CALCULATE`, `SAMEPERIODLASTYEAR`, `DATEADD`), and a full RFM (Recency/Frequency/Monetary) customer segmentation model built as calculated columns.
5. **Dashboard design** — 8 pages sharing one consistent navigation/visual system, each built around 4 charts chosen because they were tested against the real data first — not just because a chart "type" seemed appropriate.

## Key Results & Insights

- **North America has zero online store presence** — a real coverage gap surfaced directly by the Sales Performance dashboard's region/channel breakdown, not assumed in advance.
- **RFM segmentation required real recalibration** — initial generic thresholds classified 89% of customers as "Champions"; rebuilding the thresholds against actual data quartiles produced a properly balanced, actionable 6-segment split (Champions, Loyal, At Risk, Churned, etc.).
- **Electronics drives ~60% of category revenue**, while Europe (not North America) leads regional revenue — correcting an initial, unverified assumption.
- **Individual supplier reliability scores range from 58.8 to 100** — wide enough spread to directly flag underperforming suppliers for contract review.
- Several planned charts (carrier performance comparison, acquisition-channel revenue) were **tested and dropped** when the data showed no meaningful pattern — a deliberate discipline against presenting a chart just because it was planned.

## Repo Structure

```
northstar-retail-bi-dashboard/
├── README.md
├── powerbi/
│   └── NorthStar_Retail_BI.pbix
├── sql/
│   ├── 01_schema.sql
│   ├── 02_data_validation.sql
│   ├── 03_data_cleaning_views.sql
│   └── 04_business_views.sql
├── data/
│   └── sample_data/            # small sample CSVs (full 233K-row dataset not included — see below)
├── screenshots/
│   ├── 01_executive_overview.png
│   ├── 02_sales_performance.png
│   ├── 03_product_analytics.png
│   ├── 04_customer_analytics.png
│   ├── 05_inventory_analytics.png
│   ├── 06_supplier_performance.png
│   ├── 07_returns_logistics.png
│   └── 08_hr_analytics.png
└── docs/
    └── data_model.png          # ERD / star schema diagram
```

> **Note on data:** the full dataset (233K+ rows) is synthetically generated with realistic seasonality and referential integrity, and is too large for a typical repo. `data/sample_data/` includes a representative excerpt of each table; the full generation logic and load scripts are in `/sql`.

## How to View / Run This

**Option 1 — Just want to see it?** Check the `/screenshots` folder for all 8 dashboards, or view the walkthrough in this README.

**Option 2 — Run it yourself:**
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows only) and MySQL 8.0
2. Run `sql/01_schema.sql` through `sql/04_business_views.sql` in order to build the database
3. Open `powerbi/NorthStar_Retail_BI.pbix` in Power BI Desktop
4. Update the data source connection (Home → Transform Data → Data Source Settings) to point to your local MySQL instance
5. Refresh

## Screenshots

*(Add screenshots here — one per dashboard, in the order listed in the repo structure above. GitHub renders images directly in the README with:)*

```markdown
![Executive Overview](screenshots/01_executive_overview.png)
```

## Author

Built by Gunjan as an independent data analytics project. Feedback and questions welcome via Issues.
