# HR Attrition Analysis (Python + Power BI)

Analysis of employee attrition using the IBM HR Analytics dataset (Kaggle) to find what drives employees to leave.

## Tools
Python (pandas, matplotlib, seaborn), Google Colab, Power BI

## Dashboard
![Dashboard](powerbi/dashboard_preview.png)

## Key Findings
- Overall attrition is **16.1%** (237 of 1,470 employees).
- **Overtime** is the biggest driver: 30.5% attrition vs 10.4% without overtime.
- **Sales Representatives** have the highest attrition by role (39.8%).
- **Employees aged 18-25** leave the most (35.8%).
- Employees earning **under 3K a month** left at 28.6%, vs 8.9% for 10K+.
- The **first two years** are the danger zone: 29.8% attrition vs 8.1% after 10+ years.
- Single employees (25.5%) and frequent travellers (24.9%) also leave at higher rates.

## Recommendations
- Review overtime workload, especially in Sales and Lab roles.
- Improve retention for Sales Representatives (pay, targets, career path).
- Build a strong first-two-years programme (onboarding, mentoring).
- Review pay for low-income roles.

## Files
- `notebook/` - Python analysis (cleaning, EDA, charts)
- `data/` - cleaned dataset
- `powerbi/` - Power BI dashboard (.pbix), PDF and preview image
- `images/` - charts from the notebook

## Data Source
[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) (Kaggle)

*Note: patterns show association, not proven cause.*
