# Budapest Airbnb Market Analysis: The Impact of Summer Mega-Events
**Authors:** Mariia Karas, Liubov Undir, Yuliia Petrushko, Tetiana Tkachenko

[![Tableau Public](https://img.shields.io/badge/Tableau_Public-Interactive_Story-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/shared/4FFG36MP8?:display_count=n&:origin=viz_share_link)

> **Interactive Dashboard:** [View Full Story on Tableau Public](https://public.tableau.com/shared/4FFG36MP8?:display_count=n&:origin=viz_share_link)

---

## Executive Summary

An analytical investigation into the dynamics of the Budapest short-term rental market during the high-tourism summer period of 2025. Evaluating **37,808 listing snapshots** across July, August, and September, this project quantifies how major international events—specifically the **Formula 1 Hungarian Grand Prix** and the **Sziget Festival**—influence pricing behavior, host competition, capacity distribution, and regulatory compliance.

---

## Key Analytical Findings

* **Statistical Outlier Calibration (IQR Method):** Raw listing prices contained extreme anomalies peaking above 31,000,000 HUF. Applying Interquartile Range (IQR) filtering established a true baseline market median of **21,913 HUF** and an average of **24,030 HUF**.
* **Event-Driven Pricing Dynamics:** Rental rates and estimated monthly revenue peaked in July (8.31B HUF total market revenue; 28,366 HUF median price) as hosts priced in forward demand ahead of August's F1 and Sziget events. Premium properties remained heavily clustered within central inner-city districts.
* **Market Dominance by Commercial Operators:** Multi-listing commercial hosts control **73% of active inventory** despite representing only 32% of total distinct host IDs. Professional operators capture higher market revenue through sub-1-hour response rates and dynamic event pricing.
* **Guest Sentiment & Seasonal Volume:** Monthly review volumes exhibited consistent year-over-year expansion from 2021 to 2025, driven predominantly by Entire Home/Apartment bookings. Central nightlife and academic/cultural districts consistently achieved top check-in and location sentiment scores (4.86–4.90+).
* **Regulatory Compliance vs. Perceived Quality:** High density and premium pricing remained concentrated in central districts (e.g., District V, VI, VII). While peripheral districts (such as XIX and XIV) exhibited elevated shares of unlicensed or invalid listings, statistical correlation demonstrated that licensing status had **no negative impact** on guest review scores.

---

## Dashboard Architecture

The Tableau Story is structured into six interactive views:

1. **Introduction:** Core business problem, analytical pillars, and dataset scope.
2. **Outliers Effect on Price:** Distribution analysis before and after IQR filtering.
3. **What Drives Pricing in Budapest Rental Market?:** Revenue drivers, room-type segmentation, geographic clusters, and price bins.
4. **Guest Experience & Reviews:** Multi-year review volume trajectories, seasonal metrics, and 5-category sentiment breakdowns.
5. **Host Profiles & Market Structure:** Commercial vs. casual host ratios, portfolio distribution, response times, and Superhost impact.
6. **Rental Market Distribution & Regulatory Analysis:** District-level licensing compliance audits and review score correlations.

---

## Technical Toolkit

* **Analytics & Visualization:** Tableau Desktop / Tableau Public (Interactive Story Points, Dual-Axis Spatial Mapping, Parameter-driven Metric Selectors, Calculated Fields, Binned Histograms).

---

## Repository Structure

```text
├── Budapest_Airbnb_Market_Analysis.twbx   # Packaged Tableau Workbook (Data + Viz)
└── README.md                             # Project documentation
