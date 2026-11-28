# Microsoft Fabric Sales Analytics Project

An end-to-end sales analytics project built with Microsoft Fabric. The project moves sales data through a layered data workflow and makes it available for analysis in a Power BI report.

## Project Overview

This project demonstrates a sales data workflow using Microsoft Fabric:

1. Load source CSV data through a Fabric pipeline.
2. Store the raw data in the Lakehouse Bronze layer.
3. Transform Bronze data into the Silver layer using notebooks.
4. Build the Gold layer for analytics.
5. Load transformed data into a Fabric Warehouse.
6. Explore sales performance in a Power BI report.

## Architecture and Workflow

The pipeline `pl_ingest_sales` contains these activities:

- **Raw_csv** — Copy data from the CSV source.
- **Copy_data_to_delta** — Notebook step to write data to Delta.
- **Transform_bronze_to_silver** — Notebook step to transform Bronze data into Silver.
- **Build_gold_layer** — Notebook step to create the Gold layer.
- **Transform_silver_to_warehouse** — Copy data into the Warehouse.

### Data Layers

The Lakehouse `lh_sales` contains tables including:

- `bronze_sales`
- `silver_sales`
- `sales_data`
- `gold_sales_summary`
- `fact_sales`
- `dim_customer`
- `dim_product`
- `dim_region`

The Warehouse `wh_sales` uses an `analytics` schema and contains sales fact and dimension tables, including `fact_sales`, `dim_customer`, `dim_date`, `dim_product`, and `dim_region`.

## Power BI Report

The **Sales Analytics Overview** report includes:

- Total revenue and revenue in USD
- Total orders and total quantity
- Average revenue per customer
- Average quantity per order
- Monthly revenue and order trend
- Orders by product category
- Revenue and orders by region
- Revenue by category
- Quantity sold by product category
- Top 10 customers by revenue

The report includes slicers for date, month, quarter, and year.

## Screenshots

### Pipeline
![Fabric sales pipeline](Data/Pipeline.png)

### Lakehouse
![Sales Lakehouse tables](Data/Sales_lakehouse.png)

### Warehouse
![Sales Warehouse schema and tables](Data/Sales_warehouse.png)

### Power BI Report
![Sales Analytics Overview report](Data/Sales_analytics_overview.png)

## Tools and Technologies

- Microsoft Fabric
- Fabric Data Pipeline
- Fabric Lakehouse
- Notebooks and Delta tables
- Fabric Warehouse
- Power BI

## Notes

This repository documents the project workflow and includes screenshots of the Fabric pipeline, Lakehouse, Warehouse, and report.
