# Heart Disease Dataset Analysis

## Overview  
This project explores the **Heart Disease Dataset** (from Kaggle) to understand patient health patterns and identify key factors linked to heart disease. The dataset consists of **1025 records** with **14 columns** (13 medical features plus 1 target label).

Dataset source: [Kaggle – Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)

## Objectives  
- Describe dataset features  
- Conduct exploratory data analysis (EDA)  
- Examine patient distribution by target class and key variables  
- Identify top features correlated with heart disease  
- Provide initial insights and suggestions for further modeling

## Dataset Summary  
- **Rows**: 1025  
- **Columns**: 14 (13 features + target)  
- **Target variable**:  
  - `0` = No heart disease (499 patients)  
  - `1` = Heart disease (526 patients)

### Selected Features  
- `age`: Patient’s age  
- `sex`: Gender (0 = female, 1 = male)  
- `cp`: Chest pain type (0–3)  
- `trestbps`: Resting blood pressure (mmHg)  
- `chol`: Serum cholesterol (mg/dl)  
- `thalach`: Maximum heart rate achieved  
- `oldpeak`: ST depression induced by exercise

## Analysis Conducted  
1. Dataset dimensions and data types  
2. Distribution of the target classes (balanced: 526 vs 499)  
3. Descriptive statistics (eg. mean age: 54, mean cholesterol: 246 mg/dl)  
4. Histogram of age distribution  
5. Correlation heatmap to highlight key features

## Key Insights  
- Majority of patients fall in the 40–60 age range  
- Features heavily correlated with heart disease include `cp`, `thalach`, and `oldpeak`  
- The balanced class distribution is favorable for classification models

## Next Steps  
- Build classification models (Logistic Regression, Random Forest, SVM)  
- Evaluate using accuracy, F1-score, and confusion matrix  
- Explore feature selection and class-balancing techniques
