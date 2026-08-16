# Linear Regression — House Price Prediction

## Overview
This notebook uses **Linear Regression** to predict house prices from the USA Housing dataset.

## Algorithm
**Linear Regression**

Linear regression models the relationship between input features and a continuous target by fitting a linear function.

## Dataset
- Dataset: USA Housing
- Target: `Price`
- `Address` is removed before modelling.

## Preprocessing and analysis
The notebook:
- Loads the dataset.
- Checks columns, descriptive statistics, data types, missing values, and duplicates.
- Visualizes the target distribution.
- Removes the `Address` column.
- Separates features `X` and target `y`.
- Splits the data into training and testing sets.
- Examines correlations.
- Checks feature distributions/outliers.

## Model pipeline
The notebook uses a scikit-learn `Pipeline` containing:
1. `StandardScaler`
2. `LinearRegression`

The pipeline is fitted on the training data and used for prediction.

## Cross-validation
The notebook performs **5-fold cross-validation** using R² scoring and reports:
- R² score for each fold
- Mean R²
- Standard deviation

## Evaluation metrics
- MSE — Mean Squared Error
- RMSE — Root Mean Squared Error
- MAE — Mean Absolute Error
- R² Score

## Feature interpretation
The notebook visualizes the learned linear regression coefficients as feature importance.

## Files
- `linear_regression_house_price.ipynb`
- `USA_Housing.csv`

## Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
