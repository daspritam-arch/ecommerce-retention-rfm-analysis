# E-Commerce Customer Retention & RFM Analysis

Customer retention cohort analysis and RFM segmentation on **779k+ e-commerce transactions** using **Python (Pandas, Seaborn)** and **Power BI**.

---

## Dashboard Preview

![Power BI Dashboard](Customer%20Analytics%20%26%20Retention%20Dashboard.png)

## Cohort Retention Heatmap

![Cohort Analysis](cohort_analysis.png)

---

## Project Overview
* **Business Problem:** Understand customer repeat-purchase behavior, identify retention drop-offs over time, and segment customers by value to support targeted marketing.
* **Dataset:** Online Retail II (~779,425 cleaned transaction rows). *(The full cleaned CSV exceeds GitHub's 25 MB browser limit and is not uploaded here; you can download the original dataset from Kaggle or the UCI Machine Learning Repository.)*
* **Tools Used:** Python (Pandas, Seaborn, Matplotlib), Power BI Desktop, DAX.

## Key Steps
1. **Data Cleaning (Python):** Removed canceled orders, missing customer IDs, duplicates, and invalid quantities/prices.
2. **Cohort Analysis:** Grouped customers by their first purchase month (`CohortMonth`) and tracked monthly retention rates (`CohortIndex`).
3. **RFM Segmentation:** Scored customers on **Recency**, **Frequency**, and **Monetary** value to categorize them into actionable segments (e.g., Champions, Loyal Customers, At Risk, Lost).
4. **Interactive Dashboard (Power BI):** Built KPI cards, a Cohort Retention Heatmap, an RFM Bubble Chart, a Segment Breakdown chart, a Monthly Sales Trend, and interactive slicers.

## Files in This Repository
* `Customer Analytics & Retention Dashboard.pbix` – Full interactive Power BI report.
* `Customer Analytics & Retention Dashboard.png` – Screenshot of the completed dashboard.
* `cohort_analysis.png` – Retention heatmap generated during analysis.
* `Cohort_Data.csv` – Processed monthly cohort retention matrix.
* `RFM_Segmentation.csv` – Customer-level RFM metrics and segment labels.
