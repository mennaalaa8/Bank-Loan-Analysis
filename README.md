# Bank-Loan-Analysis
Excel Loan Banking Dashboard analyzing : 999 loan applications across 10 branches, 20 officers, and 5 products using Power Query, Power Pivot (Data Model &amp; DAX), Slicers, and Timelines.
## Project Overview
An interactive business intelligence dashboard built in **Microsoft Excel** to analyze bank loan applications and approval performance across **999 total loan cases**, **10 branches**, **20 loan officers**, and **5 loan products** (`Auto Loan`, `Business Loan`, `Education Loan`, `Home Loan`, and `Personal Loan`).

The project enables stakeholders to track requested versus approved/disbursed loan volumes, monitor case counts, evaluate branch and officer performance, analyze monthly application trends, and filter dynamically by loan product and application date.

---

## Key Metrics & Insights
- **Total Applications:** **999** loan applications (**545 Approved / Disbursed** vs. **454 Not Disbursed**).
- **Requested vs. Approved Volume:** Total requested amount of **$345,132,306** compared to **$38,506,166** in total approved/disbursed loan volume.
- **Branch & Officer Performance:** Breakdown of approved loan volume by branch and top 5 performing loan officers (`EMP19`, `EMP13`, `EMP17`, `EMP15`, `EMP11`).
- **Monthly Trend Analysis:** Interactive line chart tracking monthly application volume over time with product and timeline filtering.

---

## Technical Workflow & Tools
- **Data Cleaning & Transformation:** Prepared and structured fact and dimension tables using **Power Query**.
- **Data Modeling & DAX:** Built a relational model in **Power Pivot** and created dynamic DAX measures for Sales, case counts, amounts, and turnaround/SLA metrics.
- **Interactive Dashboard & Visual Design:** Designed a custom executive dashboard layout in **Excel** featuring KPI summary cards, column/pie/line charts, **Product Name Slicer**, and **Application Date Timeline**.

---

## Repository Contents
- `Bank_Loan_Dashboard.xlsb` — Excel workbook containing the data model, analytics layer, and interactive dashboard.
- `dashboard_preview.png` — Snapshot of the completed Excel dashboard.
- `README.md` — Project documentation and summary.
