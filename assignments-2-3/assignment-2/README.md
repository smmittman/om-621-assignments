# Assignment 2: Transportation Cost & Delivery Delay Analysis

Part of **OM 621 (Advanced Visual Analytics)** in the Master of Science in Supply Chain Analytics program at California State University San Marcos (CSUSM).

## Overview & Business Context
Transportation costs and delivery reliability directly affect both customer satisfaction and working capital. Using multi-year shipment records (`tr_data_22_24.csv`, 2022–2024), this project applies exploratory data analysis and visualization in Python to uncover how delivery delays, transit times, and invoice amounts behave across transportation modes, manufacturing sites, and regions—setting the foundation for the interactive Power BI dashboard built in [Assignment 3](../assignment-3/).

### Technical Stack & Data Caveats
* **Tools:** Python (`pandas`, visualization libraries such as `plotnine` / `matplotlib`), Jupyter Notebook.
* **Scope & Limitations:** Shipment-level records alone do not capture full organizational context (such as division ownership, site metadata, or unbilled accruals), and outliers in transit days can skew simple averages—motivating both distribution views and the relational joins in [Assignment 3](../assignment-3/).

## Analytical Questions & Focus Areas
* **Delivery Delays by Mode:** How do average delivery delays differ across transportation modes, and which modes introduce the most variability?
* **Cost vs. Delay Relationships:** How do delivery delays and total delivery days relate to invoice amounts across manufacturing sites and regions?
* **Transit-Time Distributions:** Which manufacturing sites show tighter, more predictable delivery-day distributions versus wider, higher-risk spreads?
* **Volume & Seasonality:** How do monthly invoice amounts, transportation task counts by site, and mode utilization shift over time?

## Workflow
1. **Data Preparation:** Loaded and inspected `tr_data_22_24.csv` in a Jupyter notebook (`notebooks/`), checking data types, missing values, and date fields.
2. **Exploratory Analysis & Aggregation:** Grouped shipment records by transportation mode, manufacturing site, region, and month to quantify delay patterns, task volume, and invoice trends.
3. **Visualization:** Generated static analytical charts (`plots/`) designed to highlight outliers, comparisons, and trends before moving into interactive dashboarding.

## Deliverables
* **Data:** [`data/`](data/) — Source multi-year transportation dataset (`tr_data_22_24.csv`).
* **Notebooks:** [`notebooks/`](notebooks/) — Reproducible Python EDA and plotting workflow (`assignment_2.ipynb`).
* **Plots:** [`plots/`](plots/) — Static exports covering mode delay comparisons, site transit-time distributions, invoice-vs.-delay relationships, monthly trends, and mode utilization.

## Connection to Assignment 3
The patterns and data structure validated here feed directly into [assignments-2-3/assignment-3/](../assignment-3/), where `tr_data_22_24.csv` is joined with relational lookup tables (`site_data.csv` and `division_data.csv`) inside an interactive Power BI dashboard (`621Assignment3.pbix`).
