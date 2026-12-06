# Project README: Banking Loan Default Classification

Is project mein humne classification pipeline banayi hai jo banking customers ke potential loan default (`Loan_Default`) ko predict karti hai.

---

## 📊 Step-by-Step Methodology

### 1. Data Loading
* Dataset `/Banking_Classification.csv` ko load kiya gaya.
* Initial inspection ke dauran dataset ke data types, structural shape (6,000 rows aur 11 columns) aur descriptive statistics ka jaiza liya gaya.

### 2. Feature & Target Splitting
* Target column (`Loan_Default`) aur feature matrix (`X`) ko alag kiya gaya.
* `Customer_ID` column ko drop kiya gaya kyunki yeh predictive model ke liye relevant nahi tha.

### 3. Dataset Splitting
* Dataset ko train aur test splits mein divide kiya gaya:
  * **Training Set:** 80% (4,800 records)
  * **Testing Set:** 20% (1,200 records)
  * Split ke dauran stratified split ka use kiya gaya taake class imbalance barkarar rahe aur bias na aaye.

### 4. Data Imputation (Handling Missing Values)
* Numerical features (`Monthly_Income`, `Existing_Loan_Amount`) ke missing values ko **Median** se impute kiya gaya.
* Categorical features (`Employment_Type`, `Income_Level`) ko **Most Frequent (Mode)** value se impute kiya gaya.

### 5. Feature Encoding
* **One-Hot Encoding**: Nominal categorical fields (`Employment_Type`, `Account_Type`) ko dummy binary numeric variables mein convert kiya gaya.
* **Ordinal Encoding**: Ordinal categorical field (`Income_Level`) ko structured mappings ke mutabiq values di gayin (`Low` -> 0, `Medium` -> 1, `High` -> 2).

### 6. Feature Scaling
* Sare training aur testing input columns ko uniform scale par lane ke liye standard normal distribution transform kiya gaya via `StandardScaler` (Mean = 0, Standard Deviation = 1).

### 7. Model Training & Evaluation
* **Model**: Logistic Regression classification model train kiya gaya.
* **Evaluation**: Is binary target predictions ke liye metrics analyze kiye gaye:
  * Accuracy: ~76%
  * MAE (Misclassification rate): 0.2408
  * Detailed Precision, Recall aur F1-scores extract kiye gaye via Classification Report.

---

## 🔄 Data Workflow Diagram

```
[ Raw Dataset (Banking_Classification.csv) ]
                    │
                    ▼
         [ Feature-Target Split ] 
         (Drop Customer_ID & Split Loan_Default)
                    │
                    ▼
       [ Train-Test Stratified Split ] ───► (80% Train, 20% Test)
                    │
                    ▼
        [ SimpleImputer Step ]
        - Numerical ──► Median Imputation
        - Categorical ──► Most Frequent Imputation
                    │
                    ▼
       [ Feature Encoding Step ]
        - Nominal ──► One-Hot Encoding
        - Ordinal ──► Ordinal Encoding
                    │
                    ▼
       [ StandardScaler Transformation ]
                    │
                    ▼
         [ Model Development ] ───► Train Logistic Regression
                    │
                    ▼
        [ Model Evaluation Metrics ]
        - Actual vs Predicted (First 10)
        - Training & Testing R² & MAE
        - Classification Report (Precision, Recall, F1)
```
