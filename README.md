# Customer Churn Prediction using Machine Learning

## Project Overview

This project predicts customer churn using machine learning. Customer churn means a customer stops using a company's service. The goal of this project is to identify customers who are likely to churn so that the company can take retention actions.

## Objective

The objective of this project is to:

- Analyze customer churn patterns
- Identify important factors affecting churn
- Build machine learning classification models
- Compare model performance
- Generate business insights for customer retention

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook
- GitHub

## Dataset

The dataset contains telecom customer details such as:

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Churn

## Project Workflow

1. Data loading
2. Data cleaning
3. Missing value handling
4. Exploratory data analysis
5. Feature encoding
6. Train-test split
7. Model training
8. Model evaluation
9. Feature importance analysis
10. Model saving

## Folder Structure

```text
Customer-Churn-Prediction-ML/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── raw_customer_churn.csv
│   └── cleaned_customer_churn.csv
│
├── notebooks/
│   ├── 01_data_cleaning_eda.ipynb
│   └── 02_model_training.ipynb
│
├── models/
│   ├── churn_model.pkl
│   ├── label_encoders.pkl
│   └── scaler.pkl
│
├── screenshots/
│   ├── churn_distribution.png
│   ├── contract_vs_churn.png
│   ├── monthly_charges_vs_churn.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
└── insights/
    ├── business_insights.md
    └── interview_explanation.md