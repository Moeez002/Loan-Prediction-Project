# 💰 Loan Prediction Project

**Author:** Abdul Moeez  
**Goal:** Predict whether a loan will be approved or not using applicant data.  

---

## 📂 Project Overview
This project analyzes a loan dataset and predicts the **loan approval status**. It demonstrates an end-to-end machine learning workflow including:

- Data cleaning & missing value imputation
- Categorical encoding
- Outlier detection & removal
- Feature scaling
- Feature selection
- Model building, hyperparameter tuning, and ensemble methods  

---

## 📊 Dataset
The dataset `Project 1 Dataset.csv` contains loan application data with features like:

- `Gender`, `Married`, `Dependents`, `Education`, `Self_Employed` — Applicant details  
- `ApplicantIncome`, `CoapplicantIncome`, `LoanAmount`, `Loan_Amount_Term`, `Credit_History` — Financial details  
- `Property_Area` — Location category  
- `Loan_Status` — Target variable (`Y` for approved, `N` for not approved)  

Missing values are handled by using **mean or mode**, and `Dependents` with "3+" are replaced by 3.

---

## 🛠 Data Preprocessing

1. **Missing Values:** Filled using mode for categorical features and mean for numerical features.  
2. **Encoding:**  
   - One-hot encoding for `Gender`, `Married`, `Self_Employed`, `Education`, and `Loan_Status`.  
   - Ordinal encoding for `Property_Area`.  
3. **Outliers:** Removed using 1.5*IQR method for `ApplicantIncome`, `CoapplicantIncome`, and `LoanAmount`.  
4. **Scaling:**  
   - StandardScaler for `ApplicantIncome` and `LoanAmount`.  
   - MinMaxScaler for `CoapplicantIncome`.  

---

## 🔎 Feature Selection

- Sequential Feature Selector revealed **`Credit_History`** as the most important feature for predicting loan approval.  
- Decision Tree performed best when using only this feature.

---

## 🤖 Models Implemented

- **Decision Tree Classifier** (Hyperparameters tuned manually)  
- **Voting Classifier Ensemble:** Decision Tree, GaussianNB, KNN, Logistic Regression, SVC  

---

## ⚡ Results

| Model | Train Accuracy | Test Accuracy |
|-------|----------------|---------------|
| Decision Tree | ~94% | ~82% |
| Voting Classifier | ~94% | ~82% |

> **Best Test Accuracy:** 82%  
> **Best Train Accuracy:** 94%  

Slight overfitting is present, which is common for small feature datasets with complex classifiers.

---

## 📈 Visualizations

- Boxplots and histograms for income and loan amount distributions  
- Outlier detection using IQR  

---

## 💻 How to Run

1. Clone the repo:  
```bash
git clone https://github.com/Moeez002/loan-prediction.git

2. Install dependencies:

pip install -r requirements.txt
