# HR-Analytics-Employee-Attrition
# HR Analytics: Employee Attrition & Churn Analysis

## Project Overview
This project analyzes an HR workforce dataset of **1,470 unique employees** (1,480 records) to uncover why employees leave and how HR leadership can improve retention. Using **SQL** for data querying and **Microsoft Power BI** for interactive visualization, the analysis highlights high-risk age groups, salary bands, overtime burnout, and early-tenure drop-offs.

## Tools & Skills Used
* **Microsoft Power BI:** Interactive dashboard design, KPI cards, slicers, and DAX measures (`Attrition Rate %`, `Attrition Count`).
* **SQL:** Data aggregation and segmentation using `SELECT`, `CASE WHEN`, `GROUP BY`, `HAVING`, and `ROUND`.
* **Microsoft Excel:** Initial data inspection, duplicate verification, and salary slab validation.
* **Executive Reporting:** 1-page Team Summary Brief translating data patterns into practical HR actions.

## Dashboard Preview
![HR Analytics Power BI Dashboard](dashboard_preview.png)

*(Note: Full `.pbix` report, SQL script `hr_attrition_analysis.sql`, raw dataset `.csv`, and 1-page PDF brief `HR_Analytics_Attrition_Report.pdf` are included in this repository.)*

## Key Workforce Snapshot
* **Total Unique Employees:** 1,470 (60.0% Male, 40.0% Female)
* **Overall Attrition Rate:** **16.12%** (237 exits vs. 1,233 retained)
* **Most Affected Age Group:** **Ages 26–35** account for **48.9% of all exits** (116 out of 237)
* **Most Affected Salary Band:** **Upto 5k** accounts for **68.8% of all exits** (163 employees)
* **Department Churn:** R&D (133 exits / 13.8%), Sales (92 exits / 20.6%), HR (12 exits / 19.0%)
* **Overtime & Tenure:** Overtime staff churn at **30.5%** (vs. 10.4% non-overtime); **43.9% of exits** occur within **0–2 years** at the company.

## Top 3 Churn Problems & Solutions

| # | Problem | Why It Matters | Simple Solution |
| :--- | :--- | :--- | :--- |
| **1** | **High Churn in Low-Pay Roles** | **68.8% of exits (163 staff)** earn **$5,000 or less**, with heavy turnover among Sales Reps (39.8%) and Lab Technicians (23.9%). | Benchmark entry-level pay against market rates and introduce clear 12-month pay hikes and promotion paths. |
| **2** | **Overtime & Sales Burnout** | Employees working **Overtime** leave at nearly **3x the rate** of others (**30.5% vs. 10.4%**), and Sales has the highest department churn (**20.6%**). | Limit consecutive overtime weeks, balance team workloads, and offer travel perks or comp-off for Sales staff. |
| **3** | **Early Drop-Off (0–2 Years)** | **43.9% of all departures (104 staff)** happen within the **first 2 years**, pointing to weak early support and role mismatch. | Start a structured **90-day onboarding buddy program** and hold mandatory 6-month manager check-ins. |

## Repository Contents
* `HR_Analytics_Dashboard.pbix` — Interactive Power BI dashboard
* `HR_Analytics_Attrition_Report.pdf` — 1-page executive summary brief
* `hr_attrition_analysis.sql` — SQL queries used for workforce segmentation and churn metrics
* `HR_Analytics.csv` — Raw HR dataset
* `dashboard_preview.png` — Screenshot of the Power BI dashboard

## Contact
**Manthri Nishanth**  
Email: manthrinishanth28@gmail.com  
GitHub: [https://github.com](https://github.com)  
Location: Hyderabad, Telangana, India
