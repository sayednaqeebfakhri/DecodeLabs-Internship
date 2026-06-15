# Project 1: Data Understanding & Preprocessing

## 📌 Overview

Project 1 establishes the foundational data pipeline for fraud detection. It focuses on understanding the raw transaction data, identifying data quality issues, and preparing a clean dataset for machine learning.

## 🎯 Objectives

- Understand feature distributions and class imbalance
- Identify and handle missing values
- Perform basic statistical analysis
- [Add missing objective here - e.g., "Visualize feature correlations" or "Detect outliers"]

## 📊 Dataset Analysis

[Add dataset statistics, missing value analysis, feature distributions, etc.]

## ⚠️ Data Quality Issues Identified

[List issues found during preprocessing]

# Project 2: Fraud Detection Pipeline (Supervised Learning)

## 📌 Overview

Builds a fraud detection system using SMOTE to handle class imbalance (0.17% fraud). Trains Logistic Regression and Random Forest models. Evaluates using Precision, Recall, and ROC-AUC only (no Accuracy).

## 🎯 Objectives

- Handle imbalance using SMOTE (synthetic sampling, not duplication)
- Train Logistic Regression and Random Forest
- Build leak-free pipelines with `imblearn.pipeline.Pipeline`
- Evaluate using Precision, Recall, ROC-AUC only

## 📊 Dataset

| Property           | Value              |
| ------------------ | ------------------ |
| Total Transactions | 284,807            |
| Legitimate         | 99.83%             |
| Fraudulent         | 0.17%              |
| Train/Test Split   | 80/20 (stratified) |

## 📈 Model Performance

| Model                       | Precision | Recall | ROC-AUC |
| --------------------------- | --------- | ------ | ------- |
| Logistic Regression + SMOTE | 0.089     | 0.882  | 0.977   |
| Random Forest + SMOTE       | 0.132     | 0.823  | 0.985   |

**Best Model:** Random Forest (ROC-AUC: 0.985)

## ⚠️ Critical Rules

- [x] Train/test split BEFORE any preprocessing
- [x] SMOTE only inside cross-validation folds
- [x] Used `imblearn.pipeline.Pipeline` (not sklearn)
- [x] Accuracy metric discarded
- [x] No scaling for Random Forest
