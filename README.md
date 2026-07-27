# Credit Card Default Risk Prediction

## End-to-End Machine Learning Binary Classification Project

---

## Project Overview

This project develops an end-to-end Machine Learning pipeline to predict whether a customer is likely to default on credit payments based on demographic and financial information.

The project includes data preprocessing, exploratory data analysis, feature engineering, handling class imbalance using SMOTE, model training, evaluation, and comparison to identify the best-performing classification model.

---

## Project Information

| Item | Details |
|------|---------|
| Problem Type | Binary Classification |
| Domain | Credit Risk Prediction |
| Dataset | Credit Card Approval Prediction |
| Best Model | Random Forest + SMOTE |
| Programming Language | Python |

---

## Machine Learning Pipeline

- Data Loading
- Data Understanding
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Handling Class Imbalance (SMOTE)
- Feature Encoding
- Feature Scaling
- Train-Test Split
- Model Training
- Model Evaluation
- Model Comparison

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|:------|---------:|----------:|--------:|---------:|--------:|
| Logistic Regression | 0.9781 | 0.2466 | 0.1463 | 0.1837 | 0.7986 |
| Random Forest + SMOTE ⭐ | 0.9767 | 0.2418 | 0.1789 | 0.2056 | 0.8111 |
| XGBoost + SMOTE | 0.9768 | 0.2386 | 0.1707 | 0.1991 | 0.6531 |

> Final Selected Model: Random Forest trained on the SMOTE-balanced dataset.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost

---

## Results

The final model achieved strong overall classification performance after applying SMOTE to address the severe class imbalance in the dataset.

This project demonstrates a complete end-to-end machine learning workflow for solving a real-world credit risk prediction problem.

---

## Author

Communications and Electronics Engineering Graduate

Interested in:

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Data Science
