==============================
FILE: Home.md
==============================

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/d5450acd-afb7-4e09-837b-60e7b4e616b9"
    alt="Hossain Group HR Turnover Analytics Dashboard"
    width="75%">
</p>

<h1 align="center">Hossain Group HR Turnover Analytics BD</h1>

<p align="center">
  <strong>Bangladesh-focused synthetic HR turnover analytics for learning, reporting and portfolio development.</strong>
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/Status-Portfolio%20Ready-2EA44F">
  <img alt="Release" src="https://img.shields.io/badge/Release-v1.2.0-7B61FF">
  <img alt="Context" src="https://img.shields.io/badge/Context-Bangladesh-1E8E5A">
  <img alt="Records" src="https://img.shields.io/badge/Records-762-0A66C2">
  <img alt="Risk" src="https://img.shields.io/badge/Risk-Critical-D64545">
</p>

<p align="center">
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/security-and-validation.yml">
    <img
      alt="Security and Project Validation"
      src="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/security-and-validation.yml/badge.svg">
  </a>
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/codeql.yml">
    <img
      alt="CodeQL"
      src="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/codeql.yml/badge.svg">
  </a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-PBIP-F2C811?logo=powerbi&logoColor=black">
  <img alt="Excel" src="https://img.shields.io/badge/Excel-Ready-217346?logo=microsoft-excel&logoColor=white">
  <img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-Ready-20BEFF?logo=kaggle&logoColor=white">
</p>

<p align="center">
  <a href="#-project-overview">Overview</a> ·
  <a href="#-project-snapshot">Snapshot</a> ·
  <a href="#-what-you-can-do">Use Cases</a> ·
  <a href="#-analytics-workflow">Workflow</a> ·
  <a href="#-metric-definitions">Metrics</a> ·
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-project-resources">Resources</a>
</p>

---

## ✨ Project Overview

**Hossain Group HR Turnover Analytics BD** is an end-to-end HR analytics portfolio project built around a fictional Bangladesh-based organisation.

The project converts synthetic employee joining, headcount and separation records into management-ready insights through:

- Excel calculations and dashboards
- Power BI Project files and semantic modelling
- Python validation and analysis
- Kaggle-ready notebook workflows
- Looker Studio-ready reporting data

> **Core workflow:** employee records → validation → turnover calculation → risk classification → dashboard reporting → HR action

---

## 📊 Project Snapshot

<div align="center">

<table>
  <tr>
    <td width="25%" align="center">
      <strong>762</strong><br>
      Employee records
    </td>
    <td width="25%" align="center">
      <strong>242</strong><br>
      Hires
    </td>
    <td width="25%" align="center">
      <strong>170</strong><br>
      Exits
    </td>
    <td width="25%" align="center">
      <strong>20.74%</strong><br>
      Annualized turnover
    </td>
  </tr>
</table>

<br>

<table>
  <thead>
    <tr>
      <th align="center">Metric</th>
      <th align="center">Result</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Analysis period</td>
      <td align="center"><strong>01 Jan 2025 – 30 Jun 2026</strong></td>
    </tr>
    <tr>
      <td align="center">Opening headcount</td>
      <td align="center"><strong>520</strong></td>
    </tr>
    <tr>
      <td align="center">Closing headcount</td>
      <td align="center"><strong>592</strong></td>
    </tr>
    <tr>
      <td align="center">Average headcount</td>
      <td align="center"><strong>546.44</strong></td>
    </tr>
    <tr>
      <td align="center">Period turnover</td>
      <td align="center"><strong>31.11%</strong></td>
    </tr>
    <tr>
      <td align="center">Annualized turnover</td>
      <td align="center"><strong>20.74%</strong></td>
    </tr>
    <tr>
      <td align="center">Current risk level</td>
      <td align="center"><strong>Critical</strong></td>
    </tr>
  </tbody>
</table>

</div>

---

## 🎯 What You Can Do

<table>
  <tr>
    <td width="50%" valign="top">

### 👥 HR Analytics

- Calculate opening, closing and average headcount
- Measure monthly and annualized turnover
- Compare departmental turnover exposure
- Analyse exit reasons and workforce movement
- Support retention planning and management reporting

    </td>
    <td width="50%" valign="top">

### 💼 Portfolio Practice

- Build Excel dashboards
- Develop Power BI reports
- Practise Python and pandas
- Publish a Kaggle notebook
- Prepare Looker Studio visuals
- Learn responsible synthetic HR data use

    </td>
  </tr>
</table>

---

## 🧱 Analytics Workflow

```mermaid
flowchart LR
    A[Employee Master Data] --> B[Python Validation]
    B --> C[Turnover Calculation]
    C --> D[Processed HR Metrics]

    D --> E[Excel Dashboard]
    D --> F[Power BI]
    D --> G[Kaggle Notebook]
    D --> H[Looker Studio]

    E --> I[HR Decision Support]
    F --> I
    G --> I
    H --> I
```

---

## 🧮 Metric Definitions

```text
Average Headcount = (Opening Headcount + Closing Headcount) / 2

Period Turnover Rate = Employees Exited / Average Headcount

Annualized Turnover Rate =
Period Turnover Rate × 12 / Number of Months
```

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Annualized turnover</th>
      <th align="center">Risk level</th>
      <th align="center">Suggested response</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Below 5%</td>
      <td align="center">Low</td>
      <td align="center">Maintain current practices</td>
    </tr>
    <tr>
      <td align="center">5% to below 10%</td>
      <td align="center">Moderate</td>
      <td align="center">Monitor trends and conduct stay interviews</td>
    </tr>
    <tr>
      <td align="center">10% to below 15%</td>
      <td align="center">High</td>
      <td align="center">Investigate manager, pay and career factors</td>
    </tr>
    <tr>
      <td align="center">15% to below 20%</td>
      <td align="center">Very High</td>
      <td align="center">Begin a focused retention plan</td>
    </tr>
    <tr>
      <td align="center">20% or above</td>
      <td align="center">Critical</td>
      <td align="center">Escalate for executive review</td>
    </tr>
  </tbody>
