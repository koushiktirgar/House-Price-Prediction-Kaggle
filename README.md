# House Price Prediction (Kaggle Competition)

## Problem Statement
The objective of this project is to predict the final sale price (`SalePrice`) of residential homes based on various property features. Accurate price prediction helps buyers, sellers, and real estate stakeholders make data-driven valuation decisions.

This notebook benchmarks multiple regression algorithms on both unscaled and scaled feature sets to identify the best-performing model and generate a Kaggle-ready submission file.

## Dataset Description
- Source: Kaggle House Prices - Advanced Regression Techniques
- Target Variable: `SalePrice`
- Test Predictions Output: `submission.csv` with 1,459 rows and 2 columns (`Id`, `SalePrice`) with 0 missing values.

## Models Used
A total of 11 regression model configurations were trained and evaluated across unscaled and scaled data:
- Linear Regression (Unscaled and Scaled)
- Lasso Regression (Unscaled and Scaled)
- Ridge Regression (Unscaled and Scaled)
- Decision Tree Regressor (Unscaled and Scaled)
- Random Forest Regressor (Unscaled and Scaled)
- Polynomial Regression (Degree = 2)

## Model Performance

| Model | R2 Score | RMSE | MAE |
| :--- | :---: | :---: | :---: |
| Random Forest | 0.8926 | 28703.94 | 17367.21 |
| Random Forest (Scaled) | 0.8923 | 28740.51 | 17408.11 |
| Polynomial (Deg=2) | 0.8714 | 31407.71 | 19703.75 |
| Ridge Regression | 0.8504 | 33872.20 | 20815.66 |
| Ridge (Scaled) | 0.8503 | 33880.59 | 20840.47 |
| Lasso Regression | 0.8503 | 33881.40 | 20845.34 |
| Lasso (Scaled) | 0.8503 | 33882.36 | 20846.58 |
| Linear (Scaled) | 0.8503 | 33882.41 | 20848.48 |
| Linear Regression | 0.8503 | 33882.41 | 20848.48 |
| Decision Tree (Scaled) | 0.7775 | 41307.30 | 26822.52 |
| Decision Tree | 0.7300 | 45510.58 | 29128.02 |

## Evaluation
Models were evaluated and compared using the following regression metrics:
- **R2 Score** (higher is better)
- **Root Mean Squared Error (RMSE)** (lower is better)
- **Mean Absolute Error (MAE)** (lower is better)

Visual comparison bar plots were generated for R2 Score, RMSE, and MAE using `matplotlib` and `seaborn` to compare performance across all 11 models.

## Best Model
- **Selected Model:** Random Forest Regressor (`rf_model`)
- **R2 Score:** 0.892584
- **RMSE:** 28703.94
- **MAE:** 17367.21

The unscaled Random Forest model outperformed all linear, regularized, polynomial, and single decision tree models. It was used to generate predictions on the test dataset and export `submission.csv`.

## Conclusion
Ensemble modeling with Random Forest provided the strongest generalization and lowest prediction error among the evaluated algorithms, significantly improving over a single Decision Tree (R2: 0.7300 vs 0.8926) and standard Linear Regression (R2: 0.8503 vs 0.8926). The final `submission.csv` file contains all 1,459 test predictions formatted according to Kaggle requirements with no missing values.
