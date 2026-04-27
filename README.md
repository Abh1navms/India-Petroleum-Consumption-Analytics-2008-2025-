# India-Petroleum-Consumption-Analytics-2008-2025-
## 📌 Project Overview
An end-to-end cloud analytics pipeline built to analyze 17 years of India's petroleum sales volume. This project transforms messy, horizontal government datasets into a normalized fact table to uncover historical consumption trends, the economic impact of the 2020 pandemic, and the primary drivers of industrial energy demand across 36 States and Union Territories.
<img width="918" height="545" alt="Screenshot 2026-04-27 135024" src="https://github.com/user-attachments/assets/800c688f-bfee-4fe1-bfd2-8737e63495c0" />
## 🛠️ Tech Stack & Architecture
* **Data Extraction & Profiling:** Microsoft Excel
* **Cloud Data Warehouse:** Snowflake
* **Data Transformation:** Advanced SQL (`UNPIVOT`, `UNION ALL`)
* **Business Intelligence:** Microsoft Power BI

## 📊 Key Business Insights
1. **The "V-Shaped" Pandemic Recovery:** National sales volume dropped sharply to 173K MT during the 2020-21 lockdowns. However, the data reveals an aggressive economic rebound, hitting an all-time high of 215K MT by 2024-25.
2. **The True Heavyweights:** While personal vehicle consumption is high nationwide, **Gujarat** leads the nation in total sales volume (0.34M MT) over the 17-year period, highlighting its role as India's primary petrochemical refining and industrial hub, narrowly beating Maharashtra.
3. **The Baseline:** The average sales volume across all regions is 4.76K MT, providing a clear benchmark to identify high-growth industrial corridors.

## ⚙️ Data Engineering Workflow
### 1. Data Staging
Raw data was sourced in wide-format CSVs (one column per year) and loaded into Snowflake staging tables (`raw_ms`, `raw_hsd`, `raw_all`).

### 2. Data Transformation (SQL)
To make the data BI-ready, I wrote a custom SQL script to restructure 17 years of horizontal columns into a clean, normalized, vertical Fact Table.
<img width="1014" height="596" alt="Screenshot 2026-04-27 135553" src="https://github.com/user-attachments/assets/090afc8a-d082-46a2-b7e6-a4963afe21ec" />
3. Data Visualization
Connected Power BI via Direct URL to the Snowflake warehouse to build an interactive, dark-themed geographic dashboard. Applied "Single Select" logic to prevent KPI double-counting across the nested product hierarchies.
Actively looking for Junior Data Analyst opportunities .
