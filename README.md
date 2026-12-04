<p align="center"><img src="images/header.svg" alt="Fuel efficiency (MPG) prediction with linear regression" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/fuel-efficiency-regression/blob/main/notebooks/fuel_efficiency_regression.ipynb)

</p>

<h3 align="center">Fuel efficiency (MPG) prediction with linear regression</h3>

Predicting a car's fuel efficiency from engine and body characteristics, and explaining which features drive fuel consumption.

<table align="center"><tr>
<td align="center" width="25%"><h2>🎯<br>0.904</h2><sub>test R²</sub></td>
<td align="center" width="25%"><h2>📉<br>2.27 mpg</h2><sub>test RMSE (baseline 7.35)</sub></td>
<td align="center" width="25%"><h2>🧮<br>5 models</h2><sub>vs a mean baseline</sub></td>
<td align="center" width="25%"><h2>🔁<br>5-fold</h2><sub>cross-validation</sub></td>
</tr></table>

**Dataset:** [Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg) (UCI Machine Learning Repository, CC BY 4.0), 398 cars, 1970–1982. A copy is in `data/auto_mpg.csv`.

**Topics:** data cleaning & imputation · EDA · train/test split · scikit-learn pipelines · linear regression · Ridge & Lasso with cross-validated alpha · polynomial features · log-transformed target · residual analysis · coefficient interpretation · multicollinearity.

## 📊 Results

| Model | CV R² (5-fold) | Test R² | Test RMSE (MPG) | Test MAE (MPG) |
|---|---|---|---|---|
| Baseline (mean) | -0.017 | -0.004 | 7.347 | 5.955 |
| Linear regression | 0.802 | 0.845 | 2.887 | 2.285 |
| Ridge (CV alpha) | 0.802 | 0.845 | 2.885 | 2.274 |
| Lasso (CV alpha) | 0.804 | 0.843 | 2.901 | 2.278 |
| Polynomial (deg 2) + Ridge | 0.860 | 0.904 | 2.267 | 1.705 |
| Polynomial (deg 2) + Ridge, log target | 0.859 | 0.895 | 2.377 | 1.780 |

Best model: **Polynomial (deg 2) + Ridge**. It captures the curved weight–MPG relationship and cuts the error by about 70% compared to the baseline.

<p align="center"><img src="images/residuals.png" alt="Predicted vs actual" width="85%"></p>
## 💡 Key findings
- **Weight** is the strongest driver: about −5.4 MPG per standard deviation (≈850 lb).
- **Model year** adds about +2.9 MPG per standard deviation (≈3.7 years). Newer 1970s cars were much more efficient.
- Engine-size features (cylinders, displacement, horsepower, weight) are highly correlated. Lasso drops the redundant ones, and Ridge keeps the coefficients stable.

<p align="center"><img src="images/coefficients.png" alt="Lasso coefficients" width="85%"></p>
## 🗂️ Repository structure
```
data/auto_mpg.csv                        dataset copy
notebooks/fuel_efficiency_regression.ipynb  full analysis (executed, with outputs)
images/                                  figures used in this README
results/metrics.json                     model metrics
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/fuel-efficiency-regression.git
cd fuel-efficiency-regression
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/fuel_efficiency_regression.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
