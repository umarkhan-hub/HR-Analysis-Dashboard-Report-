# 👥 HR Analytics Dashboard (Power BI)

## 🎯 Project Overview

In this analysis, we examine **employee behavior across different departments** to identify the key demographic and compensation drivers behind turnover—specifically pinpointing the **age group**, **salary range**, and **educational background** with the highest drop rate to help HR teams build targeted retention strategies.

## 📊 Dashboard Preview

![HR Analytics Dashboard](images/hr_analytics_dashboard.png)

## 📈 Key Performance Indicators (KPIs)

* **Total Employees:** 1.47K (1,470 employees)
* **Average Monthly Income:** 6.50K
* **Attrition Percentage (Drop Rate):** 16.09% (237 employees left)

## 🔍 Key Insights: Who Has the Highest Drop Rate?

* **Department Behavior:** **Research & Development** recorded the highest drop count (**133 employees**), followed by **Sales** (**92**) and **Human Resources** (**12**).
* **Age Group with Highest Drop Rate:** Employees aged **26–35** account for the largest share of exits (**116 employees**), followed by **18–25** (**44**) and **36–45** (**43**).
* **Salary Range Impact:** Turnover is heavily concentrated in the lowest compensation slab, with **163 employees** leaving in the **Up to 5K** bracket compared to **49** in **5K–10K**, **20** in **10K–15K**, and only **5** in **15K+**.
* **Education Background:** Employees from **Life Sciences (37.55%)** and **Medical (26.58%)** fields make up nearly two-thirds of all exits, followed by **Marketing (14.77%)** and **Technical Degree (13.50%)**.
* **Tenure & Job Role Trends:** Attrition spikes sharply in **Year 1 (59 employees)** and hits **Laboratory Technicians (62)**, **Sales Executives (57)**, and **Research Scientists (47)** hardest across job satisfaction ratings 1–4.

## 📁 Project Structure

```text
HR-Analytics-Dashboard/
├── 📂 data/               # Raw and cleaned HR dataset (CSV/Excel)
├── 🖼️ images/             # Exported Power BI dashboard screenshot
├── 📊 dashboard/          # Power BI project file (.pbix)
└── 📄 README.md           # Project documentation and insights
```

## Tools & Techniques Used

* 📊 **Power BI Desktop:** Interactive KPI cards, Gender & Department slicers, matrix tables, and bar, line, and pie charts.
* 🧹 **Power Query:** Data cleaning and custom conditional grouping for **Age Groups** and **Salary Slabs**.
* 🧮 **DAX Measures:** Custom calculations for total headcount, `Employee_Left`, `Attrition Percentage` (`16.09%`), and `Average Monthly Income`.

## Conclusion & Recommendations

1. **🎯 Target High-Risk Compensation & Age Segments:** Because the highest drop rate occurs among **26–35-year-olds** earning **Up to 5K**, reviewing entry-level pay bands and career progression in **R&D** and **Sales** will have the biggest impact on retention.
2. **🤝 Improve First-Year Onboarding:** With **59 employees** leaving within their first year—especially from **Life Sciences** and **Medical** backgrounds—structured mentorship and early engagement check-ins can reduce early-stage attrition.
