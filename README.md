Linear Regression 
Scenario: Your organization wants to use historical data to predict a continuous numerical outcome. Prepare the assigned dataset, develop a Linear Regression model and evaluate its performance.
Domain	Prediction problem	Target variable
Banking	Predict approved loan amount.	Loan_Amount
Healthcare	Predict treatment cost.	Treatment_Cost
Energy	Predict energy consumption.	Energy_Consumption
a) Dataset exploration
Load the dataset and display its first five records, shape, data types and descriptive statistics. Check missing values and duplicate records (excluding identifiers when checking duplicates).
b) Feature selection and data splitting
Identify input and target variables. Exclude identifiers and briefly explain why. Divide the dataset into training and testing sets using an 80:20 ratio.
c) Missing value treatment
Apply mean or median imputation to numerical features and most frequent imputation to categorical features. Briefly justify your numerical imputation choice and verify that missing values have been treated.
d) Categorical data encoding 
Identify nominal and ordinal features. Apply One-Hot Encoding and Ordinal Encoding respectively, using the correct category order. Briefly justify both encoding choices.
e) Model development
Train a Linear Regression model, generate testing predictions and display the first ten actual and predicted values.
f) Model evaluation and interpretation 
Calculate training and testing R² scores and testing Mean Absolute Error (MAE). Briefly interpret the score difference and the error in your professional domain.
 
