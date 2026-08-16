# Support Vector Machine (SVM) — Parkinson's Classification

## Overview
This notebook applies **Support Vector Machine (SVM)** classification to acoustic features from a Parkinson's dataset.

## Algorithm
**Support Vector Classifier (SVC)**

SVM finds a decision boundary that separates classes while maximizing the margin between the classes.

## Dataset
- Dataset: Replicated Acoustic Features — Parkinson Database
- Target: `Status`
- `ID` and `Recording` are excluded from the model features.

## Preprocessing
The notebook:
- Loads the dataset.
- Inspects data types and descriptive statistics.
- Checks missing values and duplicates.
- Visualizes the target distribution.
- Visualizes numerical feature distributions.
- Checks unique IDs.
- Creates features by dropping:
  - `ID`
  - `Recording`
  - `Status`
- Separates the target `Status`.
- Splits the data into training and testing sets.

## Kernel comparison
The notebook tests multiple SVM kernels stored in `kernals` and compares their F1 scores.

Each model uses:
```python
SVC(kernel=k, random_state=42, probability=True)
```

The kernel producing the best F1 score is selected in the notebook.

## Evaluation
The notebook evaluates classification performance using:
- Accuracy
- Precision
- Recall
- F1 score
- Confusion matrix

## Main learning points
- Support Vector Machines
- Kernel functions
- Classification margins
- Comparing kernels
- F1-score based model selection

## Files
- `svm_parkinsons.ipynb`
- `parkinsons.csv`

## Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
