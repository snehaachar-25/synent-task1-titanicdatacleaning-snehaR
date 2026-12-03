# synent-task1-titanicdatacleaning-snehaR
Data cleaning and preprocessing of the Titanic dataset: handling missing values, duplicates, data types and column names. Synent Data Science Internship, Task 1.

# Titanic Data Cleaning

## Problem Statement
Clean and prepare the raw Titanic passenger data so it is ready for analysis.

## Dataset
Titanic dataset (891 passengers, 12 columns), from Kaggle
"Titanic - Machine Learning from Disaster". Link: <add Kaggle URL>

## Approach
1. Loaded the data and inspected missing values, duplicates and types.
2. Dropped Cabin (~77% missing).
3. Filled Age with the median per passenger class.
4. Filled Embarked with the most common value.
5. Checked for duplicates (none found).
6. Converted data types and renamed columns to snake_case.

## Results
- Missing values: 866 → 0
- Output: titanic_cleaned.csv (891 rows, 11 columns)

## Files
- task1_titanic_cleaning.ipynb
- titanic_cleaned.csv

## Dataset
Titanic dataset (891 passengers, 12 columns), from the Kaggle competition
"Titanic - Machine Learning from Disaster".

- Kaggle: https://www.kaggle.com/competitions/titanic
- Copy used in the notebook: https://github.com/datasciencedojo/datasets
  (titanic.csv, same structure as Kaggle's train.csv)
