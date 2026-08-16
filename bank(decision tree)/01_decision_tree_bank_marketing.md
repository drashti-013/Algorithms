# Decision Tree Classification — Bank Marketing

## Overview
This notebook applies a **Decision Tree Classifier** to the Bank Marketing dataset to predict whether a customer subscribes to the target service.

## Algorithm
**Decision Tree Classifier**

A decision tree makes predictions by repeatedly splitting the data into smaller groups using feature-based rules. The notebook uses the **Gini criterion**.

## Dataset
- Dataset: Bank Marketing
- Target column: `y`
- Target mapping used in the notebook:
  - `no → 0`
  - `yes → 1`

## Preprocessing performed
- Loaded the CSV using pandas.
- Checked dataset structure, descriptive statistics, missing values, and columns.
- Created `was_contacted_before` from `pdays`.
- Dropped `pdays` after creating the derived feature.
- Dropped `duration` because the notebook identifies it as **data leakage** for prediction before the call outcome is known.
- Converted the target `y` from text to binary values.
- One-hot encoded categorical columns.
- Split the data into training and testing sets.

## Model configuration
The notebook uses:
- `criterion='gini'`
- `max_depth=3`
- `random_state=42`
- `class_weight='balanced'`

## Evaluation
The notebook generates predictions for both training and test data and evaluates the classifier using the metrics included in the notebook.

## Main learning points
- Decision tree classification
- Gini impurity
- Handling categorical features
- Class balancing
- Recognizing data leakage
- Train/test prediction

## Files
- `decision_tree_bank_marketing.ipynb` — complete notebook
- `bank_marketing.csv` — dataset used for the project

## Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Run
Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab and run the cells from top to bottom.
