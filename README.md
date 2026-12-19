::: {align="center"}
# Accenture -- Workforce Intelligence Dashboard

### End-to-end HR analytics and workforce insights built with Microsoft Power BI

A multi-page dashboard exploring workforce composition, employee
attrition, performance, recruitment, and compensation through
interactive analytics.

[![Power
BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://www.microsoft.com/power-platform/products/power-bi)
[![Analytics](https://img.shields.io/badge/Focus-HR%20%26%20People%20Analytics-6C4CE3)](#)
[![Project](https://img.shields.io/badge/Type-Portfolio%20Project-253858)](#)
:::

------------------------------------------------------------------------

## 🎥 Project Walkthrough

**Watch the video walkthrough:**\
[▶ View the Workforce Intelligence Dashboard -- Project
Explanation](https://drive.google.com/file/d/1QyJF3F_8j__wg25AufPNl7Ee6wuDtXt8/view?usp=sharing)

The video explains the project, its report pages, and the insights
available through the dashboard.

------------------------------------------------------------------------

## 📌 Project Overview

The **Workforce Intelligence Dashboard** is an interactive Power BI
project designed to bring multiple areas of HR analytics into one
reporting experience. It provides an overview of the workforce and
dedicated analysis pages for attrition, employee performance and
development, recruitment, and compensation.

The report is organized into five pages, with shared slicers and page
navigation to make it easier to explore the data by relevant workforce
dimensions.

> **Note:** This is an independent portfolio project created for
> learning and demonstration purposes. It is not an official Accenture
> product or an official company report, and the dashboard should not be
> interpreted as reporting Accenture's actual workforce data.

## 🎯 Project Objectives

-   Understand the overall workforce structure across departments,
    locations, gender, and job levels.
-   Examine employee attrition records and the reasons recorded for
    leaving.
-   Evaluate performance ratings, promotions, and training completion.
-   Track recruitment stages and compare recruitment sources.
-   Analyze compensation components across departments and job levels.
-   Build an interactive, multi-page report that supports filtering and
    exploration.

## 📊 Dashboard Pages

### 1. Executive Overview

A high-level snapshot of the organization and its workforce.

**Key metrics and visuals include:** - Total employees, active
employees, active employee percentage, and attrition records. - Employee
distribution by department and location. - Workforce composition by
gender. - Employee distribution across job levels.

![Executive Overview Dashboard](assets/workforce_intelligence.png)

### 2. Attrition & Retention

Explores employee attrition records and the reasons associated with
employee exits.

**Key metrics and visuals include:** - Attrition records, active
employees, inactive employees, and number of recorded attrition
reasons. - Active workforce percentage. - Department-wise breakdown of
attrition reasons. - Distribution of recorded attrition reasons.

![Attrition and Retention
Dashboard](assets/attrition_and_retention_analysis.png)

### 3. Performance & Development

Focuses on employee performance, promotion records, and training
completion.

**Key metrics and visuals include:** - Average performance rating. -
High-performer assessments. - Promotion records. - Training completion
percentage. - Performance rating distribution. - Training completion
compared with performance by department. - Promotion status by job
level. - Completed training by department.

![Performance and Development
Dashboard](assets/performance_and_development.png)

### 4. Recruitment & Hiring

Provides an overview of the recruitment pipeline, hiring outcomes, and
recruitment sources.

**Key metrics and visuals include:** - Total candidates, joined
candidates, interviewed candidates, and offered candidates. - Candidate
progression across recruitment stages. - Candidate distribution by
recruitment source. - Recruitment activity over time. - Department-wise
recruitment breakdown.

![Recruitment and Hiring Dashboard](assets/recruitment_and_hiring.png)

### 5. Compensation & Rewards

Examines employee compensation and its components across departments and
job levels.

**Key metrics and visuals include:** - Total compensation. - Average
base salary. - Average bonus. - Average variable pay. - Employee base
salary distribution. - Average compensation components by department. -
Salary versus performance by job level. - Total compensation by
department and job level.

![Compensation and Rewards
Dashboard](assets/compensation_and_rewards.png)

## 🧰 Tools & Techniques

  Area                   Used in the project
  ---------------------- --------------------------------------------------
  BI and visualization   Microsoft Power BI
  Data preparation       Power Query
  Data modeling          Fact and dimension tables with relationships
  Calculations           DAX measures and KPI calculations
  Report design          Multi-page layout, KPI cards, charts, and tables
  Interactivity          Slicers, cross-filtering, and page navigation
  Visual design          Dark navy theme with violet and teal accents

## 🗂️ Dataset & Data Model

The project uses a set of CSV files organized into dimension and fact
tables.

**Dimension tables** - `DimEmployee` - `DimDepartment` - `DimLocation` -
`DimJobLevel` - `DimDate`

**Fact tables** - `FactWorkforce` - `FactAttrition` -
`FactCompensation` - `FactTraining` - `FactRecruitment` -
`FactPerformance`

The model separates descriptive workforce information from the different
HR activity datasets. This structure supports analysis across multiple
HR domains while keeping the report organized.

## 📁 Repository Structure

The project folder is organized as follows:

``` text
Workforce-Intelligence/
│
├── README.md
├── AccentureIndia_Dashboard.pbix
│
├── assets/
│   ├── workforce_intelligence.png
│   ├── attrition_and_retention_analysis.png
│   ├── performance_and_development.png
│   ├── recruitment_and_hiring.png
│   └── compensation_and_rewards.png
│
└── Dataset/
    ├── DimEmployee.csv
    ├── DimDepartment.csv
    ├── DimLocation.csv
    ├── DimJobLevel.csv
    ├── DimDate.csv
    ├── FactWorkforce.csv
    ├── FactAttrition.csv
    ├── FactCompensation.csv
    ├── FactTraining.csv
    ├── FactRecruitment.csv
    └── FactPerformance.csv
```

## 🚀 How to Explore the Project

1.  Clone or download this repository.
2.  Open the `.pbix` file using **Microsoft Power BI Desktop**.
3.  If Power BI prompts for missing data sources, update the file paths
    to the CSV files inside the `Dataset/` folder.
4.  Refresh the data if required.
5.  Use the page navigator to move between the five report pages.
6.  Explore the report using the slicers and interactive visuals.

## 💡 Key Takeaways

This project demonstrates how multiple HR datasets can be brought
together into a single analytical report. Instead of looking at
workforce metrics in isolation, users can explore how workforce
composition, attrition, recruitment, performance, training, and
compensation fit into a broader workforce picture.

It also demonstrates practical Power BI skills in data preparation, data
modeling, DAX-based reporting, visual selection, report navigation, and
dashboard design.

## 👤 Author

**Aadil Shaikh**\
Computer Applications & Information Technology Student \| Aspiring AI/ML
& Data Professional

-   GitHub: [@aadil1703](https://github.com/aadil1703)

------------------------------------------------------------------------

::: {align="center"}
**If you found this project useful, consider giving the repository a
⭐**
:::
