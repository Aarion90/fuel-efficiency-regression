# Fuel efficiency (MPG) prediction with linear regression

Predicting a car's fuel efficiency from engine and body characteristics, and explaining which features drive fuel consumption.

**Dataset:** [Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg) (UCI Machine Learning Repository, CC BY 4.0), 398 cars, 1970–1982. A copy is in `data/auto_mpg.csv`.

**Topics:** data cleaning & imputation · EDA · train/test split · scikit-learn pipelines · linear regression · Ridge & Lasso with cross-validated alpha · polynomial features · log-transformed target · residual analysis · coefficient interpretation · multicollinearity.

## Results

| Model | CV R² (5-fold) | Test R² | Test RMSE (MPG) | Test MAE (MPG) |
|---|---|---|---|---|
| Baseline (mean) | -0.017 | -0.004 | 7.347 | 5.955 |
| Linear regression | 0.802 | 0.845 | 2.887 | 2.285 |
| Ridge (CV alpha) | 0.802 | 0.845 | 2.885 | 2.274 |
| Lasso (CV alpha) | 0.804 | 0.843 | 2.901 | 2.278 |
| Polynomial (deg 2) + Ridge | 0.860 | 0.904 | 2.267 | 1.705 |
| Polynomial (deg 2) + Ridge, log target | 0.859 | 0.895 | 2.377 | 1.780 |

Best model: **Polynomial (deg 2) + Ridge**. It captures the curved weight–MPG relationship and cuts the error by about 70% compared to the baseline.

![Predicted vs actual](images/residuals.png)

## Key findings
- **Weight** is the strongest driver: about −5.4 MPG per standard deviation (≈850 lb).
- **Model year** adds about +2.9 MPG per standard deviation (≈3.7 years). Newer 1970s cars were much more efficient.
- Engine-size features (cylinders, displacement, horsepower, weight) are highly correlated. Lasso drops the redundant ones, and Ridge keeps the coefficients stable.

![Lasso coefficients](images/coefficients.png)

## Repository structure
```
data/auto_mpg.csv                        dataset copy
notebooks/fuel_efficiency_regression.ipynb  full analysis (executed, with outputs)
images/                                  figures used in this README
results/metrics.json                     model metrics
```

## Run it

```bash
git clone https://github.com/Aarion90/fuel-efficiency-regression.git
cd fuel-efficiency-regression
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/fuel_efficiency_regression.ipynb
```

---
*Built while attending the AI Engineering Bootcamp at Big Blue Data Academy — an independent practice project on a public dataset.*
*Author: Angelos Stavrakoglou · [LinkedIn](https://www.linkedin.com/in/angelos-stavrakoglou-768286411) · [GitHub](https://github.com/Aarion90) · License: MIT*
