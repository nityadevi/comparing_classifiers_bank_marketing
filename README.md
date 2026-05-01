# comparing_classifiers_bank_marketing
# Comparing Classifiers on Bank Marketing Dataset

## Overview

This project focuses on predicting whether a customer will subscribe to a term deposit based on a bank marketing campaign dataset from the UCI repository. The goal is to compare the performance of multiple classification models and understand which approach works best for this problem.

## Problem Statement

Given customer and campaign-related features (age, job, balance, contact type, etc.), the objective is to build a model that can predict whether a customer will subscribe to a term deposit (`y = yes/no`). This can help improve targeting and efficiency of future marketing campaigns.

## Dataset

* Source: UCI Machine Learning Repository (Bank Marketing Dataset)
* The dataset contains customer demographics, campaign details, and previous interaction outcomes.
* Target variable: `y` (subscription: yes/no)

## Approach

### 1. Data Preprocessing

* Handled missing/unknown values
* Encoded categorical variables
* Scaled numerical features where required
* Split data into training and testing sets

### 2. Exploratory Data Analysis

* Analyzed distributions of key variables
* Examined relationships between features and target variable
* Identified patterns in customer behavior

### 3. Models Implemented

* K-Nearest Neighbors (KNN)
* Logistic Regression
* Decision Tree Classifier
* Support Vector Machine (SVM)

### 4. Model Evaluation

* Used cross-validation for reliable performance estimation
* Applied grid search for hyperparameter tuning
* Evaluation metric: Accuracy (with consideration for class imbalance)

## Results

* Logistic Regression provided stable and interpretable results
* Decision Trees captured nonlinear patterns but required tuning to avoid overfitting
* KNN performance depended heavily on scaling and choice of neighbors
* SVM performed well but was computationally heavier

## Key Insights

* Certain customer segments show higher likelihood of subscription
* Model-driven targeting can significantly improve campaign efficiency
* Feature importance and coefficients help identify impactful factors

## Recommendations

* Focus marketing efforts on high-probability customer segments
* Use interpretable models (like Logistic Regression) for decision support
* Explore additional features to improve prediction performance

## Next Steps

* Evaluate using additional metrics (ROC-AUC, Precision/Recall)
* Handle class imbalance more explicitly (SMOTE, class weights)
* Try ensemble methods (Random Forest, Gradient Boosting)

## Repository Structure

```
.
├── notebook.ipynb
├── data/
├── README.md
```

## How to Run

1. Open the notebook in Jupyter or Google Colab
2. Ensure dataset path is correct
3. Run all cells

---

This project is part of the Applied Machine Learning coursework and focuses on practical model comparison and business-driven insights.
