# OM 621: Supply Chain Analytics — Seoul Bike Sharing Analysis

## Executive Summary
This repository documents my work for **OM 621 (Supply Chain Analytics)** in the Master of Science in Supply Chain Analytics program at California State University San Marcos (CSUSM). Rather than treating bike-share demand and operational performance as isolated numbers, these assignments approach urban mobility and fleet operations as a data-driven supply chain problem—examining demand patterns, weather and seasonal drivers, availability bottlenecks, and operational decision-making.

To make the analysis clear, practical, and easy to explore, this project combines **storytelling narratives**, a **Python Notebook** workflow for data cleaning, exploratory analysis, and visualization, and **Power BI Dashboard** demos for interactive exploration. Visitors can browse the repository folders to inspect the underlying [data](data/), reproducible code in [notebook/](notebook/), exported charts in [plots/](plots/), and dashboard files in [pbi/](pbi/).

---

## Assignments Overview, Findings & Accomplishments
Across OM 621, I built an end-to-end analytical workflow moving from raw data exploration to executive storytelling and interactive reporting:

* **Data & Exploratory Analysis (Python Notebook):** Cleaned and analyzed Seoul bike-sharing demand data to uncover how time of day, day of week, seasonality, and weather conditions shape rental volume and fleet utilization.
* **Visual Storytelling (Plots & Power BI):** Translated analytical findings into clear charts (`plots/`) and interactive Power BI views (`pbi/`) so stakeholders can spot peak demand windows, compare operating conditions, and evaluate capacity needs.
* **Key Findings & Takeaways:**
  * Demand fluctuates sharply across commuter peaks, seasonal shifts, and weather conditions, underscoring the need for flexible fleet positioning and proactive availability planning.
  * Pairing statistical/exploratory notebook analysis with an interactive dashboard bridges technical detail and fast decision support.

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
| **1. Hook & Context** | System overview & operational stakes | Title / context slide & overview visual | Why demand variability matters for fleet availability |
| **2. Demand Patterns** | Temporal & seasonal rental trends | Time-series / hourly & seasonal charts | When demand surges and eases across operating cycles |
| **3. Influencing Factors** | Weather & condition impacts | Comparison charts / Power BI views | How external conditions shift rental behavior |
| **4. Operational Implications** | Recommendations & next steps | Summary visual / callout frame | Practical actions to improve readiness and service |

* **Presentation Slides:** [Seoul bike rental demand planning](slides/Seoul%20bike%20rental%20demand%20planning.pptx)
* **Power BI Dashboard:** [Seoul Rental Power BI Dashboard](pbi/Seoul_Rental.pbix)
