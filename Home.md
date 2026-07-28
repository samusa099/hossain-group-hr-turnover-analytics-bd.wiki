<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown">&lt;!-- ====================================================== --&gt;
&lt;!-- Home.md --&gt;
&lt;!-- ====================================================== --&gt;

&lt;p align="center"&gt;
  &lt;img
    src="https://github.com/user-attachments/assets/d5450acd-afb7-4e09-837b-60e7b4e616b9"
    alt="Hossain Group HR Turnover Analytics Dashboard"
    width="75%"&gt;
&lt;/p&gt;

&lt;h1 align="center"&gt;Hossain Group HR Turnover Analytics BD&lt;/h1&gt;

&lt;p align="center"&gt;
  &lt;strong&gt;Bangladesh-focused synthetic HR turnover analytics for learning, reporting and portfolio development.&lt;/strong&gt;
&lt;/p&gt;

&lt;p align="center"&gt;
  &lt;img alt="Status" src="https://img.shields.io/badge/Status-Portfolio%20Ready-2EA44F"&gt;
  &lt;img alt="Release" src="https://img.shields.io/badge/Release-v1.2.0-7B61FF"&gt;
  &lt;img alt="Context" src="https://img.shields.io/badge/Context-Bangladesh-1E8E5A"&gt;
  &lt;img alt="Records" src="https://img.shields.io/badge/Records-762-0A66C2"&gt;
  &lt;img alt="Risk" src="https://img.shields.io/badge/Risk-Critical-D64545"&gt;
&lt;/p&gt;

&lt;p align="center"&gt;
  &lt;a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/security-and-validation.yml"&gt;
    &lt;img
      alt="Security and Project Validation"
      src="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/security-and-validation.yml/badge.svg"&gt;
  &lt;/a&gt;
  &lt;a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/codeql.yml"&gt;
    &lt;img
      alt="CodeQL"
      src="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/actions/workflows/codeql.yml/badge.svg"&gt;
  &lt;/a&gt;
  &lt;img alt="Python" src="https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&amp;logoColor=white"&gt;
  &lt;img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-PBIP-F2C811?logo=powerbi&amp;logoColor=black"&gt;
  &lt;img alt="Excel" src="https://img.shields.io/badge/Excel-Ready-217346?logo=microsoft-excel&amp;logoColor=white"&gt;
  &lt;img alt="Kaggle" src="https://img.shields.io/badge/Kaggle-Ready-20BEFF?logo=kaggle&amp;logoColor=white"&gt;
&lt;/p&gt;

&lt;p align="center"&gt;
  &lt;a href="#-project-overview"&gt;Overview&lt;/a&gt; ·
  &lt;a href="#-project-snapshot"&gt;Snapshot&lt;/a&gt; ·
  &lt;a href="#-what-you-can-do"&gt;Use Cases&lt;/a&gt; ·
  &lt;a href="#-analytics-workflow"&gt;Workflow&lt;/a&gt; ·
  &lt;a href="#-quick-start"&gt;Quick Start&lt;/a&gt; ·
  &lt;a href="#-project-resources"&gt;Resources&lt;/a&gt;
&lt;/p&gt;

---

## ✨ Project Overview

**Hossain Group HR Turnover Analytics BD** is an end-to-end HR analytics portfolio project built around a fictional Bangladesh-based organisation.

The project converts synthetic employee joining, headcount and separation records into management-ready insights through:

- Excel calculations and dashboards
- Power BI Project files and semantic modelling
- Python validation and analysis
- Kaggle-ready notebook workflows
- Looker Studio-ready reporting data

&gt; **Core workflow:** employee records → validation → turnover calculation → risk classification → dashboard reporting → HR action

---

## 📊 Project Snapshot

&lt;table&gt;
&lt;tr&gt;
&lt;td width="25%" align="center"&gt;&lt;strong&gt;762&lt;/strong&gt;&lt;br&gt;Employee records&lt;/td&gt;
&lt;td width="25%" align="center"&gt;&lt;strong&gt;242&lt;/strong&gt;&lt;br&gt;Hires&lt;/td&gt;
&lt;td width="25%" align="center"&gt;&lt;strong&gt;170&lt;/strong&gt;&lt;br&gt;Exits&lt;/td&gt;
&lt;td width="25%" align="center"&gt;&lt;strong&gt;20.74%&lt;/strong&gt;&lt;br&gt;Annualized turnover&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;

| Metric | Result |
|---|---:|
| Analysis period | **01 Jan 2025 – 30 Jun 2026** |
| Opening headcount | **520** |
| Closing headcount | **592** |
| Average headcount | **546.44** |
| Period turnover | **31.11%** |
| Annualized turnover | **20.74%** |
| Current risk level | **Critical** |

---

## 🎯 What You Can Do

&lt;table&gt;
&lt;tr&gt;
&lt;td width="50%" valign="top"&gt;

### HR Analytics

