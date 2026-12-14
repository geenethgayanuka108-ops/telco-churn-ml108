# Telco Customer Churn Prediction (CM2604 Machine Learning Coursework)

Binary classification to predict whether a telecom customer will churn, using the
IBM Telco Customer Churn dataset (7,043 customers, 21 columns).

## Contents
- `Telco_Churn_Analysis.ipynb` – full Google Colab notebook
- `data/Telco-Customer-Churn.csv` – dataset (source: https://www.kaggle.com/datasets/blastchar/telco-customer-churn)


## What the notebook covers
1. Data understanding and cleaning
2. Exploratory data analysis and statistical tests
3. Feature engineering and preprocessing (scikit-learn pipelines)
4. Models: K-Nearest Neighbours, Logistic Regression and Random Forest
   - Setting A: default hyperparameters
   - Setting B: cross-validated hyperparameter tuning with class-imbalance handling
5. Evaluation and comparison (F1, recall, ROC-AUC, PR-AUC, McNemar test)
6. Model interpretation and a fairness audit

## How to run
Open the notebook in Google Colab and choose **Runtime → Run all**.
The dataset loads directly from this repository. Hyperparameter tuning takes about 20–30 minutes on the free Colab CPU.
