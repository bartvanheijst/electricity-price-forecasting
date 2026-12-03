# Day-ahead electricity price forecasting for the Dutch EPEX market

Code for my Master's thesis (Data Science & Society, Tilburg University, 2026). The thesis compares LEAR (LASSO-Estimated AutoRegressive) and LightGBM for forecasting hourly Dutch day-ahead electricity prices over 2022–2024.

- **Models:** a naive benchmark, LEAR (epftoolbox) and LightGBM. Each model is retrained daily in a walk-forward setup with a rolling window.
- **Feature sets:** A uses the operational forecasts (load, solar, onshore wind and offshore wind). B uses A plus the TTF gas price and the EUA CO2 price.
- **Periods:** validation (tuning) runs from 1 Aug 2022 to 31 Dec 2023. The test set is 2024 and was run only once.
- **Final settings:** LEAR uses a 180-day window. LightGBM uses a 365-day window, random-search trial 17, and the average over 4 seeds.
- **Evaluation:** MAE, RMSE, FSI and rMAE, Diebold-Mariano tests, results per market subgroup, and SHAP for the best model (LightGBM-B).

## Repository structure

```
Data/                 not included (see "Data" below)
  Raw/                downloaded source files
  Processed/          merged dataset, forecasts and result tables (created by the notebooks)
Figures/              all figures used in the thesis
Notebooks/            analysis notebooks
requirements.txt      Python packages and versions
```

## Notebooks (in run order)

| # | Notebook | What it does |
|---|----------|--------------|
| 1 | `Data merging.ipynb` | Reads the raw ENTSO-E and Investing.com files, converts them to hourly values and merges them into `master_dataset.csv` |
| 2 | `Preprocessing.ipynb` | Interpolates missing forecast values and saves `master_dataset_clean.csv` |
| 3 | `Exploratory Data Analysis (EDA).ipynb` | Summary statistics, distributions, correlations, the price time series and the load forecast validation |
| 4 | `Baseline.ipynb` | Naive benchmark forecasts for the validation and test periods |
| 5 | `LEAR.ipynb` | Walk-forward LEAR, window tuning on the validation period and the final test run |
| 6 | `LightGBM.ipynb` | Walk-forward LightGBM, random search on the validation period, a seed check, the final test run and SHAP (SRQ3) |
| 7 | `Evaluation.ipynb` | Test-set accuracy (SRQ1, SRQ2), Diebold-Mariano tests, monthly stability and market subgroups (SRQ4) |
| – | `Load_forecast vs actual check.ipynb` | An early exploratory check. The EDA notebook replaces it, and it is not part of the final pipeline |

The final test-run cells in `LEAR.ipynb` and `LightGBM.ipynb` were run once, after all tuning choices had been fixed on the validation period. Their saved outputs are the results reported in the thesis.

## Data

The data is not included in this repository. It comes from public sources, but Investing.com data may not be redistributed. To run the notebooks, download the files below and save them under these names:

**ENTSO-E Transparency Platform** (bidding zone NL, CSV export, one file per year for 2022, 2023 and 2024):

| Variable | Path |
|----------|------|
| Day-ahead prices | `Data/Raw/Prices/prices_{year}.csv` |
| Day-ahead total load forecast | `Data/Raw/Load/load_{year}.csv` |
| Day-ahead solar forecast | `Data/Raw/Solar/solar_{year}.csv` |
| Day-ahead wind forecast, offshore and onshore | `Data/Raw/Wind/wind_offshore_{year}.csv`, `Data/Raw/Wind/wind_onshore_{year}.csv` |

**Investing.com** (daily historical data, CSV with the `Date` and `Price` columns):

| Variable | Path |
|----------|------|
| Dutch TTF natural gas futures | `Data/Raw/ttf_gas.csv` |
| EUA CO2 emission allowance futures | `Data/Raw/eua_co2.csv` |

Create an empty `Data/Processed/` folder before running the first notebook.

## Installation

The analysis was run with Python 3.11.9.

```
pip install -r requirements.txt
```

epftoolbox is not on PyPI, so `requirements.txt` installs it from its GitHub repository.

## Changes to epftoolbox LEAR

LEAR is used from epftoolbox (Lago et al., 2021) with three technical fixes. None of them changes the model; they only make it run on this dataset:

1. **Columns:** gas and CO2 have one value per day, so their 24 hourly input columns are identical. The LARS algorithm fails on exact duplicates, so each identical column is kept once. The information stays the same.
2. **Scaling:** inputs are scaled with the median and MAD, then asinh. For solar at night the MAD is zero, so the standard deviation is used instead (or 1 if the column is constant).
3. **AIC:** newer scikit-learn versions estimate the noise variance for the AIC with OLS. This fails when there are more inputs (391 or 535) than training days (180). Passing `np.var(y)` explicitly restores the behaviour of the original epftoolbox.

The details are in the comments of `LEAR.ipynb`.

## Reference

Lago, J., Marcjasz, G., De Schutter, B., & Weron, R. (2021). Forecasting day-ahead electricity prices: A review of state-of-the-art algorithms, best practices and an open-access benchmark. *Applied Energy*, 293, 116983.