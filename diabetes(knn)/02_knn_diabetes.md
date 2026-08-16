# K-Nearest Neighbors (KNN) — Diabetes Prediction

## Overview
This notebook applies **K-Nearest Neighbors (KNN)** classification to the Diabetes dataset.

## Algorithm
**K-Nearest Neighbors Classifier**

KNN predicts the class of a new data point by looking at the classes of its nearest training examples.

## Dataset
- Dataset: Diabetes
- Target column: `Outcome`
- Main numerical features include measurements such as Glucose, BloodPressure, BMI, Insulin, and others.

## Preprocessing performed
- Loaded the dataset with pandas.
- Inspected the data using `head()`, `describe()`, and `info()`.
- Checked missing values.
- Checked zero values in:
  - `Glucose`
  - `BloodPressure`
  - `SkinThickness`
  - `Insulin`
  - `BMI`
- Replaced zero values in those columns with the corresponding column median.
- Checked duplicates and visualized distributions/correlations.
- Split the dataset into training and testing data.
- Applied `StandardScaler` to the features.

## K selection
The notebook tests values of `k` from **1 to 9** and plots accuracy against `k`.

The final KNN model uses the selected `best_k` from the notebook.

## Evaluation
The notebook uses:
- Accuracy
- Precision
- Recall
- Confusion matrix
- Classification report

## Why scaling is used
KNN is distance-based. Standardization prevents features with larger numerical ranges from dominating the distance calculation.

## Files
- `knn_diabetes.ipynb`
- `diabetes.csv`

## Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
