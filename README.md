# Hospital Admissions Analysis

End-to-end analysis of a synthetic hospital admissions dataset using Excel, covering data cleaning, exploratory analysis, dashboarding, and business recommendations.

## Objective

Understand patterns in hospital admissions, billing, and patient outcomes to identify where costs and patient volume are concentrated.

## Dataset

- **Source:** [Healthcare Dataset (Kaggle)](https://www.kaggle.com/) by Prasad Patil
- **Type:** Synthetic (no real patient data)
- **Size:** 55,500 rows, 15 columns (54,966 rows after cleaning)
- **Key fields:**  Name, Age, Gender, Blood Type, Medical Condition, Date of Admission, Discharge Date, Admission Type, Insurance Provider, Billing Amount, Medication, Test Results

## Tools

- Microsoft Excel (formulas, pivot tables, charts)
- Notion (project tracking)
- GitHub (version control and documentation)

## Project Stages

| Stage | Description | Status |
|-------|-------------|--------|
| 1. Data Cleaning | Validate data types, fix formatting, remove duplicates, flag anomalies | Complete |
| 2. Analysis | Answer business questions using pivot tables | In progress |
| 3. Dashboard | Summarize key metrics and trends visually | Planned |
| 4. Insights | Document findings and recommendations | Planned |

## 1. Data Cleaning (Complete)

- Standardized inconsistent name casing and spacing (`PROPER`, `TRIM`)
- Removed 534 fully duplicated rows
- Created `Length of Stay` (range: 1 to 30 days, no invalid values)
- Flagged 108 negative billing amounts (kept, excluded from billing analysis)
- Rounded billing amounts to 2 decimals
- Verified no blank cells; validated date types and age range (13 to 89)

Full details: [`01-data-cleaning/cleaning_log.md`](01-data-cleaning/cleaning_log.md)

## 2. Analysis (Planned Questions)

- Which medical conditions are most common?
- Which conditions have the highest average billing amount?
- How does length of stay vary by condition and admission type?
- Which age groups are admitted most?
- How do admissions change over time?
- Which insurance providers account for the most billing?
- How are test results distributed across conditions?

## 3. Dashboard

Excel dashboard with key metrics (total admissions, average billing, average length of stay) and supporting charts. *To be added.*

## 4. Key Findings and Recommendations

*To be added after analysis is complete.*

## Repository Structure

```
hospital-admissions-analysis/
├── data/
│   ├── raw/                 
│   └── clean/              
├── 01-data-cleaning/
│   └── cleaning_log.md
├── 02-analysis/
│   ├── healthcare_analysis.xlsx
│   └── analysis_notes.md
├── 03-dashboard/
├── 04-insights/
└── README.md
```

## Assumptions and Limitations

- The dataset is synthetic, so findings illustrate the analysis process and do not reflect real-world healthcare trends.
- The cause of negative billing amounts cannot be confirmed; they are flagged rather than removed.
