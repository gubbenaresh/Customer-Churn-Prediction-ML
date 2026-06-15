# Interview Explanation

## Project Name

Customer Churn Prediction using Machine Learning

## Project Overview

This project predicts whether a telecom customer is likely to churn or not. I used customer demographic, service, contract, billing, and payment information to build a classification model.

## Problem Statement

Customer churn means a customer stops using the company service. The goal of this project is to identify customers who are likely to churn so that the company can take retention actions.

## Dataset

The dataset contains customer information such as:

- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Contract
- Payment Method
- Monthly Charges
- Total Charges
- Churn

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- GitHub

## Project Workflow

1. Loaded the customer churn dataset
2. Checked missing values and duplicates
3. Converted TotalCharges into numeric format
4. Removed customerID column
5. Performed exploratory data analysis
6. Analyzed churn by contract type, tenure, monthly charges, internet service, and payment method
7. Encoded categorical features
8. Split data into training and testing sets
9. Trained Logistic Regression and Random Forest models
10. Evaluated models using accuracy, confusion matrix, precision, recall, and F1-score
11. Saved the best model using Joblib

## ML Algorithms Used

- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics Used

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Key Insights

- Month-to-month contract customers have higher churn risk.
- Customers with lower tenure are more likely to churn.
- Higher monthly charges can increase churn risk.
- Payment method and internet service type also influence churn.
- Retention offers can be targeted to high-risk customers.

## Simple Interview Answer

I built a Customer Churn Prediction project using Python and Machine Learning. The goal was to predict whether a telecom customer will leave the company or not.

I cleaned the dataset, handled missing values, converted TotalCharges to numeric, performed EDA, encoded categorical variables, and trained Logistic Regression and Random Forest models.

I evaluated the models using accuracy, precision, recall, F1-score, and confusion matrix. This project helped me understand how classification models can solve real business problems like customer retention.