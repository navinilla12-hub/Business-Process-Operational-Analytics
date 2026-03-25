# Business Process & Operational Analytics Dashboard

## Project Overview
This project demonstrates the end-to-end analysis of hospital operational data to identify bottlenecks, track key performance indicators (KPIs), and support data-driven process improvements. Using a **synthetic healthcare admissions dataset**, we performed data cleaning, exploratory analysis, and created interactive visualizations using **Power BI**.

## Dataset
- Source: [Hugging Face Synthetic Healthcare Admissions Dataset](https://huggingface.co/datasets/syncora/synthetic-healthcare-admissions)
- Features include:
  - Patient demographics (Age, Gender, etc.)
  - Admission Type and Department
  - Medical Condition Codes
  - Billing Amount
  - Admission and Discharge Dates

## Key Analyses
- **Billing Amount Distribution** – Understand cost patterns across admissions
- **Hospital Admissions by Type** – Identify most frequent admission types
- **Average Billing by Medical Condition** – Detect high-cost conditions and inefficiencies
- **Trend Analysis by Department** – Highlight operational bottlenecks

## Tools & Technologies
- Python (Pandas, NumPy, Matplotlib, Seaborn) – Data cleaning and analysis
- Power BI Online – Interactive dashboards and visualization
- Excel (optional) – Data preprocessing

## Steps to Reproduce
1. Download `cleaned_healthcare_admissions.csv` from the repository
2. Upload CSV to [Power BI Service](https://app.powerbi.com/)
3. Create a report using the following visualizations:
   - Clustered Column Chart: Billing Amount Distribution
   - Pie Chart: Admissions by Type
   - Bar Chart: Average Billing by Medical Condition
4. Add filters and slicers for Admission Date and Department
5. Save and share the report or export to PDF

## Outcome
- Identified bottlenecks in high-cost admission types and medical conditions
- Built dashboards to provide insights for **process improvement**
- Delivered actionable metrics for hospital administrators

## Future Improvements
- Integrate real-time admissions data streams
- Add predictive analytics to forecast high-risk patients or high-cost conditions
- Automate data refresh and dashboard updates for continuous monitoring
