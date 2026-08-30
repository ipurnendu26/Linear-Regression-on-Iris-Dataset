# Linear Regression Workflow on the Iris Dataset

A compact notebook demonstrating the mechanics of a supervised regression workflow: exploratory analysis, feature preparation, train/test splitting, model fitting, prediction, and mean-squared-error evaluation.

## Purpose

This repository is retained as a machine-learning foundations exercise. The Iris dataset is primarily a classification benchmark, so linear regression is useful here for learning workflow mechanics rather than as the preferred modeling approach for species prediction.

## Workflow

- Inspect and visualize the dataset
- Encode relevant variables
- Create training and test partitions
- Fit a Scikit-learn linear regression model
- Generate predictions and calculate mean squared error
- Visualize predicted relationships

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook "Linear Regression.ipynb"
```

## Recommended extension

For species prediction, compare logistic regression, decision trees, and support-vector classification using stratified cross-validation, macro-F1, and a confusion matrix.

## Author

**Purnendu Kale** · [LinkedIn](https://www.linkedin.com/in/purnendukale/)
