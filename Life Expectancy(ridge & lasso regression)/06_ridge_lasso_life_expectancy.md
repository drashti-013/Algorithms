# Linear, Ridge & Lasso Regression — Life Expectancy

## Overview
This notebook compares three regression approaches for predicting **Life Expectancy**:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression

## Dataset
- Dataset: Life Expectancy
- Target: `Life expectancy `

The notebook removes the `Country` column before modelling.

## Preprocessing performed
- Loaded and inspected the dataset.
- Checked data types, descriptive statistics, missing values, and duplicates.
- Visualized numerical features using boxplots.
- Label-encoded the `Status` column.
- Removed rows where the target `Life expectancy ` is missing.
- Filled missing numerical values with their column medians.
- Removed `Country`.
- Split the data into training and testing sets.
- Standardized the numerical features using `StandardScaler`.

## Models
The notebook compares:
- `LinearRegression()`
- `Ridge(alpha=10)`
- `Lasso(alpha=0.1)`

## Regularization
Ridge and Lasso add regularization to the regression objective.

The notebook tests multiple alpha values:

`0.001, 0.01, 0.1, 1, 10, 50, 100`

It compares their R² scores and selects the alpha producing the highest R² score in the notebook.

## Evaluation
For each model, the notebook reports:
- Mean Squared Error
- Mean Absolute Error
- R² Score

The final model in the notebook is a Lasso model using the selected alpha.

## Lasso feature selection
The notebook prints Lasso coefficients and notes that coefficients equal to zero represent features dropped by the Lasso model.

## Visualization
The notebook creates an Actual vs Predicted plot for the final Lasso model.

## Files
- `ridge_lasso_life_expectancy.ipynb`
- `life_expectancy.csv`

## Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
