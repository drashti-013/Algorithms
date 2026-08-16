# Titanic — Data Preprocessing & Logistic Regression

## Overview
This notebook demonstrates preprocessing on the Titanic dataset and then uses **Logistic Regression** for survival classification.

## Dataset
- Dataset: Titanic
- Target: `Survived`

## Preprocessing performed
The notebook:
- Loads the Titanic dataset.
- Inspects the first rows, data types, shape, columns, and descriptive statistics.
- Checks missing values and missing-value percentages.
- Drops the `Cabin` column.
- Fills missing `Age` values with the median.
- Fills missing `Embarked` values with the mode.
- Performs the remaining encoding and feature preparation steps in the notebook.
- Splits the data into training and testing sets.
- Standardizes `Age` and `Fare` using `StandardScaler`.

## Model
The notebook uses:
```python
LogisticRegression(max_iter=1000)
```

The model is trained on the processed training data and used to generate:
- Class predictions
- Survival probabilities

## Cross-validation
The notebook performs **5-fold cross-validation** using accuracy as the scoring metric and reports the score for each fold and the mean score.

## Main learning points
- Missing-value handling
- Feature preprocessing
- Feature scaling
- Logistic Regression
- Probability prediction
- Cross-validation

## Files
- `titanic_preprocessing_logistic_regression.ipynb`
- `titanic.csv`

## Requirements
```bash
pip install pandas matplotlib seaborn scikit-learn
```
