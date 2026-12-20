# Superstore Sales and Profitability Analysis

## Project Overview

An end-to-end retail data analytics project using Python, SQL, and Microsoft Power BI. The project explores sales performance, profitability, customer activity, product performance, and regional trends using the Sample Superstore dataset.

## Project Objectives

- Evaluate overall sales and profitability.
- Compare sales and profit across product categories and regions.
- Identify top-performing products and customers.
- Examine discount levels in relation to sales and profit.
- Present business findings through interactive Power BI dashboards.

## Tools and Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **SQL:** SQLite
- **Business Intelligence:** Microsoft Power BI
- **Development environment:** Jupyter Notebook

## Dataset

**Dataset:** Sample Superstore

- Records: 9,994
- Columns: 21
- Missing values: 0
- Duplicate rows: 0

**Source:** [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

The dataset contains order dates, shipping details, customer and product information, sales, quantity, discount, and profit.

## Project Components

### 1. Python Analysis

The Jupyter Notebook covers:

- Loading and inspecting the dataset
- Checking data quality
- Calculating key business metrics
- Analysing sales and profit by category and region
- Exploring monthly sales trends
- Identifying top-selling products and customers
- Analysing profitable and loss-making products
- Exploring the relationship between discounts and profit

### 2. SQL Analysis

The SQL script contains queries for:

- Overall business performance
- Sales by category and region
- Top 10 customers
- Top 10 products
- Monthly sales
- Discount analysis
- Loss-making products
- Category and region analysis

*Note: The SQL script is included as a project component; its execution has not yet been fully re-verified.*

### 3. Power BI Dashboard

The Power BI report is organised into four pages:

1. Executive Overview
2. Sales Analysis
3. Product and Profitability Analysis
4. Customer and Regional Analysis

The report uses KPI cards, charts, tables, and slicers to explore the dataset from different business perspectives.

## Key Findings

Based on the dataset analysis:

- **Total Sales:** $2,297,200.86
- **Total Profit:** $286,397.02
- **Total Orders:** 5,009
- Technology was the highest-performing category by sales and profit.
- The West region recorded the highest sales.

## Project Files

The project is organised into the following structure:

```text
Superstore-Sales-Profitability-Analysis/
|
|-- Python/
|   |-- Sales_Analysis.ipynb
|
|-- SQL/
|   |-- sales_analysis.sql
|
|-- PowerBI/
|   |-- Superstore_Sales_Profitability_Dashboard.pbix
|
|-- Dataset/
|   |-- Sample - Superstore.csv
|
|-- Screenshots/
|
|-- Documentation/
|
|-- README.md
```

## Conclusion

This project demonstrates a retail data analytics workflow combining Python-based data exploration, SQL analysis, and Power BI visualisation. It uses sales and profitability metrics to identify business patterns and communicate findings that can support data-informed decisions.
