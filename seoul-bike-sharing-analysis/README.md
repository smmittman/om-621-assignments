# Final Presentation: Seoul Bike Sharing Analysis

Part of **OM 621 (Advanced Visual Analytics)** in the Master of Science in Supply Chain Analytics program at California State University San Marcos (CSUSM). This project approaches urban bike-share demand and fleet availability as a supply chain planning problem—combining exploratory data analysis in Python, an interactive Power BI dashboard, and an executive presentation slide deck.

## Deliverables
* **Data:** [`data/`](data/)
* **Notebook:** [`notebook/`](notebook/)
* **Plots:** [`plots/`](plots/)
* **Power BI:** [`pbi/`](pbi/)
* **Slides:** [`slides/`](slides/)

## Key Findings & Visuals
* Hourly rentals spike around commuter peaks and shift noticeably between holidays, non-holidays, seasons, and weather conditions.
* Combining reproducible notebook analysis with interactive Power BI views helps separate baseline demand from weather-driven volatility for rebalancing and fleet readiness.

<img src="plots/Screenshot%202026-12-17%20135830.png" alt="Hourly Bike Rentals on Holidays and Nonholidays" width="550" />

<img src="plots/Screenshot%202026-12-17%20140404.png" alt="Seoul Bike Sharing Power BI Dashboard View" width="550" />

## 3-Minute Story Arc
1. **Context & Stakes (0:00–0:35):** Frame Seoul bike-share availability as a capacity and positioning problem where stockouts lose trips and idle bikes waste resources.
2. **Demand Rhythm (0:35–1:25):** Show how rental volume moves across hours of the day, days of the week, and holidays vs. non-holidays.
3. **Weather & Operational Drivers (1:25–2:15):** Highlight how temperature, precipitation, and seasonality amplify or suppress demand—and how the Power BI views support filtering.
4. **Action Plan (2:15–3:00):** Close with practical rebalancing priorities, peak-window readiness, and next steps for monitoring forecast accuracy.

## Storyboard Breakdown

| Beat | Visual / Artifact | Core Message |
| :--- | :--- | :--- |
| Hook | Title & context framing (`slides/`) | Demand variability directly affects rider experience and fleet utilization. |
| Commuter vs. Holiday | Hourly comparison chart (`plots/`) | Peak-hour staffing and bike placement need separate holiday rules. |
| Seasonal & Weather Shift | Notebook & dashboard views (`notebook/`, `pbi/`) | Weather regimes explain major swings beyond simple historical averages. |
| Fleet Recommendations | Summary slide & KPI callouts (`slides/`) | Target rebalancing ahead of peak windows and review error over time. |
