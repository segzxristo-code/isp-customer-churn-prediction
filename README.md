# Predictive Modeling of Customer Churn in Telecommunication Services
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/segzxristo-code/isp-customer-churn-prediction/blob/main/notebooks/Internet_Service_Churn.ipynb)
A comprehensive exploratory data analysis and ensemble machine learning study predicting customer attrition across **72,274** internet service provider (ISP) customer records.

## Project Overview
Acquiring new telecommunications customers costs significantly more than retaining existing ones. This repository contains the end-to-end statistical analysis, preprocessing pipeline, classification models, and academic report evaluating churn drivers and predictive performance.
### Tech Stack & Environment
* **Development Environments:** Jupyter Notebook & Google Colab
* **Data Manipulation & Statistics:** Pandas, NumPy, SciPy
* **Machine Learning:** Scikit-Learn (Logistic Regression, Decision Tree, Random Forest, Gradient Boosting)
* **Data Visualization:** Matplotlib, Seaborn

### Key Findings
* **Dominant Churn Predictor:** Remaining contract duration (`reamining_contract`) is the single strongest determinant of retention, accounting for **56–58%** of predictive feature importance (correlation: `-0.63`).
* **Early Tenure Vulnerability:** Churned customers peak within the **0–2 month** subscription window, highlighting the importance of early onboarding.
* **Ensemble Superiority:** Tree-based ensemble models outperform linear baselines by ~10% in accuracy, with **Random Forest** achieving **94.5% accuracy** and **0.981 AUC-ROC**.

---

## Model Performance Comparison

Evaluated on a stratified 70%–30% train-test split:

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression (Baseline) | 83.8% | 95.8% | 86.3% | 85.8% | 0.902 |
| Decision Tree | 93.6% | 95.8% | 93.5% | 93.6% | 0.973 |
| **Random Forest** | **94.5%** | **96.1%** | **93.7%** | **93.9%** | **0.981** |
| Gradient Boosting | 93.8% | 96.0% | 93.5% | 93.7% | 0.979 |

---

## Dataset Features (`internet_service_churn.csv`)
* **Subscription:** `is_tv_subscriber`, `is_movie_package_subscriber`, `subscription_age`
* **Usage:** `download_avg`, `upload_avg`, `download_over_limit`
* **Billing & Contract:** `bill_avg`, `reamining_contract`
* **Service Quality:** `service_failure_count`
* **Target:** `churn` (`0` = Retained, `1` = Churned)

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/segzxristo-code/isp-customer-churn-prediction.git](https://github.com/segzxristo-code/isp-customer-churn-prediction.git)
   cd isp-customer-churn-prediction
