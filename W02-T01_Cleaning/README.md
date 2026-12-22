# Week 2 — Task 03: Data Cleaning (Missing Values, Duplicates & Outliers)

## What I Did

- Loaded and examined the Seaborn **Titanic** dataset (`891 rows × 15 columns`) in `W02-T01_Cleaning.ipynb`.
- Created a missing-value summary table showing the count and percentage of missing entries in each column, along with a horizontal bar chart.
- Handled missing values using the following decisions:
  - **`deck` (688 missing, 77.22%):** Removed because a large proportion of its values were missing, making reliable imputation difficult.
  - **`age` (177 missing, 19.87%):** Filled with the **median (`28.0`)** to preserve useful passenger information while reducing the influence of extreme values.
  - **`embarked` (2 missing, 0.22%):** Filled with the **mode (`'S'`)** to retain both records using the most frequent embarkation category.
  - **`embark_town` (2 missing, 0.22%):** Removed because it represents the same information as `embarked`.
- Identified and removed **116 duplicate rows** from the working dataset. The original dataset contained 107 exact duplicates, while additional rows became identical after missing-value handling and column removal. The dataset was reduced from 891 to 775 rows.
- Investigated outliers in `fare` and `age` using box plots and the **1.5 × IQR method**. Retained the detected outliers because the values represented plausible passenger information rather than data-entry errors.
- Converted **`sex`** into binary numerical values (`male: 0`, `female: 1`) and applied one-hot encoding to **`embarked`**, producing `embarked_Q` and `embarked_S` with `C` as the reference category.
- Removed redundant or target-related columns: `alive`, `class`, `who`, `adult_male`, and `alone`.
- Exported the cleaned dataset as `titanic_clean.csv` and compared the dataset information before and after cleaning.
- **Pro Challenge:** Developed a reusable `clean_titanic(df, fit_stats=None, drop_dupes=True)` function and tested it on Kaggle's Titanic training and testing datasets. Used training-set imputation statistics for the test dataset and verified consistent feature columns.

## Before vs. After Summary

| Metric | Before (Raw Titanic) | After (`titanic_clean.csv`) |
|---|---:|---:|
| Rows | 891 | 775 |
| Columns | 15 | 9 |
| Total Missing Values | 869 | 0 |
| Duplicate Rows | 107 | 0 |
| Non-Numeric Columns | 9 | 0 |
| Outliers | Present | Retained after inspection |
| Model-Ready | No | Yes |

## Outlier Audit (IQR Rule)

| Feature | Q1 | Median | Q3 | IQR | Upper Fence | Min–Max | Outliers | Decision |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `fare` | 8.05 | 15.90 | 34.20 | 26.15 | 73.42 | 0.00–512.33 | 102 | Keep |
| `age` | 21.00 | 28.00 | 36.00 | 15.00 | 58.50 | 0.42–80.00 | 27 | Keep |

The detected outliers were retained because they represent valid passenger fares and ages. Removing them could result in losing useful information.

## Pro Challenge — Kaggle Dataset Validation

| Dataset | Before Cleaning | After Cleaning | Missing Values After |
|---|---:|---:|---:|
| Kaggle `train.csv` | 891 × 12 | 775 × 9 | 0 |
| Kaggle `test.csv` | 418 × 11 | 418 × 8 | 0 |

The training dataset was cleaned with duplicate removal enabled, while all 418 testing records were preserved for competition predictions.

## Files in This Folder

- `W02-T01_Cleaning.ipynb` — Executed notebook containing data inspection, missing-value analysis, duplicate detection, outlier analysis, encoding, visualizations, and the Pro Challenge.
- `titanic_clean.csv` — Cleaned Titanic dataset containing 775 rows and 9 numeric columns.
- `README.md` — Project overview, cleaning decisions, and before-and-after comparison.