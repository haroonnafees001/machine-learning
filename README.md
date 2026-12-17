🏦 Banking Loan Default Classification

📌 Project Overview

This project focuses on building a Machine Learning classification model to predict whether a banking customer is likely to default on a loan.

A Logistic Regression algorithm is used to classify potential loan defaults (Loan_Default) based on customer banking and financial information.

📊 Dataset Information

* Dataset: Banking_Classification.csv
* Total Rows: 6,000
* Total Columns: 11
* Target Variable: Loan_Default
* Problem Type: Binary Classification

⚙️ Project Methodology

1. Data Loading and Exploration

* Loaded the dataset using Pandas.
* Examined data types, dataset dimensions, and descriptive statistics.
* Checked for missing values.

2. Feature and Target Selection

* Separated Loan_Default as the target variable.
* Stored independent variables in feature matrix X.
* Dropped Customer_ID because it was not relevant for prediction.

3. Train-Test Splitting

Used stratified sampling to divide the dataset while maintaining class distribution.

Dataset	Percentage	Records
Training	80%	4,800
Testing	20%	1,200

4. Handling Missing Values

Used SimpleImputer to handle missing values.

Numerical Features:

* Monthly_Income
* Existing_Loan_Amount

Method: Median Imputation

Categorical Features:

* Employment_Type
* Income_Level

Method: Most Frequent (Mode) Imputation

5. Feature Encoding

One-Hot Encoding:

* Employment_Type
* Account_Type

Ordinal Encoding:

Income Level	Encoded Value
Low	0
Medium	1
High	2

6. Feature Scaling

Applied StandardScaler to standardize the features.

* Mean = 0
* Standard Deviation = 1

7. Model Training

* Algorithm: Logistic Regression
* Trained the model using the training dataset.
* Generated predictions using the testing dataset.

8. Model Evaluation

Evaluated model performance using:

Metric	Result
Accuracy	~76%
MAE	0.2408
Precision	Classification Report
Recall	Classification Report
F1-Score	Classification Report

🔄 Machine Learning Workflow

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

🛠️ Technologies and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

📚 Machine Learning Concepts Used

* Data Preprocessing
* Missing Value Imputation
* One-Hot Encoding
* Ordinal Encoding
* Feature Scaling
* Stratified Train-Test Split
* Logistic Regression
* Classification Evaluation Metrics

📈 Key Learning Outcomes

* Learned how to explore and preprocess banking datasets.
* Handled missing values in numerical and categorical columns.
* Applied categorical feature encoding techniques.
* Standardized features using StandardScaler.
* Built a Logistic Regression classification model.
* Evaluated model performance using classification metrics.

🎯 Conclusion

The Logistic Regression model achieved approximately 76% accuracy in predicting potential loan defaults.

This project demonstrates an end-to-end Machine Learning workflow, from data preprocessing to model training and evaluation.

👨‍💻 Author

Banking Loan Default Classification

Machine Learning Classification Project.
