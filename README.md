# Microsoft Fabric Supply Chain Pipeline

End-to-end Bronze-Silver-Gold medallion architecture 
built in Microsoft Fabric using PySpark.

## Pipeline Architecture
Raw CSV → Bronze Layer → Silver Layer → Gold Layer → Power BI

## Dataset
DataCo Smart Supply Chain — 180,519 records, 53 columns

## Layers
- Bronze: Raw data ingestion
- Silver: ERP, Finance, Supply Chain domain tables
- Gold: 5 business-ready aggregation tables
<img width="956" height="493" alt="Screenshot 2026-06-08 124024" src="https://github.com/user-attachments/assets/2e8147d3-4fc4-44db-b53d-83d3ccddd41d" />
