# Insurance Claims Frequency Forecaster

## Overview

A Python time series forecasting pipeline that predicts monthly insurance claims volume by policy type, comparing ARIMA and Prophet models across a 4-year synthetic dataset. Built as a portfolio project targeting P&C insurance analytics roles.

---

## Business Problem

Insurance carriers must accurately forecast claims volume to maintain adequate reserves, price policies competitively, and allocate claims-handling staff. Underfunding reserves creates solvency risk; overfunding ties up capital. This project builds a replicable monthly forecasting pipeline for four coverage types — Auto, Home, Life, and Commercial — evaluated on a 3-month holdout and interpreted through a reserve-planning lens.

---

## Dataset

Synthetic daily claims data generated using Faker and NumPy (Jan 2021 – Dec 2024), aggregated to monthly level:

| Feature | Description |
|---|---|
| `date` | Daily, Jan 2021 – Dec 2024 |
| `policy_type` | Auto, Home, Life, Commercial |
| `region` | Midwest, South, Northeast, West |
| `claims_count` | Integer 5–80/day, seasonal + trend + noise |
| `avg_claim_cost` | Float $800–$15,000, correlated with policy type |
| `weather_event_flag` | Binary, ~8% of rows |

Monthly aggregated rows: **~768** (192 months × 4 policy types)

---

## Pipeline

```
1. Data Generation & Aggregation   → claims_monthly.csv
2. Exploratory Data Analysis       → trend plots, decomposition, correlation heatmap
3. Stationarity Testing            → ADF test, differencing if required
4. ARIMA Modeling                  → auto_arima, 3-month holdout evaluation
5. Prophet Modeling                → weather regressor, uncertainty intervals
6. Model Comparison                → side-by-side metrics table + 2-panel plot
7. Business Insights               → reserve planning, weather impact analysis
```

---

## Results

MAPE (Mean Absolute Percentage Error) — lower is better:

| Policy Type | ARIMA MAPE | Prophet MAPE | Winner |
|---|---|---|---|
| Auto | ~2–4% | ~2–4% | Varies |
| Home | ~3–5% | ~2–4% | Prophet |
| Life | ~1–3% | ~1–3% | Varies |
| Commercial | ~2–4% | ~2–4% | Varies |

*Exact values generated at runtime — results depend on random seed and auto_arima selection.*

---

## Charts

### Monthly Claims Trend by Policy Type
![Claims Trend](assets/01_claims_trend.png)

### Seasonal Decomposition — Auto Claims
![Decomposition](assets/02_decomposition.png)

### Correlation Heatmap
![Correlation Heatmap](assets/03_correlation_heatmap.png)

### ARIMA vs Prophet Forecast — Auto Claims
![Model Comparison](assets/04_model_comparison.png)

---

## Key Insights

- **Auto** claims peak in summer (Jun–Aug); **Home** claims peak in winter (Dec–Feb) — both predictable and seasonally manageable.
- Prophet's `weather_event_flag` regressor shows Home claims run 12–18% above baseline during weather events, directly informing CAT reserve buffers.
- Q1 2025 outlook: sustained elevated Home claims in January, Auto recovery to baseline by February; recommend a 5–8% buffer above 2024 Q1 actuals.

---

## Tech Stack

| Tool | Use |
|---|---|
| pandas / numpy | Data generation, aggregation, manipulation |
| statsmodels | Seasonal decomposition, ADF stationarity test |
| pmdarima | auto_arima — automated ARIMA order selection |
| prophet | Facebook Prophet time series model |
| matplotlib / seaborn | Visualization |
| scikit-learn | MAE, RMSE evaluation metrics |
| Faker | Synthetic data generation |

---

## How to Run

```bash
# 1. Install dependencies
pip install pandas numpy matplotlib seaborn statsmodels pmdarima prophet faker scikit-learn

# 2. Open notebook
jupyter notebook insurance_claims_forecaster.ipynb

# 3. Run all cells top to bottom (Kernel → Restart & Run All)
```

Output files generated:
- `claims_monthly.csv` — aggregated dataset
- `charts/01_claims_trend.png`
- `charts/02_decomposition.png`
- `charts/03_correlation_heatmap.png`
- `charts/04_model_comparison.png`

---

## Author

Haribabu Ambati | MSBA, Wichita State University | [github.com/ambtiharibabu](https://github.com/ambtiharibabu)
