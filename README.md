# SolarMon – Solar Forecasting & Performance Monitoring

🌐 **Live:** [solarmon.nl](https://solarmon.nl)

SolarMon estimates how much electricity a solar PV system **should** produce given the weather. It compares that with the actual output and raises an alert when the gap is real and persists.

> Built at **Hypha Energy**. The source code is private; this repository is a project overview.

## Results

| | |
|---|---|
| Generation model (2025 held-out year) | R² 0.835, MAE 6.7% of capacity |
| Fault detection | 83.1% recall at a 3.04% false-alarm rate |
| 12-month forecast backtest | 2.9% annual error for a site with a year of meter readings |

The baseline comparison (expanding-window CV, 2021–2023) shows why the model is worth its complexity:

| Model | R² | MAE |
|---|---|---|
| Constant mean | −0.003 | 0.228 |
| Linear regression on irradiance | 0.710 | 0.102 |
| **XGBoost** | **0.791** | **0.072** |

## What it does

- **Expected generation:** an XGBoost model on hourly solar generation and NASA POWER weather data. The current version combines a pvlib physics baseline with an XGBoost correction factor.
- **Anomaly detection:** groups persistent underperformance into alerts instead of flagging single bad hours.
- **Forecasting:** a 12-month P10/P50/P90 forecast built from ten past weather years.
- **Dashboard:** a Streamlit site estimate with maps, site comparison and PDF reports.
- **AI assistant (prototype):** an Azure AI Foundry agent that explains dashboard metrics and checks numeric claims against calculated values.

## Data

- **Training:** DKA Solar Centre, Alice Springs. 38 arrays, hourly data for 2020–2025. The data is not redistributed, per its licence.
- **Weather:** NASA POWER satellite reanalysis.

## Tech stack

Python · pandas · XGBoost · pvlib · FastAPI · Streamlit · PostgreSQL · Docker · Azure Container Apps · Azure AI Foundry
