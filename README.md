# Explainable Ensemble Machine Learning for Production Forecasting: Equinor Volve Field

**Status:** In progress. The analysis notebook runs end to end; further write-up is ongoing.

A one-day-ahead oil-rate forecasting study on the public Equinor Volve dataset. Random Forest and XGBoost are trained on daily production records, then opened up with feature importance and SHAP to answer one question:

> **Which production and operating parameters have the greatest influence on machine-learning-based production forecasts?**

## Engineering problem

Standing at the end of day *t-1*, forecast the oil rate of day *t* for each producing well. Every input is known at the end of the previous day (gauge readings, choke settings, previous-day gas and water volumes, field water injection, well age). Same-day gas and water are deliberately excluded because they would leak the answer into the model.

## Data

- Equinor Volve field, daily production sheet (producers and water injectors, 2008 to 2016).
- After cleaning: oil-producing days of the oil-producer wells only.
- The raw file is not included here. See [`data/README.md`](data/README.md) for the source and how to place it.

## Method

1. Clean the data: keep producing days, turn failed gauge zeros and negative water volumes into missing values.
2. Explore: per-well decline, correlations, and a field-level view (oil rate, water injection, water cut).
3. Build the forecasting table (previous-day features, well age, water cut, gas-oil ratio, field water injection).
4. **Time-based split:** the first 80 % of each well's producing life trains the model, the last 20 % tests it. No random shuffling, to avoid near-duplicate days leaking across the split.
5. Baselines: training-average and persistence ("tomorrow equals today").
6. Compare five input sets, then tune Random Forest and XGBoost with `RandomizedSearchCV` and forward-in-time `TimeSeriesSplit`.
7. Explain the models with built-in importance, permutation importance and SHAP.

## Results (test days, unseen by the models)

| Model | R² | MAE (Sm³/day) |
|---|---|---|
| Average baseline | -31.95 | 1183.2 |
| Random Forest | 0.840 | 56.5 |
| XGBoost | 0.877 | 45.4 |
| Persistence (yesterday's oil) | 0.921 | 17.1 |

![Forecast vs actual](figures/03_forecast_vs_actual.png)

Neither ensemble beats persistence for a one-day-ahead forecast of a smoothly declining well. The value of the models here is in explaining what drives the forecast, not in out-forecasting yesterday's rate.

## What drives the forecasts

- **Previous-day gas volume dominates** every method (about 77 to 96 % of importance). Oil and gas are produced together, so this mostly tells the model the well's current production level.
- **Among the measured readings, wellhead pressure and on-stream hours come next** (roughly 2 to 4 % each; their order changes between methods). Wellhead pressure shows a step in its effect near 45 bar. This is a pattern the model learned, not evidence that crossing 45 bar causes more oil.
- Water cut, choke settings, GOR and the temperatures each hold roughly 1 to 3 %, and their order is not stable between methods.
- **Field water injection has a small share** (about 1 % in XGBoost SHAP), but adding it made results noticeably more stable across random seeds.
- Downhole, tubing and annulus pressure matter very little in these data.

![SHAP summary](figures/05_shap_summary.png)

## Limitations

- The file contains operating and production measurements, not reservoir properties (no porosity, permeability or saturation), so the question is answered only for the parameters available.
- The test period is very different from the training period (mean oil rate 324 vs 1,507 Sm³/day), which is a demanding but realistic test.
- Importance and SHAP describe what the model uses, not what the reservoir does.
- Sudden stops cannot be predicted from previous-day data.
- Units are assumed (Sm³/day, bar, °C, %) because they are not stored in the sheet.
- Rates per on-stream hour would likely work better than daily totals; this is a planned improvement.

## Repository structure

```
volve-production-forecasting/
├── README.md
├── requirements.txt
├── .gitignore
├── VOLVE_DATA_LICENCE.txt  # licence of the Equinor Volve data
├── data/
│   └── README.md          # where to get the data file
├── notebooks/
│   └── Volve_XAI_Production_Forecasting.ipynb
├── results/               # CSV tables written by the notebook (re-run check, Dec 2026)
└── figures/               # charts taken from the notebook's own outputs
```

## How to reproduce

```bash
git clone https://github.com/568kenneth/volve-production-forecasting.git
cd volve-production-forecasting
python -m venv .venv
# Windows: .venv\Scripts\activate     Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
# download the data file and place it in data/ (see data/README.md)
jupyter lab notebooks/Volve_XAI_Production_Forecasting.ipynb
```

Run all cells (about 3 minutes). A fixed random seed (42) is used; the test-set scores reproduced exactly on a clean re-run, while small importance percentages can shift slightly between runs. Tables and fitted models are written to an `outputs/` folder, which Git ignores.

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, SHAP, Matplotlib, Jupyter.

## Data acknowledgement

Production data: Equinor Volve dataset. Data publisher: Equinor ASA. Data owners: Equinor (operator), ExxonMobil (partner), Bayerngas (partner) and the Norwegian Petroleum Directorate (NPD). The data is published under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 licence (https://creativecommons.org/licenses/by-nc-sa/4.0/); see [`VOLVE_DATA_LICENCE.txt`](VOLVE_DATA_LICENCE.txt). The data is provided "as is". The raw data file is not redistributed in this repository.

## Licence

Source code: MIT Licence (see `LICENSE`), limited to the code only.

Volve data and everything derived from it (`results/`, `figures/`, notebook outputs): CC BY-NC-SA 4.0, credit Equinor, non-commercial use, no resale (see `VOLVE_DATA_LICENCE.txt`).

## Author

Eburison Kenneth, BSc Petroleum Engineering, KNUST.
