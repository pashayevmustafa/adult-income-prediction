# Adult Income Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.5-orange)
![CatBoost](https://img.shields.io/badge/CatBoost-ML-yellow)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-green)
![LightGBM](https://img.shields.io/badge/LightGBM-ML-lightgreen)
![License](https://img.shields.io/badge/License-MIT-success)

---

# Project Overview

This project predicts whether an individual's annual income exceeds **$50,000** using demographic and employment-related information from the **UCI Adult Census Income Dataset**.

The repository demonstrates a complete end-to-end machine learning workflow including:

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Engineering
- Machine Learning
- Model Evaluation
- Explainable AI (SHAP)
- Model Serialization

---

# Business Objective

Income prediction is widely used in:

- Credit Risk Assessment
- Customer Segmentation
- Loan Approval
- Financial Analytics
- Personalized Marketing
- Business Intelligence

The objective of this project is to build an accurate and interpretable classification model capable of predicting whether an individual's annual income exceeds **$50K**.

---

# Dataset

**Source**

UCI Machine Learning Repository

Adult Census Income Dataset

Dataset Characteristics:

- **32,561 observations**
- **15 original features**
- Binary classification target
- Structured tabular dataset

Target Variable:

| Income | Class |
|---------|------|
| <=50K | 0 |
| >50K | 1 |

---

# Project Structure

```text
adult-income-prediction/

│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Feature_Engineering.ipynb
│   ├── 04_Modeling.ipynb
│   └── 05_Model_Interpretation.ipynb
│
├── src/
│
├── models/
│   ├── income_classifier.pkl
│   └── preprocessor.pkl
│
├── images/
│
├── requirements.txt
│
└── README.md
```

---

# Machine Learning Workflow

```
Raw Data
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ▼
One-Hot Encoding
      │
      ▼
Train/Test Split
      │
      ▼
Model Training
      │
      ▼
Model Evaluation
      │
      ▼
Model Explainability (SHAP)
      │
      ▼
Model Serialization
```

---

# Models Evaluated

The following machine learning algorithms were trained and compared:

- Logistic Regression
- Random Forest
- XGBoost
- LightGBM
- CatBoost

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

# Technologies

- Python
- Pandas
- NumPy
- Scikit-Learn
- CatBoost
- XGBoost
- LightGBM
- SHAP
- Matplotlib
- Seaborn
- Plotly
- Joblib

---

# Results

The project compares multiple machine learning models and selects the best-performing classifier based on **ROC-AUC**.

Generated artifacts include:

- Model Comparison
- ROC Curve
- Confusion Matrix
- Feature Importance
- SHAP Summary Plot

---

# Visualizations

## Model Comparison

![Model Comparison](images/model_comparison.png)

---

## ROC Curve

![ROC Curve](images/roc_curve.png)

---

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

---

## SHAP Summary

![SHAP Summary](images/shap_summary.png)

---

## Feature Importance

![Feature Importance](images/feature_importance.png)

---

# Key Features

- End-to-End Machine Learning Pipeline
- Production-Style Project Structure
- Explainable AI using SHAP
- Multiple Classification Models
- Model Serialization with Joblib
- Modular and Reproducible Workflow

---

# Future Improvements

- Hyperparameter Optimization using Optuna
- Cross Validation
- Feature Selection
- MLflow Experiment Tracking
- FastAPI Deployment
- Docker Support
- CI/CD using GitHub Actions

---

# Author

## Mustafa Pashayev

**Risk Data Analyst | Machine Learning | Python | SQL | Power BI**

### Connect with me

**LinkedIn**

https://www.linkedin.com/in/mustafa-pashayev-859059293/

**GitHub**

https://github.com/YOUR_GITHUB_USERNAME
