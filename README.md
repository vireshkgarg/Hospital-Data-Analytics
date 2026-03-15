# Power BI Data Analysis Project: Hospital Data Analysis

## Project Overview
This Power BI project involves the comprehensive healthcare dataset containing over 55,000 records. The primary objective was to transform raw, high-volume data into an interactive dashboard that provides actionable business insights, identifies trends, and supports data-driven decision-making.
## Tools & Technologies Used
Power BI Desktop: Used as the primary environment for report authoring and dashboard creation.
Microsoft Excel: As the source data file ("Healthcare Analysis Dataset.xlsx") for initial data review and to provide the raw dataset.
Power Query Editor: Utilized for the ETL (Extract, Transform, Load) process to clean and shape the 55,000 records
DAX (Data Analysis Expressions): Employed to create complex calculated measures and columns for advanced business logic.
## Project Workflow
1.	Data Connection & ETL: Connected to the data source and used Power Query to handle missing values, format data types, and remove duplicates to ensure a "single source of truth."
2.	Data Modeling: Designed a Star Schema (or Snowflake) to optimize performance for large-scale record analysis.
3.	DAX Measures:
•	Average Billing = AVERAGE(Data[Billing Amount])
•	Average Age = AVERAGE(Data[Age])
•	Count of Patients = COUNT(Data[Patient ID])
•	Average LOS = AVERAGE(Data[Length of Stay])
## Visualizations & Interpretation
1. KPI Cards:







