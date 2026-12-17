# OM 621: Advanced Visual Analytics — Seoul Bike Sharing Analysis

## Executive Summary

This repository documents coursework for **OM 621 (Advanced Visual Analytics)** in the Master of Science in Supply Chain Analytics program at California State University San Marcos (CSUSM). Rather than treating bike-share demand and operational performance as isolated numbers, this project approaches urban mobility and fleet operations as a data-driven supply chain problem—examining demand patterns, weather and seasonal factors, availability bottlenecks, and operational decision-making.

To make the analysis clear, practical, and easy to explore, this project combines **storytelling narratives**, a **Python Notebook** workflow for data cleaning, exploratory analysis, and visualization, as well as **Power BI Dashboard** demos for interactive exploration. Visitors can browse the repository folders to inspect the underlying [data/](data/), reproducible code in [notebook/](notebook/), exported charts in [plots/](plots/), and dashboard files in [pbi/](pbi/).

<img src="plots/Screenshot%202026-12-17%20135830.png" alt="Hourly Bike Rentals on Holidays and Nonholidays" width="550" />
---

## Assignments Overview, Findings & Accomplishments

Throughout this project, the analysis followed an end-to-end workflow moving from raw data exploration to executive storytelling and interactive reporting:

* **Data & Exploratory Analysis (Python Notebook):** Cleaned and analyzed Seoul bike-sharing demand data to uncover how time of day, day of week, seasonality, and weather conditions shape rental volume and fleet utilization.
* **Visual Storytelling (Plots & Power BI):** Translated analytical findings into clear charts (`plots/`) and interactive Power BI views (`pbi/`) so stakeholders can spot peak demand windows, compare operating conditions, and evaluate capacity needs.
* **Key Findings & Takeaways:**
  * Demand fluctuates sharply across commuter peaks, seasonal shifts, and weather conditions, underscoring the need for flexible fleet positioning and proactive availability planning.
  * Pairing statistical/exploratory notebook analysis with an interactive dashboard bridges technical detail and fast decision support.
<img src="plots/Screenshot%202026-12-17%20140404.png" alt="Seoul Bike Sharing Power BI Dashboard View" width="550" />

### Repository Structure
* `data/` — Source and processed datasets used for analysis.
* `notebook/` — Jupyter notebook(s) containing data preparation, analysis, and visualization code.
* `plots/` — Generated charts and visual figures exported from the analysis.
* `pbi/` — Microsoft Power BI dashboard files and supporting visual assets.

---

## OM 621 Assignment 1: 3-Minute Story & Storyboard
A core component of **Assignment 1** was shaping the analytical findings into a concise **3-minute story** backed by a structured **storyboard**—ensuring every chart and insight served a clear narrative arc rather than overwhelming the audience with raw metrics.

### 3-Minute Story Arc
* **Minute 1 — Context & The Core Problem:** Introduce the Seoul bike-sharing system and why matching bike supply/availability to shifting demand is an operational and supply chain challenge.
* **Minute 2 — Key Patterns & Drivers:** Walk through the main demand shifts—highlighting peak usage windows, seasonal/weather sensitivity, and where availability or utilization gaps stand out.
* **Minute 3 — Actionable Takeaways:** Connect the findings to practical operational recommendations—such as targeting rebalancing/availability efforts around high-demand periods and monitoring key demand drivers.

### Storyboard Breakdown

| Scene | Focus | Visual | Key Message |
| :--- | :--- | :--- | :--- |
| Hook & Context | System overview & operational stakes | Title & context slides | Why demand variability matters for bike availability and fleet planning |
| Demand Patterns | Temporal & seasonal rental trends | Hourly, day-of-week, & seasonal charts (`plots/`) | When rental demand peaks and eases across daily and seasonal cycles |
| Influencing Factors | Weather & condition impacts | Condition comparison charts & Power BI views (`pbi/`) | How weather and operating conditions shift rental volume |
| Operational Implications | Recommendations & next steps | Summary & action callout slides | Practical steps to improve readiness, rebalancing, and service |

* **Presentation Slides:** [Seoul bike rental demand planning](slides/Seoul%20bike%20rental%20demand%20planning.pptx)
* **Power BI Dashboard:** [Seoul Rental Power BI Dashboard](pbi/Seoul_Rental.pbix)
* *Note: GitHub opens `.pptx` and `.pbix` files on a file metadata/download page rather than rendering them inline; you can download them directly or browse exported visuals in `plots/`.*
