# Hossain Group HR Turnover Analytics BD

> A Bangladesh-focused HR analytics project for calculating, monitoring, and visualizing employee turnover using Excel, Power BI, Python, Kaggle, GitHub, and Looker Studio.

---

## Project Overview

**Repository:** `samusa099/hossain-group-hr-turnover-analytics-bd`  
**Project Name:** Hossain Group HR Turnover Analytics BD  
**Primary User Role:** HR Business Executive  
**Country Context:** Bangladesh  
**Data Type:** Synthetic / Demo HR Data  
**Primary Objective:** Convert employee joining and exit records into actionable workforce-retention insights.

This project helps HR teams:

- calculate employee turnover accurately;
- identify high-risk departments;
- compare monthly headcount movement;
- review employee exit reasons;
- support retention planning;
- prepare management dashboards;
- use the same project across Excel, Power BI, Kaggle, GitHub, and Looker Studio.

---

## Business Problem

Hossain Group requires a consistent employee-turnover monitoring system. The HR Business Executive needs to answer:

1. What is the employee turnover rate for the selected period?
2. What is the annualized turnover rate?
3. Which departments have the highest turnover?
4. What are the most common exit reasons?
5. How is turnover changing month by month?
6. Which departments require immediate HR intervention?
7. What retention actions should management prioritize?

---

## Key Features

### Excel Turnover Calculator

- Employee master data
- Date-range selection
- Department, location, and employment-type filters
- Opening, closing, and average headcount
- Total hires and exits
- Period and annualized turnover rate
- Automatic risk classification
- Monthly turnover trend
- Department-wise turnover analysis
- Exit-reason summary
- Management dashboard

### Power BI Project

- Source-control-friendly `.pbip` project
- Semantic model
- Power Query M scripts
- KPI measures
- Monthly turnover visualization
- Department turnover visualization
- Exit-reason analysis
- Department risk summary
- Monthly detail report

### Python Automation

- Reads employee master data
- Recalculates turnover metrics
- Updates processed CSV files
- Rebuilds Power BI data paths
- Validates the project structure

### Kaggle and Looker Studio

- Kaggle-ready notebook and metadata
- Processed CSV outputs
- Data dictionary
- Looker Studio-ready flat CSV

---

## Project Structure

