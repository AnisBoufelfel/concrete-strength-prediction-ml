# Concrete Compressive Strength Prediction (v1)

End-to-end machine learning workflow in Python to predict concrete compressive strength (MPa) from mix ingredients and curing age, built as a foundation for downstream BI reporting.

## Overview
- **Dataset:** UCI Concrete Compressive Strength Dataset (1,030 samples).
- **Feature Engineering:** Added a domain-inspired water-to-cement ratio (`wc_ratio = water / cement`) alongside mix components and age.
- **Models & Split:** 80/20 train/test split (`random_state=42`) comparing a `LinearRegression` baseline against a 300-tree `RandomForestRegressor`.
- **Reporting Exports:** Designed to export prediction and feature-importance CSV files for Power BI dashboards.

## Key Results (Test Set)
| Model | R² | RMSE (MPa) | MAE (MPa) |
| :--- | :---: | :---: | :---: |
| Linear Regression (Baseline) | 0.6326 | 9.73 | 7.64 |
| Random Forest Regressor (300 trees) | 0.8875 | 5.38 | 3.70 |

## Repository Contents
- `Concrete_Compressive_Strength_Prediction_Using_Machine_Learning.ipynb` — Exploratory analysis, modeling, evaluation, and export workflow.
- Power BI export CSVs (if uploaded) — Prediction errors and feature importances for dashboarding.

## Limitations & Roadmap (v2)
- **Overfitting check:** Tree training metrics are noticeably higher than test metrics on this dataset size; planned `v2` updates include 5-fold cross-validation, division-by-zero guards on `wc_ratio`, pipeline encapsulation, gradient-boosting comparisons, and error slicing by curing age.
- **Duplicate mixes:** Standard random splitting may place similar mix designs across train and test sets.
## Dataset
`Concrete_Readme.txt` — Notes and citation for the UCI Concrete Compressive Strength dataset (1,030 samples, Prof. I-Cheng Yeh)[cite: 4].
## How to Run
```bash
pip install -r requirements.txt
