# Sales & Profitability BI Analysis

Interactive Business Intelligence dashboard analyzing sales, costs, marketing ROI, and YoY profitability using Excel, Power Pivot, and DAX.

## 🖥️ Dashboard Previews

### 1. Profitability Trends
![Profitability Trends Dashboard](profitability_trends_dashboard.png)

### 2. Performance & YoY Analysis
![Performance YoY Dashboard](performance_yoy_dashboard.png)

## 🟢 Project Objective
Evaluate e-commerce profitability, cost structures, and Pay-Per-Click (PPC) advertising efficiency across multiple Amazon marketplaces (North America and Europe) from 2019 to 2020. The goal is to identify top-performing brands and products, monitor Year-over-Year (YoY) financial trends, and assess how ad spend impacts net profit margins.

## 🟢 Tools & Techniques
* **Microsoft Excel (Data Visualization & UI):** Designed two interactive dashboards featuring dynamic combo charts, Top-N product rankings, timeline controls (`2019–2020`), and synchronized multi-dimensional slicers (Region, Marketplace, Brand Classification, and Brand).
* **Power Query (ETL):** Cleaned, standardized, and consolidated multi-marketplace e-commerce datasets (North America & Europe) into an analysis-ready format.
* **Power Pivot (Data Modeling):** Built a relational data model connecting sales, operational costs, PPC advertising metrics, and a dedicated calendar table for time-intelligence calculations.
* **DAX (Data Analysis Expressions):** Created custom explicit measures for core KPIs (`.sales`, `.cost`, `.profit`, `.ppc_cost`, `.ppc_sales`) and dynamic Year-over-Year variance calculations (`.% profit YoY`, `.% sales YoY`, `.% ppc_cost YoY`).

## 🟢 Key Insights
* **Top Brand Concentration:** Brand **A** leads cumulative profitability with over **$8.1M**, followed by Brand **C** ($5.0M) and Brand **B** ($3.8M), showing a strong Pareto distribution across the 26-brand portfolio.
* **Strong Q4 Seasonality:** Both 2019 and 2020 exhibit pronounced revenue and profit spikes in **December** (reaching **$2.50M** profit in Dec 2019 and **$2.23M** in Dec 2020), driven by holiday demand.
* **2020 YoY Contraction & Margin Resilience:** Between March and May 2020, total sales dropped sharply (**-39% to -48% YoY**) alongside deep cuts in PPC ad spend (**-47% to -76% YoY**). Despite lower top-line revenue, tighter cost control helped profit recover into positive YoY territory by August (**+6.03%**) and September (**+8.09%**).
* **Consistent Hero Product:** Product `B0171050R67U0` remained the #1 profit generator across both years, growing its annual profit from **$1.49M** in 2019 to **$1.82M** in 2020 (**+21.6%**).















## 🟢 Key Insights
* **Insight 1:** Add your first key finding here.
* **Insight 2:** Add your second key finding here.

## 🚀 How to Use
1. Download the `Sales_Profitability_BI_Analysis.xlsx` file from this repository.
2. Open it in Microsoft Excel (2016 or newer recommended for full Power Pivot compatibility).
3. Use the interactive slicers to filter by period, region, or category.
