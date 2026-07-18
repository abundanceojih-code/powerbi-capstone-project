
# FIFA World Cup: Five-Tournament National Team Performance Analysis

## Project Overview
This repository contains a production-grade, enterprise Business Intelligence solution developed for **Super Sport Gaming Coy**[span_2](start_span)[span_2](end_span). The project transitions siloed, denormalized historical World Cup tournament statistics into a central, governed semantic model and highly interactive dashboard to drive strategic data decisions, odd-modeling, and platform user engagement[span_3](start_span)[span_3](end_span).)

---

## Business Problem Statement
Super Sport Gaming Coy required a consolidated analytical engine to evaluate five historical FIFA World Cup tournament cycles (2002–2018)[span_5](start_span)[span_5](end_span). The business needed to isolate overall tournament benchmarks, identify performance outliers (dominance vs. low point collections), map historical goal scoring trends, and enable deep-dive comparisons of specific teams (such as France and Nigeria) to optimize platform odds and target promotions[span_6](start_span)[span_6](end_span).

---

## Dataset Description
The analysis leverages five authoritative, historical CSV files representing final tournament standings from individual editions[span_7](start_span)[span_7](end_span):
* **2002 World Cup** (Korea/Japan)[span_8](start_span)[span_8](end_span)
* **2006 World Cup** (Germany)[span_9](start_span)[span_9](end_span)
* **2010 World Cup** (South Africa)[span_10](start_span)[span_10](end_span)
* **2014 World Cup** (Brazil)[span_11](start_span)[span_11](end_span)
* **2018 World Cup** (Russia)[span_12](start_span)[span_12](end_span)

The metrics compiled per team include: Position, Games Played, Wins, Draws, Losses, Goals For, Goals Against, Goal Difference, and Points[span_13](start_span)[span_13](end_span).

---

## Tools & Technologies Used
* **Power BI Desktop** (Semantic modeling, DAX engineering, UI/UX report development)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)
* **Power Query / M-Code** (Dynamic file ingestion, metadata column extraction, and source data reconciliation)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)
* **Power BI Service** (Cloud workspace deployment, scheduled refresh architecture, and governance mapping)[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span)
* **GitHub** (Version control and portfolio deployment documentation)[span_20](start_span)[span_20](end_span)

---

## Data Architecture: Star Schema
To maximize query performance and ensure clear filter context, the model implements a strict Star Schema architecture instead of a flat-table structure[span_21](start_span)[span_21](end_span):
* **Fact Table:** `Fact_Tournament_Standings` (160 rows capturing historical metrics)[span_22](start_span)[span_22](end_span)
* **Dimension Tables:** 
  * `Dim_Teams` (59 unique country records utilizing SCD Type 1 management)[span_23](start_span)[span_23](end_span)
  * `Dim_Calendar` (Custom date table marked explicitly for Time Intelligence functions; auto date/time disabled)[span_24](start_span)[span_24](end_span)
* **Relationships:** Unified single-direction, one-to-many ($1 \rightarrow *$) filters running cleanly from dimensions to the fact table[span_25](start_span)[span_25](end_span).
* **DAX Management:** All business logic is isolated into a dedicated, visual-free measures table (`table_Measures`)[span_26](start_span)[span_26](end_span).

---

## Key Findings
* 🌍 **Global Benchmarking:** A total of 59 unique countries participated across the five-tournament cycle[span_27](start_span)[span_27](end_span). Brazil emerged as the most dominant side with 15 wins, while teams like Togo and Panama sat at the bottom of the points register[span_28](start_span)[span_28](end_span).
* 📈 **Trend Intelligence:** Multi-page analytics show an overall increasing trend in tournament scoring over the five-tournament window, hitting a major cyclical peak of 171 goals in 2014[span_29](start_span)[span_29](end_span).
* 🦅 **Team Efficiency Profiles:** Using dynamic parameter toggles, data indicates France hit peak offensive efficiency in 2018 with 14 goals[span_30](start_span)[span_30](end_span). Nigeria maintained a historical win rate of 27% (6 wins, 3 draws, 13 losses), showing a persistent defensive bottleneck against top-tier European teams[span_31](start_span)[span_31](end_span).

---

## Top Recommendations
1. **Pipeline Odd Integrations:** Integrate the dynamic DAX team ranking architecture into the platform odd-calculation pipeline to leverage historical point margins and improve live line-setting accuracy by 5-10%[span_32](start_span)[span_32](end_span).
2. **Targeted User Promotions:** Launch targeted regional marketing campaigns focused on high-scoring team profiles (like France) during active international windows to maximize platform activity, as goal volume heavily correlates with user engagement[span_33](start_span)[span_33](end_span).
3. **Automated Scale Architecture:** Utilize the decoupled data layer to seamlessly ingest future tournament results with zero layout disruption, establishing routine workspace scheduled refreshes[span_34](start_span)[span_34](end_span).

---

## Repository Structure
```text
powerbi-capstone-project/
├── model/
│   └── LastName_FirstName_PBI_Capstone.pbip       # Main Power BI File
├── documentation/
│   └── LastName_FirstName_PBI_DataDictionary.pdf  # Model Governance Pack
├── case-study/
│   └── LastName_FirstName_PBI_CaseStudy.pdf       # Executive Analytical Report
└── README.md                                      # Repository Homepage
