# Oslo City Bike next-hour forecasts

The hand-in notebook compares a random forest, Lasso regression, and a shallow decision tree for predicting departures from each eligible station in the next hour. All three train on 2023–2024 and evaluate on 2025 in Europe/Oslo time.

## Run the Jupyter notebook

The notebook contains all the Python code for preparing the shared features, fitting the models, evaluating predictions, and drawing the Matplotlib chart. It reads four data files:

- `master2023.csv`
- `master2024.csv`
- `master2025.csv`
- `weather_2023_2025.csv`

The three trip CSVs are in the `Bysykkel-ML-Exam` repository root. The weather CSV sits beside the notebook in `oslo_bike_rf`. Git ignores the master CSV and Excel files, so they are available locally. For a portable copy, put the four required CSVs beside the notebook.

Open a terminal in the notebook's folder and run these commands with Python 3.11 or 3.12:

```powershell
python -m pip install -r requirements.txt
python -m notebook oslo_bike_model_comparison.ipynb
```

Select **Run All** in Jupyter.

The individual model notebooks remain available. [Random forest notebook](oslo_bike_random_forest.ipynb) · [Lasso regression notebook](oslo_bike_lasso_regression.ipynb)

## How the backtest works

- **Forecast hours.** Count recorded rental starts within each hour from 05:00 to 01:00 local time. At each cutoff, include stations seen in an arrival or departure in the previous 28 days.
- **Inputs.** Use station coordinates, local hour, weekday, month, public holidays, daylight minutes, lagged weather observations, and demand history. Demand history includes recent departures, typical demand for the same weekday and hour, and prior winter patterns.
- **Holdout.** Model fitting uses 2023–2024. The demand-history features for each 2025 forecast use only observations before that hour.

## 2025 results

MAE and RMSE are measured in departures per eligible station-hour.

| Metric | Random forest | Lasso | Shallow decision tree | Historical average |
|---|---:|---:|---:|---:|
| MAE | 0.539 | 0.553 | 0.553 | 0.657 |
| RMSE | 0.925 | 0.947 | 0.956 | 1.090 |

All three models scored the same 1,896,235 station-hours across 7,300 opening hours.

The forecasts estimate recorded rentals. Evaluating availability or van savings would also require station inventory and operations data.

## Data sources

- Trip records and opening hours come from Oslo City Bike. [Historical trip data](https://oslobysykkel.no/en/open-data/historical) · [Operator opening hours](https://intercom.help/oslo-bysykkel/en/articles/2458698-how-long-are-the-stations-open)
- Weather observations come from the Norwegian Meteorological Institute's Oslo–Blindern station SN18700. [Frost](https://frost.met.no/index.html) · [Observation time conventions](https://frost.met.no/concepts2.html)
- Holiday dates follow the Nordic Council's published list. [Norwegian public holidays](https://www.norden.org/en/info-norden/public-holidays-norway)
