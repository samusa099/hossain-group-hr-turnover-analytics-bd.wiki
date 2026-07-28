# 🧭 Dataset Usage Guide

<p align="center">
  <strong>How, why and where to use the Hossain Group synthetic HR turnover dataset.</strong>
</p>

<p align="center">
  <img alt="Data Type" src="https://img.shields.io/badge/Data-Synthetic%20HR-625BEB">
  <img alt="Records" src="https://img.shields.io/badge/Records-762-0A66C2">
  <img alt="Context" src="https://img.shields.io/badge/Context-Bangladesh-1E8E5A">
  <img alt="License" src="https://img.shields.io/badge/Dataset-CC0--1.0-5C6BC0">
</p>

---

## Why Use This Dataset?

This dataset can be used to practise HR analytics without exposing real employee information.

It is suitable for:

- HR turnover calculations
- Workforce reporting
- Department comparison
- Exit-reason analysis
- Retention planning
- Dashboard development
- Python and pandas practice
- SQL practice
- Kaggle portfolio projects
- Power BI case studies
- Looker Studio visualisation

---

## Start with the Right File

| Goal | Recommended file |
|---|---|
| Employee-level calculations | `data/raw/employee_master.csv` |
| Excel analysis | `excel/Hossain_Group_Employee_Turnover_Calculator.xlsx` |
| Power BI reporting | `powerbi/Hossain_Group_Turnover.pbip` |
| Python and Kaggle | `notebooks/Hossain_Group_Turnover_Analysis.ipynb` |
| Looker Studio | `looker_studio/hossain_group_looker_studio.csv` |
| Field definitions | `data/metadata/data_dictionary.json` |

---

## Recommended Workflow

```mermaid
flowchart TD
    A[Select Dataset File] --> B[Review Data Dictionary]
    B --> C[Validate Dates and Employee IDs]
    C --> D[Calculate Headcount]
    D --> E[Calculate Hires and Exits]
    E --> F[Calculate Turnover]
    F --> G[Compare Departments]
    G --> H[Build Dashboard]
    H --> I[Prepare HR Recommendations]