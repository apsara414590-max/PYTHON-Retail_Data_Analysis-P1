# BlueMart Retail Sales & Inventory Analysis 📊

## 📌 Project Overview

This project focuses on analyzing BlueMart retail sales and inventory data using Python.

The objective is to understand sales performance, identify profitable product categories, analyze store performance, evaluate sales channels, and detect potential inventory stockout risks.

The project uses Python libraries such as Pandas, NumPy, and Matplotlib for data cleaning, exploratory data analysis (EDA), business analysis, and visualization.

## 🎯 Business Objectives

- Analyze monthly sales trends.
- Identify highest revenue-generating product categories.
- Calculate product profitability.
- Evaluate store and city-wise sales performance.
- Analyze sales channel contributions.
- Identify high-selling products with low inventory.
- Detect products below their reorder points.
- Identify products generating high sales but relatively low profit.

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## 📂 Dataset Information

The project uses four datasets:

| Dataset | Description |
|---|---|
| bm_sales.csv | Retail sales transactions |
| bm_skus.csv | Product and pricing information |
| bm_stores.csv | Store and location details |
| bm_inventory.csv | Inventory and stock information |

### Dataset Size

- Sales Records: 641,843
- Products: 200
- Stores: 50
- Inventory Records: 8,735

## 🔍 Project Workflow

### 1. Data Loading & Inspection
- Imported datasets using Pandas.
- Inspected data using head(), info(), describe(), shape and columns.
- Checked data types and dataset structure.

### 2. Data Quality Assessment
- Checked missing values.
- Identified duplicate records.
- Checked referential integrity between sales, products and stores.

### 3. Data Cleaning
- Converted date columns into datetime format.
- Removed duplicate sales records.
- Standardized text formatting.
- Prepared datasets for analysis.

### 4. Data Integration
- Merged Sales and Product datasets using sku_id.
- Merged Store information using store_id.
- Combined data for business analysis.

### 5. Exploratory Data Analysis (EDA)

Performed business analysis to answer important questions:

1. How are sales changing over time?
2. Which categories generate the highest sales and profit?
3. Which products are most profitable?
4. Which stores and cities are performing best?
5. Which sales channel contributes the most revenue?

### 6. Inventory Analysis

Analyzed inventory data to identify:

- High-selling products with low stock.
- Products below reorder points.
- Potential stockout risks.
- High-sales and low-profit products.

## 📈 Key Visualizations

- Monthly Sales Trend – Line Chart
- Category-wise Sales vs Profit – Bar Chart
- Top 10 Profitable Products – Bar Chart
- Store-wise Sales Performance – Bar Chart
- City-wise Sales Performance – Bar Chart
- Sales Channel Revenue Contribution – Bar Chart

## 💡 Business Insights

This project helps businesses:

- Understand monthly sales performance.
- Identify profitable categories and products.
- Compare store and city performance.
- Understand revenue contribution by sales channel.
- Identify inventory replenishment requirements.
- Detect products requiring profitability improvement.

## 📚 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- Data Integration and Merging
- GroupBy and Aggregation
- Missing Value Analysis
- Duplicate Detection
- Business Problem Solving
- Data Visualization
- Inventory Analysis

## 👨‍💻 Author

**Akash Maurya**

Aspiring Data Analyst

Skills: Python | SQL | Pandas | NumPy | Matplotlib | Power BI | Pyspark | Azure

GitHub: [https://github.com/apsara414590-max]
