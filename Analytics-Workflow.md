# 🧱 Analytics Workflow

<p align="center">
  <strong>From synthetic employee records to management-ready HR insights.</strong>
</p>

---

## End-to-End Workflow

```mermaid
flowchart LR
    A[Employee Master Data] --> B[Python Validation]
    B --> C[Turnover Calculation Engine]
    C --> D[Processed HR Metrics]

    D --> E[Excel Calculator]
    D --> F[Power BI Dashboard]
    D --> G[Kaggle Notebook]
    D --> H[Looker Studio]

    E --> I[HR Decision Support]
    F --> I
    G --> I
    H --> I

    I --> J{Risk Level}
    J -->|Low or Moderate| K[Continue Monitoring]
    J -->|High| L[Investigate Causes]
    J -->|Very High or Critical| M[Immediate Retention Action]