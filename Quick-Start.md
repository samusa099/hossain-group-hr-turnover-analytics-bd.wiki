# 🚀 Quick Start

<p align="center">
  <strong>Clone, validate and open the Hossain Group HR turnover analytics project.</strong>
</p>

---

## 1. Clone the Repository

```bash
git clone https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd.git
cd hossain-group-hr-turnover-analytics-bd
```

---

## 2. Install Python Requirements

```bash
python -m pip install -r requirements.txt
```

---

## 3. Validate the Project

```bash
python scripts/validate_project.py
```

### Expected Result

```text
PASS: required files, JSON syntax, and CSV structure validated.
```

---

## 4. Generate the Power BI Project

```bash
python scripts/generate_powerbi_project.py
```

### Windows Launcher

```bat
scripts\run_project.bat
```

After Power BI Desktop opens:

1. Select **Refresh**
2. Confirm the visuals and measures
3. Select **File → Save As**
4. Save a local `.pbix` copy when required

---

## 5. Open the Excel Calculator

```text
excel/Hossain_Group_Employee_Turnover_Calculator.xlsx
```

Use this file for:

- Opening and closing headcount
- Average headcount
- Hire and exit calculations
- Period and annualized turnover
- Department filtering
- Dashboard reporting

---

## 6. Open the Python Notebook

```text
notebooks/Hossain_Group_Turnover_Analysis.ipynb
```

Use the notebook for:

- Data validation
- Turnover calculations
- Department analysis
- Exit-reason analysis
- Monthly trends
- Kaggle publication

---

## 7. Use the Looker Studio Dataset

```text
looker_studio/hossain_group_looker_studio.csv
```

Upload this file to Looker Studio to create:

- KPI scorecards
- Department filters
- Monthly turnover charts
- Exit-reason visuals
- Workforce reporting dashboards

---

## Recommended Starting Files

| Objective | Start here |
|---|---|
| Review the project | `README.md` |
| Understand dataset usage | `DATASET_USAGE_GUIDE.md` |
| Review source and methodology | `DATA_PROVENANCE.md` |
| Analyse employee-level data | `data/raw/employee_master.csv` |
| Use Excel | `excel/Hossain_Group_Employee_Turnover_Calculator.xlsx` |
| Use Power BI | `powerbi/Hossain_Group_Turnover.pbip` |
| Use Python or Kaggle | `notebooks/Hossain_Group_Turnover_Analysis.ipynb` |
| Use Looker Studio | `looker_studio/hossain_group_looker_studio.csv` |

---

## Complete Setup Sequence

```bash
git clone https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd.git
cd hossain-group-hr-turnover-analytics-bd
python -m pip install -r requirements.txt
python scripts/validate_project.py
python scripts/generate_powerbi_project.py
```

---

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Project-Overview">Project Overview</a> ·
  <a href="Analytics-Workflow">Analytics Workflow</a> ·
  <a href="Project-Resources">Project Resources</a>
</p>