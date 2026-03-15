# Power BI Data Analysis Project: Hospital Data Analysis

## Project Overview
This Power BI project involves the comprehensive healthcare dataset containing over 55,000 records. The primary objective was to transform raw, high-volume data into an interactive dashboard that provides actionable business insights, identifies trends, and supports data-driven decision-making.

![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/d3465cbc35797a2268994cc3692d8ee76c0db9c5/Dashboard.png)

## Tools & Technologies Used
1. Power BI Desktop: Used as the primary environment for report authoring and dashboard creation.
2. Microsoft Excel: As the source data file ("Healthcare Analysis Dataset.xlsx") for initial data review and to provide the raw dataset.
3. Power Query Editor: Utilized for the ETL (Extract, Transform, Load) process to clean and shape the 55,000 records
4. DAX (Data Analysis Expressions): Employed to create complex calculated measures and columns for advanced business logic.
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
   ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/KPIs.png)

Four key performance indicators displaying aggregated metrics: Average Billing ($26K), Average Patient Age (52), Total Patients (56K), and Average Length of Stay (16 days).
It provides at-a-glance overview of dataset scale and averages. High average billing signals potential overcharges or complex cases; businesses can benchmark against industry standards to negotiate lower rates, while hospitals can target LOS reduction programs to cut operational costs by shortening stays, improving bed turnover and revenue per bed.

2. US Hospital Location Map:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Map%20Visual.png)

A geospatial map plotting hospital location across the United States using latitude and longitude data, with bubbles or points sized by patient count or billing.
Useful for Expansion Planning. It identifies regions with high patient density but low hospital coverage, pinpointing where new clinics or satellite facilities would be most profitable.

3. Top 5 Hospitals by Total Billing:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Top%205%20Hospitals.png)

Horizontal bar chart ranking the top 5 hospitals (e.g., Houston Methodist at $521M, Johns Hopkins at $288M) by summed billing amounts.
Highlights top and bottom performers. This allows for focusing resources on underperforming areas or rewarding high-performing segments.

4. Top 10 Doctors by Total Billing:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Top%2010%20Doctors.png)

Horizontal bar chart showing top doctors by total billing associated with their patients.
Reveals physicians driving the most revenue. Hospitals can use this for performance incentives, from a business perspective, it aids in identifying over-prescribers, enabling cost-control measures like protocol standardization to reduce unnecessary tests/medications, lowering overall expenses.

5. Admission Type by Test Results:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Admission%20type%20by%20test%20result.png)

A ribbon chart showing the distribution of admission type by test results. 
It shows correlation between admission urgency and abnormal test outcomes. Businesses can optimize emergency department staffing based on trends, reducing wait times and improving patient satisfaction scores.

6. Total Billing and Average Length of Stay by Medical Condition: 
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Total%20Billing%20by%20LOS.png)

Clustered bar and line chart across conditions like Hypertension, Diabetes, Obesity, Arthritis, Cancer, Asthma and Average length of stay.
Abnormal test outcomes in emergencies demand added diagnostics and care, prolonging average LOS, elevating expenses, and hindering hospital bed efficiency.

7. Billing Trend By Year:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/YoY%20Trend.png)

Area chart tracking billing amounts from 2019 ($190M) to 2024 ($98M), showing fluctuations
Illustrates year-over-year trends, possibly influenced by events like pandemics. Businesses can forecast budgets, identify growth/decline patterns for financial planning, and adjust marketing for elective procedures during low periods to stabilize revenue streams.

8. Gender Distribution by Medical Condition:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Gender%20Distribution%20by%20Disease.png)

Stacked horizontal bars per condition (e.g., Diabetes, Hypertension), segmented by gender (Female pink, Male purple, Non-binary Wine).
Reveals gender disparities (e.g., more females in Hypertension). Pharmaceutical companies can target gender-specific marketing; hospitals can tailor screening programs, improving early detection and reducing treatment costs through preventive care.

9. Billing Amount by Insurance Provider:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Insurance%20Providers.png)

Vertical bar chart ranking providers (Medicare at $707M, UnitedHealth at $426M, Cigna, Aetna).
Highlights dominant payers. Hospitals can negotiate better terms with top providers; insurers analyze spending to detect inefficiencies, enabling premium adjustments or fraud prevention, safeguarding profit margins.

10. Patient Count by Medical Condition and Age Group:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Patient%20Count%20by%20Medical%20Condition%20and%20Age%20Group.png)

Stacked bars per condition, colored by age groups (Children, Middle Age, Senior, Young Adults, Youth).
Shows age-based prevalence (e.g., Senior’s dominant in Arthritis). This informs targeted interventions, like youth-focused obesity prevention, reducing future healthcare burdens and long-term costs for insurers and governments.

11. Average Length of Stay and Billing by Hospitals:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Total%20Billing%20and%20LOS%20by%20Hospital.png)

Two lines (orange for Avg LOS, purple for Avg Billing) across hospitals (e.g., Cleveland Clinic, Mayo Clinic).
Correlates stay duration with costs per hospital. Identifies efficient facilities (low LOS/high billing efficiency), businesses can benchmark for process improvements, potentially cutting costs by 10-20% through best-practice adoption.

12. Medication Count by Medical Condition:
 ![image](https://github.com/vireshkgarg/Hospital-Data-Analytics/blob/352029d1698402b5309af7af4e74b54e51f28a56/Pivot%20%20Chart.png)

Pivot table with rows as conditions (Diabetes, Hypertension, etc.), columns as medications (Aspirin, Ibuprofen, Lipitor, Paracetamol, Penicillin), cells as patient counts, with totals.
Tracks prescription patterns (e.g., Ibuprofen common for Arthritis). Pharmacies/hospitals can optimize inventory to avoid shortages; insurers review for over-prescription, negotiating bulk discounts and reducing expenditure on generics.

## Conclusion
This Healthcare Data Analytics project successfully analyzed over 55,000 patient records to uncover critical insights into billing patterns, patient demographics, hospital performance, and treatment trends. The dashboard highlights that Hypertension is the most prevalent and costly condition, emergency admissions with abnormal test results significantly increase average length of stay, and Medicare bears the highest billing burden.
Key findings demonstrate clear opportunities for cost optimization, reduced hospital stays, and improved resource allocation. The interactive Power BI dashboard provides actionable intelligence for hospitals, insurers, and policymakers to enhance operational efficiency, control healthcare expenditure, and deliver better patient outcomes.

