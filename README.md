# Exploratory Data Analysis of Global Student Migration

This project explores a dataset of 5,000 international student records to describe student destinations, fields of study, and post-graduation outcomes. It covers data quality checks, descriptive statistics, and visual analysis using Python.

> **Important:** The project report notes that the dataset appears to be synthetic. The results describe this dataset and should not be treated as evidence about real-world student migration.

## Repository contents

- [`global_student_migration.csv`](global_student_migration.csv) — dataset analyzed in this project (5,000 rows and 20 columns).
- [`studentmigration.pdf`](studentmigration.pdf) — project report.
- [`Student_Migration_Mini_Project_Report.docx`](Student_Migration_Mini_Project_Report.docx) — editable version of the report.

The analysis notebook mentioned in the report is not included in this repository; the methodology and results are documented in the reports.

## Getting started

To load the CSV and calculate the placement rate and average salary among placed students, install pandas and run:

```bash
python -m pip install pandas
```

```python
import pandas as pd

df = pd.read_csv("global_student_migration.csv", encoding="utf-8-sig")
placed = df[df["placement_status"] == "Placed"]

print(f"Dataset shape: {df.shape}")
print(f"Placement rate: {len(placed) / len(df):.1%}")
print(f"Mean salary among placed students: ${placed['starting_salary_usd'].mean():,.0f}")
```

## Analysis

The report describes these steps:

- Checked missing values, duplicate rows, and numeric outliers using the interquartile range (IQR) rule.
- Summarized numeric and categorical columns with descriptive statistics and category counts.
- Visualized distributions with histograms and boxplots, and numeric correlations with a heatmap.
- Compared placement rates across fields of study and salaries across destination countries.

## Key findings

- The dataset has 5,000 records, 20 columns, and no duplicate rows.
- 2,509 students (50.2%) are marked as placed.
- Among placed students, the reported mean starting salary is about **USD 88,785**.
- The report finds a strong correlation between enrollment year and graduation year (0.87); other numeric-variable correlations are close to zero.

These are descriptive results from this dataset, not causal findings or generalizable estimates.

## Data notes

- `starting_salary_usd` is `0` for students who were not placed. Exclude those rows when calculating salary statistics.
- `test_score` is `0` when a student did not take a language test. Treat these values as “no test recorded,” not as test results.
- `placement_country` and `placement_company` are blank for students who were not placed; these are structural missing values.
- The report flags possible inconsistencies in visa fields and cautions against drawing real-world conclusions from the dataset.

For the full data-quality assessment, charts, and discussion, see the [PDF report](studentmigration.pdf) or [DOCX report](Student_Migration_Mini_Project_Report.docx).
