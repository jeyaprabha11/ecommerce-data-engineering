# E-Commerce Data Engineering Project

## Project Overview

This project implements an end-to-end E-Commerce Data Engineering pipeline using Microsoft Azure services. The objective is to transform raw e-commerce data into clean, structured, and business-ready datasets for analysis and visualization.

## Technologies Used

- Azure Data Lake Storage Gen2 (ADLS Gen2)
- Azure Data Factory (ADF)
- Azure Databricks
- Python
- PySpark
- Spark SQL
- Delta Lake
- Power BI
- GitHub

## Project Architecture

**Data Flow:**

Raw CSV Files → Bronze Layer → Silver Layer → Gold Layer → Spark SQL Analysis → Power BI Dashboard

Azure Data Factory orchestrates the Silver and Gold transformation notebooks.

## Medallion Architecture

### 1. Bronze Layer – Raw Data

- Uploaded 9 raw CSV files into Azure Data Lake Storage Gen2.
- Stored the original source data without transformation.

### 2. Silver Layer – Data Cleaning and Transformation

- Used PySpark in Azure Databricks.
- Handled duplicate records and data quality issues.
- Performed data type conversions and column standardization.
- Stored cleaned datasets in Delta Lake format.

**Silver Tables:**

- Customers
- Geolocation
- Order Items
- Order Payments
- Order Reviews
- Orders
- Products
- Sellers
- Category Translation

### 3. Gold Layer – Business-Level Aggregation

- Joined multiple Silver tables using common keys.
- Created aggregated datasets for business analysis.
- Stored the results in Delta Lake format.

**Gold Tables:**

- Daily Sales Summary
- Product Performance
- Seller Performance
- Customer Summary
- Payment Summary
- Delivery Performance
- Review Summary
- Geo Summary

## Data Quality Validation

Performed validation on the transformed datasets:

- Row count validation
- Null value checks
- Duplicate record checks
- Schema validation
- Key-based validation

## Spark SQL Analysis

Used Spark SQL to answer business questions:

1. Monthly revenue analysis
2. Top 10 products by revenue
3. Top 10 sellers by revenue
4. Payment method analysis
5. Customer purchase analysis
6. Delivery performance analysis
7. Review score analysis
8. City-wise revenue analysis

## Azure Data Factory Orchestration

Created an Azure Data Factory pipeline to orchestrate the Databricks notebooks.

**Pipeline Flow:**

Silver Transformation → Gold Transformation

Successfully executed and validated both notebook activities.

## Power BI Dashboard

Connected the Gold datasets to Power BI Desktop and developed an E-Commerce Analytics Dashboard.

**Dashboard Visualizations:**

- Monthly Sales Analysis
- Top 10 Products
- Top 10 Sellers
- Payment Analysis
- Customer Analysis
- City-wise Revenue

## Repository Contents

- `01_bronze_validation.ipynb` – Bronze layer validation
- `02_silver_transformation.ipynb` – Silver layer cleaning and transformation
- `03_gold_transformation.ipynb` – Gold layer aggregation
- `04_gold_validation.ipynb` – Gold layer data quality validation
- `05_spark_sql_analysis.ipynb` – Business analysis using Spark SQL

## Dataset

Olist Brazilian E-Commerce Public Dataset – Kaggle.

## Power BI Dashboard

![E-Commerce Analytics Dashboard](Olist_Ecommerce_Dashboard_Image.png)
