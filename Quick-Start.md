<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># 🚀 Quick Start

&lt;p align="center"&gt;
  &lt;strong&gt;Clone, validate and open the HR turnover analytics project.&lt;/strong&gt;
&lt;/p&gt;

---

## 1. Clone the Repository

```bash
git clone https://github.com/samusa099/hossain-group-hr-turnover-analytics-bd.git
cd hossain-group-hr-turnover-analytics-bd
</code></pre><hr><h2>2. Install Python Requirements</h2><pre><code class="language-bash">python -m pip install -r requirements.txt
</code></pre><hr><h2>3. Validate the Project</h2><pre><code class="language-bash">python scripts/validate_project.py
</code></pre><p>Expected result:</p><pre><code class="language-text">PASS: required files, JSON syntax, and CSV structure validated.
</code></pre><hr><h2>4. Generate the Power BI Project</h2><pre><code class="language-bash">python scripts/generate_powerbi_project.py
</code></pre><p>For Windows, you can also use:</p><pre><code class="language-bat">scripts\run_project.bat
</code></pre><p>After Power BI Desktop opens:</p><ol><li><p>Select <strong>Refresh</strong></p></li><li><p>Confirm the visuals and measures</p></li><li><p>Select <strong>File → Save As</strong></p></li><li><p>Save a local <code inline="">.pbix</code> copy when required</p></li></ol><hr><h2>5. Open the Excel Calculator</h2><pre><code class="language-text">excel/Hossain_Group_Employee_Turnover_Calculator.xlsx
</code></pre><p>Use this file for:</p><ul><li><p>Opening and closing headcount</p></li><li><p>Average headcount</p></li><li><p>Total hires and exits</p></li><li><p>Period and annualized turnover</p></li><li><p>Department-level analysis</p></li><li><p>Dashboard reporting</p></li></ul><hr><h2>6. Open the Python Notebook</h2><pre><code class="language-text">notebooks/Hossain_Group_Turnover_Analysis.ipynb
</code></pre><p>Use this notebook for:</p><ul><li><p>Data validation</p></li><li><p>Turnover calculations</p></li><li><p>Department comparison</p></li><li><p>Exit-reason analysis</p></li><li><p>Trend visualisation</p></li><li><p>Kaggle portfolio publishing</p></li></ul><hr><h2>7. Use the Looker Studio Dataset</h2><pre><code class="language-text">looker_studio/hossain_group_looker_studio.csv
</code></pre><p>Use this file to create:</p><ul><li><p>KPI scorecards</p></li><li><p>Monthly turnover charts</p></li><li><p>Department filters</p></li><li><p>Exit-reason visuals</p></li><li><p>Browser-based HR dashboards</p></li></ul><hr><h2>Recommended Starting Point</h2>
Objective | Start here
-- | --
Understand the project | README.md
Learn dataset usage | DATASET_USAGE_GUIDE.md
Review source and methodology | DATA_PROVENANCE.md
Analyse employee records | data/raw/employee_master.csv
Use Excel | excel/Hossain_Group_Employee_Turnover_Calculator.xlsx
Use Power BI | powerbi/Hossain_Group_Turnover.pbip
Use Python or Kaggle | notebooks/Hossain_Group_Turnover_Analysis.ipynb
Use Looker Studio | looker_studio/hossain_group_looker_studio.csv

<hr></body></html><!--EndFragment-->
</body>
</html>