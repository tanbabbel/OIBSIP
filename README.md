# End-to-End Data Cleaning and Quality Analysis

A reproducible data-cleaning portfolio project using **Python, Pandas, NumPy, and Jupyter Notebook**. The project takes a deliberately messy dataset and prepares it for reliable downstream analysis, while documenting each decision.

## Project objective
Demonstrate a structured, auditable data-cleaning workflow: profile raw data, diagnose quality issues, standardise values, handle missing and invalid data, detect outliers, validate the resulting schema, and export clean data.

> **Dataset disclosure:** `messy_employee_data.csv` is a deliberately constructed sample dataset for this portfolio demonstration. It does not contain real employee information.

## Repository structure

```text
Professional_Data_Cleaning_Project/
├── Data_Cleaning_and_Quality_Analysis.ipynb
├── messy_employee_data.csv
├── README.md
├── requirements.txt
└── output/
    ├── cleaned_employee_data.csv
    ├── before_after_summary.csv
    ├── outlier_report.csv
    ├── quality_report_before.csv
    └── quality_report_after.csv
```

## Tech stack
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Key features
- **Data quality report:** null counts and percentages, duplicate records, data types, and numeric range anomalies.
- **Missing-data treatment:** median imputation for age and salary, mode imputation for city, and removal of records without a usable joining date or essential identifier/name. Missing gender is retained rather than guessed.
- **Duplicate removal:** exact duplicate rows are removed first; repeated employee IDs are checked separately.
- **Standardisation:** names, cities, departments, and gender categories are normalised.
- **Outlier detection:** IQR fences are calculated for age and salary. Statistically unusual values are flagged and retained for review rather than automatically deleted.
- **Data type correction:** employee IDs and text fields use string dtypes, joining dates use datetime, age uses integer, and salary uses float.
- **Before/after comparison:** row count, null count, duplicate count, repeated IDs, and expected dtype accuracy.
- **Export:** cleaned dataset and audit reports are saved as CSV files.

## Cleaning decisions

| Field | Cleaning approach |
|---|---|
| Employee_ID | String identifier; repeated IDs checked after exact duplicate removal |
| Employee_Name | Trim whitespace and title case |
| Gender | Map M/male to Male and F/female to Female; do not infer unknown values |
| City / Department | Trim whitespace and title case; fill missing city with mode |
| Joining_Date | Parse mixed date formats; remove rows where date remains unavailable |
| Age | Convert to numeric, set values outside 18–65 to missing, then median-impute |
| Salary | Convert to numeric, set non-positive values to missing, then median-impute |
| Outliers | Detect with IQR and retain with flags for review |

These rules are demonstration assumptions. Real projects should confirm valid ranges and business rules with stakeholders.

## How to run

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `Data_Cleaning_and_Quality_Analysis.ipynb`.
6. Run all cells from top to bottom.

The notebook reads `messy_employee_data.csv` from the project folder and writes generated reports to `output/`.

## Output files
- `cleaned_employee_data.csv` — cleaned dataset ready for analysis.
- `before_after_summary.csv` — before/after quality metrics.
- `outlier_report.csv` — IQR thresholds and outlier counts.
- `quality_report_before.csv` — initial quality profile.
- `quality_report_after.csv` — final quality profile.

## Skills demonstrated
Data profiling · Data wrangling · Missing-value treatment · Duplicate handling · Text standardisation · Date parsing · Data validation · IQR outlier detection · Data type management · Reproducible reporting · CSV export

## Author
Add your name and LinkedIn/GitHub profile links here before publishing.
