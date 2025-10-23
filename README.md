# E-commerce Data Pipeline: Sales Performance & Trend Analysis

## 🎯 Executive Summary

This project establishes an **end-to-end Data Pipeline (ETL)** integrating on-premise data with cloud infrastructure to deliver actionable business intelligence. I transformed raw e-commerce transaction data into a robust dataset ready for analysis, culminating in a dynamic Power BI dashboard used to analyze sales performance, seasonality, and customer behavior.

The core analysis revealed critical insights for optimizing marketing and operational strategies:

* **Maximize Q4 Potential:** Capitalize on the significant revenue spike observed in **November (Q4 dominance at 37.38%)**.
* **Optimize Operational Efficiency:** Target peak sales hours between **12:00 PM and 3:00 PM** to maximize revenue generation.
* **Investigate Revenue Health:** Address the **declining trend in Average Order Value (AOV)** and **Average Items per Order**, which indicates that recent revenue growth is driven by customer volume rather than increased individual spending.

## ⚠️ Business Problem

The e-commerce business faces challenges in maintaining balanced growth health and addressing market concentration risk. While **Total Revenue reached 3.32M**, the business relies heavily on the **Q4 peak season** and a single dominant market (United Kingdom). Furthermore, the core growth engine is threatened by a **declining AOV (205.89)** and a large volume of low-value, *low-margin* transactions (evidenced by **140.09 Average Items per Order**). This highlights the need for reliable data infrastructure to diagnose the true health of the business and inform strategic marketing investments.

## 🛠️ Methodology

1.  **Data Extraction and Transformation (ETL):** Utilized **Python (Pandas)** to process 540K+ raw transaction records. The transformation layer performed data cleaning (handling missing `CustomerID`, invalid data), **outlier detection and removal** (using the IQR method), and feature engineering (creating `MonthYear`, `Quarter`, `TotalPrice`, etc.).
2.  **Cloud Data Loading (ELT Component):** Loaded the refined dataset (311K rows) into **Google BigQuery** to leverage its power as a scalable cloud data warehouse for fast querying.
3.  **Business Intelligence (BI) Modeling:** Connected Power BI to the BigQuery output (using **Import Mode** for optimal dashboard performance) and modeled the data.
4.  **DAX & Metric Creation:** Developed essential business metrics using **DAX**, including Average Order Value (AOV) and Average Items per Order.
5.  **Dashboard Development:** Designed a comprehensive Power BI dashboard to visualize trends, geographical performance, and customer segmentation.

## 💻 Skills

* **Data Engineering (ETL):** **Python (Pandas)**, Data Cleaning, Data Profiling, Outlier Handling (IQR), Feature Engineering.
* **Cloud & Database:** **Google BigQuery** (Data Loading, Querying, Storage), SQL.
* **Business Intelligence:** **Power BI** (Data Modeling, DAX, Interactive Dashboard Design, Data Storytelling).

## 📈 Result

A dynamic and interactive dashboard was created, providing stakeholders with a single source of truth for monitoring sales performance across time and customer segments. The analysis revealed key findings:

* **Strong Seasonality:** Revenue peaks sharply in **November 2011**, with **Q4 contributing 37.38%** of the total revenue.
* **Peak Activity:** The busiest transaction hours are consistently between **12:00 PM and 3:00 PM**.
* **Market Concentration:** The **United Kingdom** is the overwhelmingly dominant market, accounting for the vast majority of Total Revenue.
* **Growth Health Concern:** A simultaneous decline in **Average Order Value** and **Average Items per Order** despite overall revenue growth suggests the need to shift focus towards *customer loyalty* and increasing transaction size.

## ➡️ Next Steps

* **Deep-Dive into Customer Lifetime Value (CLV):** Implement **full RFM (Recency, Frequency, Monetary) segmentation** to better understand the value of different customer cohorts and identify which groups are most at risk of churning.
* **Geographic Expansion Analysis:** Perform a detailed analysis of secondary markets (Germany, France) to create **targeted growth strategies** and reduce market concentration risk.