- Calculate opening, closing and average headcount
- Measure monthly and annualized turnover
- Compare departmental turnover exposure
- Analyse exit reasons and workforce movement
- Support retention planning and management reporting

&lt;/td&gt;
&lt;td width="50%" valign="top"&gt;

### Portfolio Practice

- Build Excel dashboards
- Develop Power BI reports
- Practise Python and pandas
- Publish a Kaggle notebook
- Prepare Looker Studio visuals
- Learn responsible synthetic HR data use

&lt;/td&gt;
&lt;/tr&gt;
&lt;/table&gt;

---

## 🧱 Analytics Workflow

```mermaid
flowchart LR
    A[Employee Master Data] --&gt; B[Python Validation]
    B --&gt; C[Turnover Calculation]
    C --&gt; D[Processed HR Metrics]

    D --&gt; E[Excel Dashboard]
    D --&gt; F[Power BI]
    D --&gt; G[Kaggle Notebook]
    D --&gt; H[Looker Studio]

    E --&gt; I[HR Decision Support]
    F --&gt; I
    G --&gt; I
    H --&gt; I
</code></pre><hr><h2>🧮 Metric Definitions</h2><pre><code class="language-text">Average Headcount = (Opening Headcount + Closing Headcount) / 2

Period Turnover Rate = Employees Exited / Average Headcount

Annualized Turnover Rate =
Period Turnover Rate × 12 / Number of Months
</code></pre>
Annualized turnover | Risk level | Suggested response
-- | -- | --
Below 5% | Low | Maintain current practices
5% to below 10% | Moderate | Monitor trends and conduct stay interviews
10% to below 15% | High | Investigate manager, pay and career factors
15% to below 20% | Very High | Begin a focused retention plan
20% or above | Critical | Escalate for executive review

<hr><h2>🛡️ Data Ethics</h2><p><strong>Hossain Group</strong> is used as a fictional project company.</p><p>All employee records and workforce metrics are synthetic. No real employee, confidential company or personally identifiable information is included.</p><p>The dataset must not be represented as authentic organisational HR data.</p><hr><h2>📚 Citation</h2><blockquote><p>Musa. (2026). <em>Hossain Group HR Turnover Analytics BD</em> (Version 1.2.0) [Synthetic dataset and analytics project]. GitHub.</p></blockquote><p>For machine-readable citation metadata, see <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CITATION.cff"><code inline="">CITATION.cff</code></a>.</p><hr><h2>👤 Author</h2><p><strong>Musa</strong><br>Human Resources Professional and HR Analytics Practitioner from Bangladesh</p><hr><h2>🧭 Wiki Navigation</h2><ul><li><p>[[Home]]</p></li><li><p>[[Project Overview]]</p></li><li><p>[[Dataset Usage Guide]]</p></li><li><p>[[Data Provenance]]</p></li><li><p>[[Analytics Workflow]]</p></li><li><p>[[Metric Definitions]]</p></li><li><p>[[Quick Start]]</p></li><li><p>[[Project Resources]]</p></li></ul><hr><h2>🔗 Repository Resources</h2><ul><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd">Main Repository</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme">README</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md">Dataset Usage Guide</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md">Data Provenance</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md">Code of Conduct</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md">Security Policy</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/LICENSE">License</a></p></li><li><p><a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0">Release Notes v1.2.0</a></p></li></ul><hr><h2>📌 Project Status</h2><p><img src="https://img.shields.io/badge/Release-v1.2.0-7B61FF" alt="Release"></p><p><img src="https://img.shields.io/badge/Records-762-0A66C2" alt="Records"></p><p><img src="https://img.shields.io/badge/Risk-Critical-D64545" alt="Risk"></p><hr></body></html><!--EndFragment-->
</body>
</html>````markdown
<!-- ====================================================== -->
<!-- Home.md -->
<!-- ====================================================== -->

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

<table>
<tr>
<td width="25%" align="center"><strong>762</strong><br>Employee records</td>
<td width="25%" align="center"><strong>242</strong><br>Hires</td>
<td width="25%" align="center"><strong>170</strong><br>Exits</td>
<td width="25%" align="center"><strong>20.74%</strong><br>Annualized turnover</td>
</tr>
</table>

| Metric | Result |
|---|---:|
| Analysis period | **01 Jan 2025 – 30 Jun 2026** |
| Opening headcount | **520** |
| Closing headcount | **592** |
| Average headcount | **546.44** |
| Period turnover | **31.11%** |
| Annualized turnover | **20.74%** |
| Current risk level | **Critical** |

---

## 🎯 What You Can Do

<table>
<tr>
<td width="50%" valign="top">

### HR Analytics

- Calculate opening, closing and average headcount
- Measure monthly and annualized turnover
- Compare departmental turnover exposure
- Analyse exit reasons and workforce movement
- Support retention planning and management reporting

</td>
<td width="50%" valign="top">

### Portfolio Practice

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
````

---

## 🧮 Metric Definitions

```text
Average Headcount = (Opening Headcount + Closing Headcount) / 2