```text
hossain-group-hr-turnover-analytics-bd/
├── data/
│   ├── raw/
│   │   └── employee_master.csv
│   ├── processed/
│   │   ├── company_monthly_turnover.csv
│   │   ├── department_monthly_turnover.csv
│   │   ├── department_turnover_summary.csv
│   │   ├── exit_reason_summary.csv
│   │   └── dashboard_kpis.csv
│   └── metadata/
│       └── data_dictionary.json
├── excel/
│   └── Hossain_Group_Employee_Turnover_Calculator.xlsx
├── notebooks/
│   └── Hossain_Group_Turnover_Analysis.ipynb
├── scripts/
│   ├── generate_powerbi_project.py
│   ├── validate_project.py
│   ├── run_project.bat
│   └── run_project.ps1
├── powerbi/
│   ├── Hossain_Group_Turnover.pbip
│   ├── Hossain_Group_Turnover.Report/
│   └── Hossain_Group_Turnover.SemanticModel/
├── looker_studio/
│   ├── hossain_group_looker_studio.csv
│   └── LOOKER_STUDIO_SETUP.md
├── docs/
│   ├── PROJECT_DESCRIPTION.md
│   ├── METRIC_DEFINITIONS.md
│   ├── POWER_BI_SETUP.md
│   └── VALIDATION_REPORT.md
├── dataset-metadata.json
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

---

## Dataset Description

The dataset contains synthetic employee records created for learning, portfolio, and dashboard practice.

| Field | Description |
|---|---|
| `Employee_ID` | Unique employee identifier |
| `Employee_Name` | Synthetic employee name |
| `Gender` | Employee gender |
| `Department` | Organizational department |
| `Designation` | Employee job title |
| `Location` | Work location in Bangladesh |
| `Employment_Type` | Permanent, Contract, or Probation |
| `Join_Date` | Employee joining date |
| `Exit_Date` | Employee separation date |
| `Exit_Reason` | Primary reason for leaving |
| `Status` | Active or Exited |

### Departments

- Production
- Sales & Marketing
- Human Resources
- Finance & Accounts
- Supply Chain
- Information Technology
- Quality Assurance
- Administration

### Locations

- Dhaka Head Office
- Gazipur Plant
- Narayanganj Plant
- Chattogram Office

---

## Core HR Metrics

### Average Headcount

```text
Average Headcount =
(Opening Headcount + Closing Headcount) / 2
```

### Period Turnover Rate

```text
Turnover Rate =
Total Employees Exited / Average Headcount
```

### Annualized Turnover Rate

```text
Annualized Turnover =
Period Turnover Rate × 12 / Number of Months
```

### Monthly Turnover Rate

```text
Monthly Turnover Rate =
Monthly Exits / Monthly Average Headcount
```

---

## Turnover Risk Classification

| Annualized Turnover Rate | Risk Level | HR Interpretation |
|---:|---|---|
| Below 5% | Low Risk | Healthy retention pattern |
| 5% to below 10% | Moderate Risk | Monitor employee movement |
| 10% to below 15% | High Risk | Investigate root causes |
| 15% to below 20% | Very High Risk | Immediate HR action required |
| 20% or above | Critical Risk | Executive intervention required |

---

## Excel User Guide

1. Open `excel/Hossain_Group_Employee_Turnover_Calculator.xlsx`.
2. Add or replace records in `Employee_Data`.
3. Open `Turnover_Calculator`.
4. Select the date range, department, location, and employment type.
5. Review opening headcount, closing headcount, average headcount, hires, exits, turnover rate, annualized turnover, and risk level.
6. Open `Dashboard` for management visuals.

---

## Power BI User Guide

### Requirements

- Windows
- Power BI Desktop
- Python 3

### Run the Project

```bat
scripts\run_project.bat
```

Or:

```powershell
.\scripts\run_project.ps1
```

The script will:

1. read `employee_master.csv`;
2. recalculate turnover metrics;
3. update processed CSV files;
4. rebuild the semantic model;
5. update local file paths;
6. open the Power BI project.

Open:

```text
powerbi/Hossain_Group_Turnover.pbip
```

Then select **Refresh** in Power BI Desktop.

To create a `.pbix` file:

```text
File → Save As → Power BI Desktop File (.pbix)
```

---

## Power BI Report Pages

### Executive Overview

- Active Employees
- Total Exits
- Period Turnover Rate
- Annualized Turnover Rate
- Monthly Turnover Trend
- Turnover by Department
- Exit Reasons
- Department Risk Summary

### Monthly Detail

- Opening Headcount
- Hires
- Exits
- Closing Headcount
- Average Headcount
- Turnover Rate
- Risk Level

---

## Kaggle Guide

### Suggested Dataset Title

```text
Hossain Group Employee Turnover Analytics BD
```

### Suggested Subtitle

```text
Synthetic Bangladesh HR data with Excel, Python and Power BI-ready turnover analysis
```

### Suggested Tags

```text
Human Resources
Employee Turnover
HR Analytics
Bangladesh
Excel
Power BI
Python
Workforce Analytics
Employee Retention
Synthetic Data
```

Use the notebook:

```text
notebooks/Hossain_Group_Turnover_Analysis.ipynb
```

---

## Looker Studio Guide

Upload:

```text
looker_studio/hossain_group_looker_studio.csv
```

Recommended visuals:

- Scorecard: Total Exits
- Scorecard: Total Hires
- Time Series: Turnover Rate by Month
- Bar Chart: Turnover Rate by Department
- Table: Department Risk Summary
- Filters: Department, Year, and Risk Level

---

## HR Interpretation Framework

Turnover should be reviewed together with:

- department size;
- hiring growth;
- employment type;
- contract completion;
- exit reasons;
- manager-level patterns;
- compensation;
- promotion opportunities;
- employee engagement;
- workload;
- location;
- seasonal workforce demand.

A high turnover rate is a signal for investigation, not automatic proof of poor HR performance.

---

## Recommended HR Actions

### Low Risk

- Maintain engagement initiatives
- Continue manager communication
- Monitor employee sentiment

### Moderate Risk

- Conduct stay interviews
- Review recent exits
- Monitor department trends

### High Risk

- Conduct root-cause analysis
- Review management practices
- Compare compensation and promotion opportunities

### Very High Risk

- Create a department retention plan
- Involve senior management
- Review manpower planning

### Critical Risk

- Start executive review
- Prioritize immediate retention action
- Identify major policy, leadership, or compensation gaps
- Track corrective actions regularly

---

## Exit Reason Analysis

Common exit reasons include:

- Better Opportunity
- Compensation & Benefits
- Career Growth
- Supervisor / Management
- Work-Life Balance
- Relocation
- Performance
- End of Contract
- Personal / Family
- Retirement

---

## Validation

Run:

```bash
python scripts/validate_project.py
```

Expected result:

```text
PASS: required files, JSON syntax, and CSV structure validated.
```

---

## GitHub Setup

Repository:

```text
https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd
```

Initial push:

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit: Hossain Group HR turnover analytics BD"
git remote add origin https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd.git
git push -u origin main
```

Future updates:

```bash
git add .
git commit -m "Update turnover analysis project"
git push
```

---

## Suggested GitHub Topics

```text
hr-analytics
employee-turnover
bangladesh
power-bi
excel-dashboard
python
workforce-analytics
employee-retention
kaggle-dataset
human-resources
```

---

## Portfolio Description

### Short Version

A Bangladesh-focused HR turnover analytics project for Hossain Group using Excel, Power BI, Python, Kaggle, and Looker Studio.

### Professional Version

Hossain Group HR Turnover Analytics BD is an end-to-end workforce analytics project developed for an HR Business Executive. It combines synthetic employee data, formula-driven Excel calculations, Power BI reporting, Python automation, exit-reason analysis, department risk monitoring, and cross-platform reporting support.

---

## Data Privacy

When using real HR data:

- remove unnecessary personal identifiers;
- restrict access;
- follow company data-protection policies;
- avoid publishing confidential employee data;
- anonymize employee names;
- separate private employee master data from public analytics outputs.

---

## Future Development

- Voluntary vs involuntary turnover
- Regrettable turnover
- New-hire turnover
- Tenure-band analysis
- Gender diversity analysis
- Manager-level turnover
- Attrition prediction
- Retention-cost estimation
- Recruitment replacement cost
- Employee engagement integration
- Absenteeism correlation
- Payroll and compensation analysis

---

## License

Project code: MIT License  
Synthetic data: CC0-1.0

---

## Author

**Musa**  
Human Resource Professional  
HR Analytics | Excel | Power BI | Python | Workforce Reporting

---

## Disclaimer

This project is created for education, portfolio development, Kaggle, GitHub, and HR analytics practice. The employee records are synthetic and do not represent real people or confidential organizational data.