</table>

</div>

---

## 🚀 Quick Start

```bash
git clone https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd.git

cd hossain-group-hr-turnover-analytics-bd

python -m pip install -r requirements.txt

python scripts/validate_project.py

python scripts/generate_powerbi_project.py
```

### Start with the Right File

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Goal</th>
      <th align="center">Recommended file</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Employee-level calculations</td>
      <td align="center"><code>data/raw/employee_master.csv</code></td>
    </tr>
    <tr>
      <td align="center">Excel analysis</td>
      <td align="center"><code>excel/Hossain_Group_Employee_Turnover_Calculator.xlsx</code></td>
    </tr>
    <tr>
      <td align="center">Power BI reporting</td>
      <td align="center"><code>powerbi/Hossain_Group_Turnover.pbip</code></td>
    </tr>
    <tr>
      <td align="center">Python and Kaggle</td>
      <td align="center"><code>notebooks/Hossain_Group_Turnover_Analysis.ipynb</code></td>
    </tr>
    <tr>
      <td align="center">Looker Studio</td>
      <td align="center"><code>looker_studio/hossain_group_looker_studio.csv</code></td>
    </tr>
  </tbody>
</table>

</div>

---

## 🔗 Project Resources

<div align="center">

<table>
  <thead>
    <tr>
      <th align="center">Resource</th>
      <th align="center">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd">
          Main Repository
        </a>
      </td>
      <td align="center">Source code and project files</td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme">
          README
        </a>
      </td>
      <td align="center">Full project overview</td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md">
          Dataset Usage Guide
        </a>
      </td>
      <td align="center">Detailed usage, formulas and workflows</td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md">
          Data Provenance
        </a>
      </td>
      <td align="center">Sources, methodology and citation</td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md">
          Code of Conduct
        </a>
      </td>
      <td align="center">Community participation standards</td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md">
          Security Policy
        </a>
      </td>
      <td align="center">Vulnerability and HR-data guidance</td>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0">
          Release Notes v1.2.0
        </a>
      </td>
      <td align="center">Security and Power BI release details</td>
    </tr>
  </tbody>
</table>

</div>

---

## 🛡️ Data Ethics

**Hossain Group** is used as a fictional project company.

All employee records and workforce metrics are synthetic. No real employee, confidential company or personally identifiable information is included.

The dataset must not be represented as authentic organisational HR data.

---

## 📚 Citation

> Musa. (2026). *Hossain Group HR Turnover Analytics BD* (Version 1.2.0) [Synthetic dataset and analytics project]. GitHub.

For machine-readable citation metadata, see [`CITATION.cff`](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CITATION.cff).

---

## 👤 Author

<p align="center">
  <strong>Musa</strong><br>
  Human Resources Professional and HR Analytics Practitioner from Bangladesh
</p>

---

<p align="center">
  <img alt="Code License" src="https://img.shields.io/badge/Code-MIT-lightgrey">
  <img alt="Dataset License" src="https://img.shields.io/badge/Dataset-CC0--1.0-5C6BC0">
  <img alt="Data Ethics" src="https://img.shields.io/badge/Data-Ethically%20Synthetic-625BEB">
</p>


==============================
FILE: _Sidebar.md
==============================

<h2 align="center">🧭 Wiki Navigation</h2>

<p align="center">
  <a href="Home">Home</a> ·
  <a href="Project-Overview">Project Overview</a> ·
  <a href="Dataset-Usage-Guide">Dataset Usage Guide</a> ·
  <a href="Data-Provenance">Data Provenance</a>
</p>

<p align="center">
  <a href="Analytics-Workflow">Analytics Workflow</a> ·
  <a href="Metric-Definitions">Metric Definitions</a> ·
  <a href="Quick-Start">Quick Start</a> ·
  <a href="Project-Resources">Project Resources</a>
</p>

---

<h2 align="center">🔗 Repository Resources</h2>

<p align="center">
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd">
    Main Repository
  </a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme">
    README
  </a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md">
    Dataset Usage Guide
  </a>
</p>

<p align="center">
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md">
    Data Provenance
  </a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md">
    Code of Conduct
  </a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md">
    Security Policy
  </a>
</p>

<p align="center">
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/LICENSE">
    License
  </a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0">
    Release Notes v1.2.0
  </a>
</p>

---

<h2 align="center">📌 Project Status</h2>

<p align="center">
  <img alt="Release" src="https://img.shields.io/badge/Release-v1.2.0-7B61FF">
  <img alt="Records" src="https://img.shields.io/badge/Records-762-0A66C2">
  <img alt="Risk" src="https://img.shields.io/badge/Risk-Critical-D64545">
</p>


==============================
FILE: _Footer.md
==============================

---

<p align="center">
  <strong>Hossain Group HR Turnover Analytics BD</strong><br>
  Synthetic Bangladesh-focused HR analytics by <strong>Musa</strong>
</p>

<p align="center">
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd">
    Repository
  </a>
  ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme">
    README
  </a>
  ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md">
    Security
  </a>
  ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/LICENSE">
    License
  </a>
</p>