Period Turnover Rate = Employees Exited / Average Headcount

Annualized Turnover Rate =
Period Turnover Rate × 12 / Number of Months
```

| Annualized turnover | Risk level | Suggested response                          |
| ------------------: | ---------- | ------------------------------------------- |
|            Below 5% | Low        | Maintain current practices                  |
|     5% to below 10% | Moderate   | Monitor trends and conduct stay interviews  |
|    10% to below 15% | High       | Investigate manager, pay and career factors |
|    15% to below 20% | Very High  | Begin a focused retention plan              |
|        20% or above | Critical   | Escalate for executive review               |

---

## 🚀 Quick Start

```bash
git clone https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd.git

cd hossain-group-hr-turnover-analytics-bd

python -m pip install -r requirements.txt

python scripts/validate_project.py

python scripts/generate_powerbi_project.py
```

### Start with the right file

| Goal                        | Recommended file                                        |
| --------------------------- | ------------------------------------------------------- |
| Employee-level calculations | `data/raw/employee_master.csv`                          |
| Excel analysis              | `excel/Hossain_Group_Employee_Turnover_Calculator.xlsx` |
| Power BI reporting          | `powerbi/Hossain_Group_Turnover.pbip`                   |
| Python and Kaggle           | `notebooks/Hossain_Group_Turnover_Analysis.ipynb`       |
| Looker Studio               | `looker_studio/hossain_group_looker_studio.csv`         |

---

## 🔗 Project Resources

| Resource                                                                                                                      | Purpose                                |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [[Main Repository](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd)                                        | Source code and project files          |
| [[README](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme)                                          | Full project overview                  |
| [[Dataset Usage Guide](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md)   | Detailed usage, formulas and workflows |
| [[Data Provenance](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md)           | Sources, methodology and citation      |
| [[Code of Conduct](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md)           | Community participation standards      |
| [[Security Policy](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md)                  | Vulnerability and HR-data guidance     |
| [[Release Notes v1.2.0](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0) | Security and Power BI release details  |

---

## 🛡️ Data Ethics

**Hossain Group** is used as a fictional project company.

All employee records and workforce metrics are synthetic. No real employee, confidential company or personally identifiable information is included.

The dataset must not be represented as authentic organisational HR data.

---

## 📚 Citation

> Musa. (2026). *Hossain Group HR Turnover Analytics BD* (Version 1.2.0) [Synthetic dataset and analytics project]. GitHub.

For machine-readable citation metadata, see [`[CITATION.cff](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CITATION.cff)`](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CITATION.cff).

---

## 👤 Author

**Musa**
Human Resources Professional and HR Analytics Practitioner from Bangladesh

---

<p align="center">
  <img alt="Code License" src="https://img.shields.io/badge/Code-MIT-lightgrey">
  <img alt="Dataset License" src="https://img.shields.io/badge/Dataset-CC0--1.0-5C6BC0">
  <img alt="Data Ethics" src="https://img.shields.io/badge/Data-Ethically%20Synthetic-625BEB">
</p>

<!-- ====================================================== -->

<!-- _Sidebar.md -->

<!-- Save everything below in a separate file named _Sidebar.md -->

<!-- ====================================================== -->

## 🧭 Wiki Navigation

* [[Home]]
* [[Project Overview]]
* [[Dataset Usage Guide]]
* [[Data Provenance]]
* [[Analytics Workflow]]
* [[Metric Definitions]]
* [[Quick Start]]
* [[Project Resources]]

---

## 🔗 Repository Resources

* [[Main Repository](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd)
* [[README](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd#readme)
* [[Dataset Usage Guide](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATASET_USAGE_GUIDE.md)
* [[Data Provenance](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/DATA_PROVENANCE.md)
* [[Code of Conduct](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/CODE_OF_CONDUCT.md)
* [[Security Policy](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md)
* [[License](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/LICENSE)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/LICENSE)
* [[Release Notes v1.2.0](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0)](https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/releases/tag/RELEASE_NOTES_v1.2.0)

---

## 📌 Project Status

![Release](https://img.shields.io/badge/Release-v1.2.0-7B61FF)

![Records](https://img.shields.io/badge/Records-762-0A66C2)

![Risk](https://img.shields.io/badge/Risk-Critical-D64545)

<!-- ====================================================== -->

<!-- _Footer.md -->

<!-- Save everything below in a separate file named _Footer.md -->

<!-- ====================================================== -->

---

<p align="center">
  <strong>Hossain Group HR Turnover Analytics BD</strong><br>
  Synthetic Bangladesh-focused HR analytics by <strong>Musa</strong>
</p>

<p align="center">
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd">Repository</a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/SECURITY.md">Security</a> ·
  <a href="https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd/blob/main/LICENSE">License</a>
</p>
```