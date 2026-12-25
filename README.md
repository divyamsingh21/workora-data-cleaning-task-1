# Data Cleaning & Structural Validation using Python

## Project Overview
This project focuses on transforming a raw customer dataset into a clean, consistent, and analysis-ready dataset using Python and Pandas.

**Task:** Workora Data Analytics – Task 1  
**Tools:** Python, Pandas, NumPy, Jupyter Notebook

## Dataset
- Raw records: 4,038
- Cleaned records: 4,000
- Final columns: 24, including data-quality flags

The dataset contains fictional customer records.

## Key Cleaning Activities
- Inspected missing values and duplicate records.
- Standardized column names and categorical values.
- Parsed date and monetary fields.
- Resolved repeated CustomerIDs through record-level checks.
- Corrected invalid tenure values using date-based calculations.
- Corrected monthly charge scaling errors.
- Flagged invalid data usage values.
- Documented unresolved missing values instead of guessing.

## Final Validation
- 4,000 unique CustomerIDs
- Zero duplicate CustomerIDs
- Zero invalid numeric range values
- Zero invalid date-ordering values

## Key Findings
| Metric | Result |
|---|---:|
| Customer churn rate | 21.62% |
| Average monthly charge | ₹993.36 |
| Average customer tenure | 11.63 months |

## Project Files
- `Workora_Task1_Data_Cleaning.ipynb` – Cleaning workflow and validation
- `zephyrlink_customers_clean.csv` – Final cleaned dataset
- `Cleaning_Log.pdf` – Cleaning decisions and documentation

## How to Run
1. Clone or download this repository.
2. Install the dependencies: `pandas` and `numpy`.
3. Place the permitted raw input CSV in the notebook's working directory.
4. Open the notebook in Jupyter.
5. Run all cells from beginning to end.

## Learning Outcomes
Practical experience with data preprocessing, missing-value handling, duplicate resolution, structural validation, and reproducible data-cleaning workflows.
