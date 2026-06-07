# Walmart Sales Analytics: Unveiling Patterns with Multiple Predictive Models

## Overview
Comparative analysis of multiple regression models to identify key factors 
influencing Walmart weekly sales across 45 stores and 99 departments.
XGBoost emerged as the best predictive model with an R² of 95.49%.

## Tools & Technologies
- Python (Pandas, Numpy, Matplotlib, Seaborn, Scikit-learn)
- Machine Learning (XGBoost, CatBoost, Random Forest, Decision Tree, Gradient Boost)
- GridSearchCV for hyperparameter tuning

## Results
| Model | R² Score |
|-------|----------|
| **XGBoost** | **95.49%** |
| Random Forest | 93.40% |
| CatBoost | 92.82% |
| Decision Tree | 91.66% |
| Gradient Boost | 84.71% |

## Key Findings
- XGBoost outperformed all other models with R² of 95.49%
- Store type, department, and size were key drivers of weekly sales
- Holiday periods showed measurable impact on sales performance
- Multiple factors provided deeper insights into sales drivers than single determinant models

## Files
- `Walmart_Sales_Analytics.ipynb` — Full code including EDA, feature engineering and model comparison

## Dataset
Available on Kaggle: https://www.kaggle.com/datasets/shaliniyuvaraj29/walmart-sales-analytics
