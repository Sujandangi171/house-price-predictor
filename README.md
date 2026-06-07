# House Price Predictor — Linear Regression

## Problem Statement
Predict median house prices in California districts
based on demographic and geographic features.

## Dataset
California Housing (sklearn) — 20,640 samples, 8 features.
Target: median house value in $100k units.

## Approach
1. EDA — correlation analysis, distribution plots
2. Preprocessing — StandardScaler, train/test split (80/20)
3. Simple LR — MedInc only (baseline)
4. Multiple LR — all 8 features
5. Evaluation — MAE, RMSE, R² on test set

## Results
| Model                     | R²   | RMSE | MAE  |
|---------------------------|------|------|------|
| Simple LR (MedInc only)   | 0.46 | 0.84 | 0.63 |
| Multiple LR (all features)| 0.58 | 0.75 | 0.53 |

## Key Findings
- MedInc is the strongest single predictor (r = 0.69)
- Adding all features improved R² by ~30% over the baseline
- Residuals show slight heteroscedasticity at high price values
- Latitude/longitude coefficients confirm geographic price patterns

## Visualizations
![Actual vs Predicted](images/actual_vs_predicted.png)
![Correlation Heatmap](images/correlation_heatmap.png)
![Residuals](images/residuals.png)

## How to Run
pip install -r requirements.txt
notebook notebooks/house_price_predictor.ipynb

## Tech Stack
Python · NumPy · Pandas · Scikit-learn · Matplotlib · Seaborn