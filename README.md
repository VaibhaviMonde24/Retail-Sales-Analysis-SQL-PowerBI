# Retail Sales Analysis | Excel, MySQL, Python & Power BI

## Project Overview

This project focuses on analysing retail sales data to identify business trends, evaluate product and regional performance, understand customer purchasing behaviour, and generate actionable business insights.

I used Excel, MySQL, Python and Power BI to perform data cleaning, data analysis, customer segmentation, sales forecasting and interactive data visualisation.

## Dataset Information

- **Dataset:** Sales Forecasting – Superstore
- **Source:** Kaggle
- **Records:** 9,800
- **Columns:** 18
- **Period:** 2015–2018

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data inspection, PivotTables, formulas and dashboards |
| MySQL | Data storage, data quality checks and SQL queries |
| Python | Data analysis, RFM analysis and forecasting |
| Google Colab | Python development |
| Power BI | Interactive dashboards and visualisation |
| DAX | Measures and customer classification |

## Project Workflow

1. Dataset inspection and preparation.
2. Excel analysis using PivotTables and formulas.
3. Database and table creation in MySQL.
4. CSV data import and verification.
5. SQL-based business analysis.
6. Python analysis and customer segmentation.
7. Sales forecasting using Python.
8. Power BI dashboard development using DAX.
9. Business insights and recommendations.

## 1. Excel Analysis

Created an Excel workbook containing:

- Cleaned dataset.
- PivotTables for category-wise, region-wise and segment-wise sales.
- Excel formulas and KPI calculations.
- Interactive dashboard.
- Charts for category, region, segment and monthly sales.
- Slicers for Region, Category and Segment.

**Key Excel KPIs:**

- Total Sales: $2,261,536.78
- Total Records: 9,800
- Unique Orders: 4,922
- Unique Customers: 793

**File:** [Retail Sales Analysis Excel](Retail_Sales_Analysis_Excel.xlsx)

## 2. MySQL Analysis

Used MySQL to perform business-oriented SQL analysis.

Topics covered:

- Data exploration and quality checks.
- Category and sub-category analysis.
- Regional sales performance.
- Customer and product analysis.
- Monthly and yearly sales trends.
- Shipping analysis.
- State and city performance.
- Customer purchase frequency and retention.

**SQL File:** [queries.sql](queries.sql)

## 3. Python Analysis

Performed Python analysis using Google Colab.

Key activities:

- Missing-value and duplicate checks.
- Date-based sales analysis.
- Monthly and yearly sales trends.
- RFM (Recency, Frequency, Monetary) analysis.
- Customer segmentation.
- Sales forecasting for 2019 and 2020.

**Sales Forecast:**

| Year | Forecasted Sales |
|---|---:|
| 2019 | $782,220.19 |
| 2020 | $868,954.59 |

**Python Notebook:** [Retail Sales Analysis Python](Retail_Sales_Analysis_Python.ipynb)

## 4. Power BI Dashboards

Developed four interactive dashboard pages:

1. Sales Overview
2. Detailed Analysis
3. Customer and Geographic Analysis
4. Customer Retention and Product Insights

Used DAX measures to support KPI calculations and customer classification.

**Power BI File:** [SuperStore Analysis](SuperStore_Analysis.pbix)

## Key Business Insights

1. Technology generated $827,455.87, contributing 36.6% of total sales.
2. West region contributed $710,219.68, representing 31.4%.
3. Consumer segment generated $1,148,060.53, representing 50.8%.
4. Phones was the top sub-category with $327,782.45 in sales.
5. California recorded the highest state sales at $446,306.46.
6. Repeat customers accounted for 780 out of 793 customers.
7. November 2018 recorded the highest monthly sales at $117,938.16.
8. Annual sales increased by approximately 20.3% in 2018.

## Data Limitations

- The dataset does not contain Quantity, Profit or Discount columns.
- Sales figures should not be interpreted as profit.
- Product record frequency does not represent units sold.
- Shipping analysis measures order-to-ship time, not delivery time.
- Forecasted sales are estimates and should not be interpreted as actual sales.

## Project Structure

```text
Retail-Sales-Analysis-SQL-PowerBI/
│
├── Documentation/
│
├── screenshots/
│
├── README.md
├── queries.sql
├── Retail_Sales_Analysis_Excel.xlsx
├── Retail_Sales_Analysis_Python.ipynb
└── SuperStore_Analysis.pbix
```

## Project Outcome

Developed an end-to-end retail sales analysis project using Excel, MySQL, Python and Power BI.

Analysed 9,800 retail records, explored customer purchasing behaviour, performed RFM-based customer segmentation, generated sales forecasts and presented business insights through interactive dashboards.

This project helped me strengthen my practical skills in SQL, Excel, Python, Power BI and data analysis.

---

**Author:** Vaibhavi Monde

**GitHub:** [VaibhaviMonde24](https://github.com/VaibhaviMonde24)
