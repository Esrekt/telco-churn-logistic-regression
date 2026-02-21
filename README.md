# telco-churn-logistic-regression
Telco Customer Churn Prediction
Overview

This project builds a Logistic Regression model to predict customer churn using the IBM Telco dataset. The goal is to identify customers who are likely to leave the service.

Data Preparation

Removed customerID

Converted TotalCharges to numeric and handled missing values

Encoded categorical variables using One-Hot Encoding

Scaled numerical features

Split data into training and test sets

Model

Logistic Regression (max_iter=1000)

Evaluated using Accuracy, Precision, Recall, F1-score, and ROC-AUC

Performed threshold analysis to optimize recall–precision trade-off

Results

The model achieves solid baseline performance. Lowering the classification threshold improves recall, making the model more effective at detecting churn customers.

Tools

Python, Pandas, NumPy, Scikit-learn, Matplotlib
