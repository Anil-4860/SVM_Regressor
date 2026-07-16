# SVM Regressor

This repository contains a practical implementation of Support Vector Regression (SVR) using Python and scikit-learn. The notebook demonstrates how to build, evaluate, and compare different regression models on the well-known diabetes dataset.

## Project Overview

The goal of this project is to show how SVR can be used for regression tasks, especially when working with continuous target values. The notebook walks through the full machine learning workflow:

- loading and understanding the dataset
- splitting data into training and testing sets
- scaling the target variable
- training several SVR variants
- comparing model performance using the R² score
- tuning hyperparameters with GridSearchCV
- evaluating a linear SVR variant for comparison

## What Is Included

The implementation in the notebook covers:

- importing required libraries such as scikit-learn, pandas, and NumPy
- loading the diabetes dataset from sklearn datasets
- creating features and target variables
- applying train/test split with a fixed random state for reproducibility
- standardizing the target values before training
- training a baseline SVR model
- trying different kernels including:
  - default SVR
  - linear kernel
  - polynomial kernel
  - sigmoid kernel
- performing hyperparameter tuning using GridSearchCV
- comparing performance using the R² metric

## Dataset

The notebook uses the diabetes dataset from scikit-learn. It is a regression dataset where the target is a quantitative measure related to diabetes progression.

The dataset contains multiple continuous input features, making it suitable for regression analysis with SVR.

## Workflow

1. Load the dataset and inspect its structure.
2. Separate the target column from the feature columns.
3. Split the data into training and testing sets.
4. Scale the target variable to improve model stability.
5. Fit different SVR models and evaluate their performance.
6. Use GridSearchCV to search for better hyperparameter values.
7. Compare results and observe how different kernels and parameters affect performance.

## Key Concepts Used

### Support Vector Regression (SVR)
SVR is a supervised learning algorithm used for regression. Unlike classification models, it predicts continuous values by finding a function that fits the data while keeping deviation within a tolerance margin.

### Kernel Functions
Different kernels allow SVR to model different kinds of relationships:

- linear kernel: works well for linearly separable or nearly linear relationships
- polynomial kernel: captures nonlinear patterns using polynomial transformations
- sigmoid kernel: can model certain nonlinear behaviors but is often less stable than RBF in practice

### StandardScaler
The target variable is scaled before training. This helps make the optimization process more stable and improves numerical behavior.

### GridSearchCV
GridSearchCV is used to search through a predefined set of hyperparameters and select the combination that gives the best performance based on cross-validation.

## Evaluation Metric

The notebook uses the R² score to evaluate regression performance:

- R² close to 1 indicates strong predictive performance
- R² near 0 indicates weak performance
- negative R² suggests the model performs worse than a simple mean-based baseline

## Dependencies

This project requires the following Python libraries:

- scikit-learn
- pandas
- NumPy

You can install them using:

```bash
pip install scikit-learn pandas numpy
```

## How to Run

Open the notebook file and run the cells in order. The notebook is designed to be executed sequentially from top to bottom.

## Notes

The exact R² values may vary slightly depending on your environment, package versions, and random seed. However, the overall workflow and model comparison remain the same.

## Summary

This project is a simple but complete example of applying Support Vector Regression for a regression problem. It demonstrates how SVR works, how kernel choice affects performance, and how hyperparameter tuning can improve results.
