# Machine Learning — Linear Regression

## Overview

This project uses Linear Regression to predict a continuous outcome from historical data. The goal is to prepare the assigned dataset, develop a predictive model, evaluate it, and interpret the findings in a professional domain.

## Prediction Problem

| Domain | Prediction problem | Target variable |
|---|---|---|
| Banking | Predict approved loan amount | `Loan_Amount` |
| Healthcare | Predict treatment cost | `Treatment_Cost` |
| Energy | Predict energy consumption | `Energy_Consumption` |

## Project Objectives

1. Explore and validate the dataset.
2. Select suitable input features and identify the target variable.
3. Apply missing-value treatment and categorical encoding.
4. Split the data into training and testing sets.
5. Train and evaluate a Linear Regression model.
6. Interpret model performance in the selected domain.

## Methodology

### 1. Dataset Exploration

- Load the dataset and display the first five records.
- Inspect the dataset shape and column data types.
- Review descriptive statistics for numerical features.
- Check missing values and duplicate records.
- Exclude identifier columns when checking for duplicates because their values are intended to be unique.

### 2. Feature Selection and Data Splitting

- Identify the input variables and target variable.
- Exclude identifiers and variables that could leak target information.
- Divide the dataset into:
  - 80% training data
  - 20% testing data
- Use a fixed `random_state` where possible so results can be reproduced.

### 3. Missing-Value Treatment

- Apply median or mean imputation to numerical features.
- Apply most-frequent imputation to categorical features.
- Use median imputation for skewed numerical data because it is robust to outliers.
- Use mean imputation only when a numerical feature is approximately symmetric.
- Verify that no missing values remain after transformation.

### 4. Categorical Data Encoding

- Identify nominal features and apply One-Hot Encoding because they do not have a meaningful category order.
- Identify ordinal features and apply Ordinal Encoding using the categories' correct logical order.
- Drop or manage one encoded category for nominal features when necessary to reduce redundancy in the Linear Regression model.

### 5. Model Development

- Train a Linear Regression model using the processed training data.
- Generate predictions for the testing data.
- Display the first ten actual and predicted values side by side.

### 6. Model Evaluation and Interpretation

Calculate:

- Training $R^2$ score
- Testing $R^2$ score
- Testing Mean Absolute Error (MAE)

Interpret:

- How well the model fits the training data.
- Whether the difference between training and testing $R^2$ suggests overfitting or good generalization.
- The MAE in the units of the target variable.
- How the model's limitations and error level affect decisions in the selected professional domain.

## Example Reported Results

Replace these placeholders with the actual results obtained from the analysis.

| Metric | Value |
|---|---:|
| Training R² | 0.XX |
| Testing R² | 0.XX |
| Testing MAE | XX.XX |

A small gap between training and testing $R^2$ generally indicates that the model generalizes well. A large gap may indicate overfitting. MAE represents the average absolute difference between predicted and actual target values.

## Project Structure

```text
.
├── README.md
├── dataset/
├── notebook.ipynb
└── requirements.txt
```

## Requirements

```text
jupyter
numpy
pandas
scikit-learn
matplotlib
seaborn
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/haroonnafees001/machine-learning.git
cd machine-learning
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start Jupyter and run the notebook:

```bash
jupyter notebook
```

## Findings and Conclusion

Document the following after completing the analysis:

- Dataset source and selected professional domain.
- Main dataset quality issues discovered.
- Missing-value and categorical-encoding decisions.
- Training and testing performance.
- Important model limitations.
- Potential improvements, such as feature engineering, regularization, or testing additional regression algorithms.
