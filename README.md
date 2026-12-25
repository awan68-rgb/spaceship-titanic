# Spaceship Titanic (Kaggle)

Predicting which passengers were transported to another dimension,
following the CRISP-DM process.

## Workflow
1. Business Understanding
2. Data Understanding
3. Data Preparation (imputation and feature engineering)
4. Modeling (Logistic Regression, Random Forest, LightGBM, XGBoost, CatBoost)
5. Evaluation
6. Deployment (Kaggle submission)

## Results (5-fold StratifiedGroupKFold)
| Model | CV Accuracy |
|---|---|
| Ensemble (LightGBM + XGBoost + CatBoost) | 0.8130 |
| CatBoost | 0.8127 |
| LightGBM | 0.8111 |
| XGBoost | 0.8089 |
| Random Forest | 0.8032 |
| Logistic Regression | 0.7939 |

## Tools
Python, pandas, NumPy, scikit-learn, LightGBM, XGBoost, CatBoost,
Matplotlib, seaborn

## Data
[Kaggle: Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic)
