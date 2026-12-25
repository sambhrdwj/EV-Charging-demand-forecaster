# Urban EV Charging Station Demand & Peak-Load Forecaster

End-to-end hourly EV charging demand forecasting pipeline built on Caltech ACN-Data session logs (`2019-10-15` to `2020-01-13`) using Pandas, Scikit-Learn, XGBoost, and Matplotlib in Jupyter Notebook.

## Pipeline & Results
- **Cleaning & Resampling:** Cleaned **2,181 / 2,184** sessions, converted timestamps to `America/Los_Angeles`, and allocated energy via interval overlap into a gap-free `2,173 x 51` hourly station grid (`110,823` rows in long format).
- **Feature Engineering:** Calendar features (`hour`, `dayofweek`, `is_weekend`, `hour_sin`, `hour_cos`), station-grouped lags (`1h`, `2h`, `3h`, `6h`, `24h`, `168h`), `shift(1)`-guarded rolling stats (`roll_mean_3h`, `roll_mean_24h`, `roll_max_24h`, `roll_std_24h`), and categorical `station_cat`.
- **Chronological Split (75-Day Train / 15-Day Test):**
  - `lag_168h` baseline: **0.7690 kWh** RMSE (`0.1385` MAE)
  - `lag_24h` baseline: **0.8211 kWh** RMSE (`0.1674` MAE)
  - `XGBoost v1`: **0.3806 kWh** RMSE (`0.0852` MAE, `0.6903` weekday 8–14h peak RMSE)
  - `XGBoost v2`: **0.3758 kWh** RMSE (`0.0865` MAE, `0.6813` weekday 8–14h peak RMSE)

## Saved Artifacts & Figures
- Model bundle: `models/xgb_ev_demand_v2.joblib`
- Plots: `reports/figures/weekday_vs_weekend_profile.png`, `reports/figures/top20_stations_hour_heatmap.png`, `reports/figures/actual_vs_pred_2-39-139-28.png`
