````markdown
# Retail Sales Data Warehouse – ETL & Data Quality Validation

## Project Overview
This project implements a complete Retail Sales Data Warehouse using Medallion Architecture in Databricks.

The objective of the project is to design, validate, and test an ETL pipeline for loading retail sales data from raw source files into a structured Data Warehouse.

The project includes:
- Bronze Layer (Raw Data Ingestion)
- Silver Layer (Data Cleaning & Validation)
- Gold Layer (Dimensional Modeling & Analytics)

The implementation also includes:
- Data Quality Validation
- Incremental Loading
- SCD Type 2 Logic
- Referential Integrity Checks
- Delta Table Creation
- Business-Level Fact & Dimension Tables

---

# Architecture

```text
Source CSV Files
        ↓
Bronze Layer
(Raw Ingestion)
        ↓
Silver Layer
(Cleaned & Validated Data)
        ↓
Gold Layer
(Dimensional Data Warehouse)
````

---

# Technologies Used

* Databricks
* SQL
* Delta Lake
* Medallion Architecture
* ETL Concepts
* Data Warehouse Modeling
* GitHub

---

# Source Files

The project uses the following source datasets:

1. customers_src.csv
2. products_src.csv
3. stores_src.csv
4. sales_transactions_src.csv

---

# Bronze Layer

The Bronze Layer is responsible for:

* Raw CSV ingestion
* Preserving source data
* Initial table creation
* Maintaining raw records without transformation

### Tables Created

* bronze_customers
* bronze_products
* bronze_stores
* bronze_sales

---

# Silver Layer

The Silver Layer performs:

* Data cleaning
* Duplicate removal
* Null handling
* Data standardization
* Referential integrity validation
* Data quality checks

### Transformations Implemented

* Trim spaces
* Lowercase email formatting
* Proper casing using INITCAP
* Remove invalid records
* Remove duplicate records
* Validate foreign keys

### Tables Created

* silver_customers
* silver_products
* silver_stores
* silver_sales

---

# Gold Layer

The Gold Layer contains business-ready warehouse tables.

### Dimension Tables

* DimCustomer (SCD Type 2)
* DimProduct
* DimStore

### Fact Table

* FactSales

### Features Implemented

* Surrogate Keys
* Incremental Loading
* Historical Tracking
* Active/Inactive Customer Records
* Amount Calculation
* Business Aggregations

---

# SCD Type 2 Implementation

Implemented SCD Type 2 logic for DimCustomer:

* Tracks customer history
* Maintains active and inactive records
* Handles city/address changes
* Uses StartDate, EndDate, and IsActive fields

### Supported Scenarios

* Same customer with no changes
* Customer city update
* Customer address update
* Duplicate customer handling

---

# Incremental Load Strategy

### Day 1

* Full Load

### Day 2+

* Incremental Load
* Only new or changed records processed

Implemented:

* Insert new records
* Expire old customer records
* Insert updated customer versions
* Incremental FactSales loading

---

# Data Quality Validation

The project validates:

* Duplicate records
* Null values
* Invalid references
* Data formatting issues
* Referential integrity
* Row count validation
* Data transformation validation

---

# Amount Calculation

FactSales Amount column is derived using:

```sql
Amount = Quantity × UnitPrice
```

---

# Project Files

| File                 | Description                    |
| -------------------- | ------------------------------ |
| 1_bronze_layer.sql   | Raw data ingestion             |
| 2_silver_Cleaned.sql | Data cleaning and validation   |
| 3_gold_layer.sql     | Warehouse dimensions and facts |

---

# ETL Testing Covered

* Source to Target Validation
* Data Transformation Testing
* Data Quality Testing
* SCD Type 2 Validation
* Full Load Testing
* Incremental Load Testing

---

# Key Learnings

Through this project:

* Implemented Medallion Architecture
* Built ETL pipelines in Databricks
* Applied Data Warehouse concepts
* Implemented SCD Type 2 logic
* Performed Data Quality Validation
* Worked with Delta Lake tables
* Managed Incremental Loads

---

# Future Enhancements

* Add CI/CD integration
* Add automated monitoring and alerting
* Implement file archival validation
* Add dashboard reporting
* Integrate with Power BI/Tableau

---
