🚀 Fabric HR Attrition Data Engineering Pipeline

An end-to-end Data Engineering project built using Microsoft Fabric to design, orchestrate, and transform HR datasets into a scalable Lakehouse architecture, delivering workforce attrition insights through interactive analytics.

📌 Project Overview

A mid-sized IT company is experiencing high employee turnover. HR lacks visibility into:

Department-wise attrition trends

Salary and performance impact on resignations

Gender and age-based attrition patterns

Early churn indicators

This project builds a modern Lakehouse-based data platform to ingest, clean, transform, and model HR data for analytical reporting.

🏗️ Architecture
🔹 High-Level Architecture
Azure Data Lake Storage (Raw Files)
        ↓
Fabric Data Pipeline (Copy Activity)
        ↓
Lakehouse - Bronze Layer (Parquet)
        ↓
Dataflow Gen2 (Transformation & Cleaning)
        ↓
Lakehouse - Silver Layer (Curated Tables)
        ↓
Dataflow Gen2 (Joins & Aggregations)
        ↓
Lakehouse - Gold Layer (Final Fact Table)
        ↓
Power BI Dashboard
🗂️ Medallion Architecture

This project follows the Bronze → Silver → Gold design pattern.

🥉 Bronze Layer

Raw CSV & Excel files ingested from ADLS

Stored as Parquet in Lakehouse

🥈 Silver Layer

Data type corrections

Column standardization

Null handling

Schema alignment

Cleaned structured tables

🥇 Gold Layer

Fully joined HR dataset

Employee + Salary + Performance + Attendance + Resignation

Analytical-ready fact table (final_gold)

🛠️ Tech Stack

Azure Data Lake Storage (ADLS Gen2)

Microsoft Fabric Data Pipeline

Dataflow Gen2

Microsoft Fabric Lakehouse

Microsoft Power BI

🔄 Data Engineering Workflow
1️⃣ Data Ingestion

Created ADLS Gen2 storage account

Uploaded HR datasets (CSV & Excel)

Built Fabric Data Pipeline

Used Copy Activity

Converted source files to Parquet

Loaded into Lakehouse Bronze folder

2️⃣ Data Transformation (Silver Layer)

Using Dataflow Gen2:

Converted data types (Integer, Decimal, Date)

Promoted headers for Excel files

Renamed inconsistent columns

Standardized schema across datasets

Loaded cleaned tables into Lakehouse

3️⃣ Data Modeling (Gold Layer)

Using Dataflow Gen2:

Joined all Silver tables on EmployeeID

Applied Left Outer Joins

Expanded nested columns

Created unified HR analytical dataset

Published as final_gold table

📊 Analytics Dashboard

Built in Power BI using the Gold table semantic model.

Dashboard Insights:

Total Employees

Department-wise Salary Distribution

Gender-based Salary Analysis

Attrition by Resignation Reason

Gender vs Resignation Trends

Employee Tenure Analysis

📈 Key Engineering Highlights

✔ Designed scalable Lakehouse architecture
✔ Implemented ELT pattern using Dataflow Gen2
✔ Converted semi-structured data into curated tables
✔ Built end-to-end orchestration pipeline
✔ Implemented Medallion architecture
✔ Delivered analytics-ready Gold dataset

🎯 Business Value Delivered

Improved visibility into attrition drivers

Enabled department-level retention analysis

Identified salary & performance correlation patterns

Created foundation for predictive churn modeling

🚀 Future Enhancements

Implement incremental load

Add Slowly Changing Dimensions (SCD Type 2)

Build churn prediction model using ML

Automate pipeline triggers

Add Row-Level Security in Power BI

👨‍💻 Author

Chaitanya Karthik Tavanati
Data Engineering | Microsoft Fabric | Lakehouse Architecture
