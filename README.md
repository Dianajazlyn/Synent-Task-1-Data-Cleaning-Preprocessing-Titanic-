# Synent Task 1: Titanic Data Cleaning & Preprocessing

## Problem Statement
Raw data is rarely analysis-ready. This project cleans and prepares the Titanic passenger dataset by handling missing values, removing duplicates, fixing data types and standardising column names.

## Dataset Details
- Source: Titanic dataset (Kaggle / public mirror)
- 891 rows x 12 columns: passenger info (class, sex, age, fare, port, etc.) and the `Survived` label
- Raw issues: `Cabin` ~77% missing, `Age` ~20% missing, `Embarked` 2 missing, inconsistent column naming

## Approach
1. Inspected shape, dtypes, summary statistics
2. **Missing values**
   - `Cabin`: dropped, but kept a `has_cabin` flag to preserve information
   - `Age`: filled with median grouped by sex and passenger class
   - `Embarked`: filled with mode
3. **Duplicates**: checked full rows and PassengerId; none found
4. **Data types**: categorical columns -> `category`, `age` -> int, `fare` rounded; port codes mapped to full names
5. **Column renaming**: snake_case (e.g. `Pclass` -> `passenger_class`)
6. Validated results and saved `titanic_clean.csv`

## Results
| | Raw | Clean |
|---|---|---|
| Rows | 891 | 891 |
| Columns | 12 | 12 |
| Missing values | 866 | 0 |
| Duplicates | 0 | 0 |

The clean dataset is ready for EDA and modeling.

## Files
- `task1_titanic_cleaning.ipynb`: full notebook with outputs
- `titanic_raw.csv`: original data
- `titanic_clean.csv`: cleaned output

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn
