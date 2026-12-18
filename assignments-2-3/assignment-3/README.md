# Assignment 3: Transportation Cost & Delivery Delay Dashboard

Part of **OM 621 (Advanced Visual Analytics)** in the Master of Science in Supply Chain Analytics program at California State University San Marcos (CSUSM).

## Overview & Business Context
Extends the multi-year transportation analysis from [Assignment 2](../assignment-2/) (`tr_data_22_24.csv`, 2022–2024) by connecting shipment records to relational lookup tables (`site_data.csv` and `division_data.csv`) inside an interactive **Power BI** report (`621Assignment3.pbix`). The goal is to let Supply Chain, Finance, and operations stakeholders slice delivery delays, transit times, and invoice amounts by site, division, and mode rather than relying only on static charts.

### Technical Stack & Data Caveats
* **Tools:** Microsoft Power BI Desktop (`.pbix` data modeling, relationships, DAX/measures if applicable, and interactive visuals), CSV source tables.
* **Scope & Limitations:** Joins depend on consistent site and division keys across `tr_data_22_24.csv`, `site_data.csv`, and `division_data.csv`. Unmapped keys, partial periods, or unbilled accruals should be reconciled against source exports before using figures for financial close.

## Analytical Questions & Dashboard Views
* **Executive & Division Rollups:** How do total invoice spend and shipment volume compare across business divisions and reporting periods?
* **Site-Level Reliability:** Which manufacturing sites drive the longest delays or widest delivery-day spreads, and do those patterns hold across regions?
* **Mode & Cost Trade-Offs:** Where do higher-cost modes buy schedule reliability, and which lanes warrant contract or carrier review?

## Data Model & Workflow
1. **Model & Relate Tables:** Imported `tr_data_22_24.csv`, `site_data.csv`, and `division_data.csv` and configured relationships connecting shipment facts to site and division dimensions.
2. **Design Interactive Pages:** Built report views, slicers, and cross-filters to support drill-downs from executive summaries to operational exceptions.
3. **Validate & Package:** Reviewed visual interactions, checked filter behavior, and saved the deliverable in [`powerbi/621Assignment3.pbix`](powerbi/).

## Stakeholder Takeaways
* **Finance:** Surfaces spend concentration and variance drivers by division before manual spreadsheet rollups.
* **Supply Chain & Operations:** Pinpoints recurring delay hotspots so teams can prioritize carrier conversations and routing audits.

## Deliverables
* **Data:** [`data/`](data/) — Source transportation and lookup tables (`tr_data_22_24.csv`, `site_data.csv`, `division_data.csv`).
* **Power BI Report:** [`powerbi/`](powerbi/) — Interactive dashboard file (`621Assignment3.pbix`).

*(Note: GitHub does not render `.pbix` files inline; download `621Assignment3.pbix` to open it in Power BI Desktop.)*
