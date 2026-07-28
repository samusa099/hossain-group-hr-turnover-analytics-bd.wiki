<h1 align="center">🧭 Dataset Usage Guide</h1>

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
- Python and SQL practice
- Kaggle portfolio projects
- Power BI case studies
- Looker Studio visualisation

---

## Start with the Right File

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
Excel Use

Use the Excel workbook for:

Opening headcount
Closing headcount
Average headcount
Total hires
Total exits
Period turnover
Annualized turnover
Department filters
Location filters
Employment-type filters
Dashboard presentation
Power BI Use

Use the Power BI Project for:

Executive KPI cards
Monthly turnover trends
Department comparison
Exit-reason visuals
Workforce movement analysis
Risk-level reporting
Interactive filtering
Management presentation
Python and Kaggle Use

Use the notebook to:

Load and inspect the dataset
Validate required columns
Check duplicate employee IDs
Check missing values
Convert date columns
Calculate turnover
Analyse departments
Create charts
Publish reproducible analysis
Looker Studio Use

Use the reporting CSV to:

Build browser-based dashboards
Share interactive reports
Compare departments
Track turnover indicators
Present HR insights without Power BI Desktop
Responsible Use
Use the dataset only for learning, reporting and portfolio development
Do not present the records as real employee information
Do not use the fictional company name to imply organisational endorsement
Clearly state that the dataset is synthetic
Preserve the CC0 dataset licence and project citation where appropriate
<p align="center"> <a href="Home">Home</a> · <a href="Project-Overview">Project Overview</a> · <a href="Data-Provenance">Data Provenance</a> · <a href="Metric-Definitions">Metric Definitions</a> </p> ```