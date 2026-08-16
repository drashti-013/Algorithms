# Random Forest & XGBoost — Employee Attrition

## Overview
This notebook compares two tree-based ensemble classification algorithms for predicting **employee attrition**:

1. Random Forest
2. XGBoost

## Dataset
- Dataset: Employee Attrition
- Target: `Attrition`

The notebook label-encodes the target and applies one-hot encoding to categorical features.

## Preprocessing performed
- Loaded the attrition dataset.
- Inspected structure and descriptive statistics.
- Checked missing values and duplicate rows.
- Identified numerical and categorical columns.
- Visualized the target distribution and numerical feature distributions.
- Encoded `Attrition` using `LabelEncoder`.
- Applied one-hot encoding to the categorical columns except the target.

## Random Forest
The notebook tests multiple values of `n_estimators`:

`50, 100, 150, 200, 250, 300`

The model uses:
- `random_state=42`
- `class_weight='balanced'`
- `max_depth=6`

The best number of estimators is selected using the F1 score.

The notebook also extracts the **top 10 feature importances**.

## XGBoost
The notebook uses `XGBClassifier` and tests:

`50, 100, 150, 200, 250` estimators

Other parameters include:
- `max_depth=4`
- `learning_rate=0.1`
- `scale_pos_weight` calculated from the training labels
- `random_state=42`
- `eval_metric='logloss'`

The best number of estimators is selected using F1 score.

## Evaluation
The notebook uses classification metrics including:
- Accuracy
- Precision
- Recall
- F1 score
- Confusion matrix
- Classification report

It also examines feature importance for both ensemble models.

## Main learning points
- Ensemble learning
- Random Forest
- Gradient boosting with XGBoost
- Handling class imbalance
- Hyperparameter comparison
- Feature importance
- F1-score based model selection

## Files
- `random_forest_xgboost_attrition.ipynb`
- `attrition.csv`

## Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```
