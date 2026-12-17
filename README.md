# 🏦 Banking Loan Default Classification

## 📌 Project Overview

This project focuses on developing a Machine Learning classification model to predict whether a banking customer is likely to default on a loan.

A Logistic Regression algorithm is used to predict potential loan defaults (`Loan_Default`) based on customers' banking and financial information.

## 📊 Dataset Information

- **Dataset:** `Banking_Classification.csv`
- **Total Rows:** 6,000
- **Total Columns:** 11
- **Target Variable:** `Loan_Default`
- **Problem Type:** Binary Classification

## ⚙️ Project Methodology

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Examined data types, dataset dimensions, and descriptive statistics.
- Identified and checked for missing values.

### 2. Feature and Target Selection

- Separated `Loan_Default` as the target variable.
- Stored independent variables in the feature matrix (`X`).
- Dropped the `Customer_ID` column because it was not relevant for prediction.

### 3. Train-Test Splitting

Used stratified sampling to divide the dataset while maintaining the original class distribution.

| Dataset | Percentage | Records |
|---|---|---:|
| Training | 80% | 4,800 |
| Testing | 20% | 1,200 |

### 4. Handling Missing Values

Used `SimpleImputer` to handle missing values.

**Numerical Features:**
- `Monthly_Income`
- `Existing_Loan_Amount`

**Imputation Method:** Median Imputation

**Categorical Features:**
- `Employment_Type`
- `Income_Level`

**Imputation Method:** Most Frequent (Mode) Imputation

### 5. Feature Encoding

**One-Hot Encoding:**
- `Employment_Type`
- `Account_Type`

**Ordinal Encoding:**

| Income Level | Encoded Value |
|---|---:|
| Low | 0 |
| Medium | 1 |
| High | 2 |

### 6. Feature Scaling

Applied `StandardScaler` to standardize the features.

- Mean = 0
- Standard Deviation = 1

This transformation ensures that all features are on a comparable scale.

### 7. Model Training

- **Algorithm:** Logistic Regression
- Trained the model using the training dataset.
- Generated predictions using the testing dataset.

### 8. Model Evaluation

Evaluated the model's performance using the following metrics:

| Metric | Result |
|---|---|
| Accuracy | ~76% |
| MAE | 0.2408 |
| Precision | Classification Report |
| Recall | Classification Report |
| F1-Score | Classification Report |

## 🔄 Machine Learning Workflow

```text
Raw Dataset
     |
     v
Data Loading & Exploration
     |
     v
Feature-Target Separation
     |
     v
Drop Customer_ID
     |
     v
Train-Test Split (80/20)
     |
     v
Missing Value Imputation
     |
     v
Feature Encoding
     |
     v
Feature Scaling
     |
     v
Logistic Regression
     |
     v
Model Prediction
     |
     v
Model Evaluation
     |
     v
Accuracy, MAE, Precision,
Recall & F1-Score
