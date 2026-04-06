# Household-Energy-Forecasting-ARIMA-Prophet-XGBoost

## Repository Name
Repository name: Household-Energy-Forecasting

## Task Objective
Build a short-term forecasting pipeline for household electricity consumption using the UCI Household Power Consumption dataset. The goal is to compare classical statistical and machine learning forecasting methods on hourly Global Active Power values.

## MY Approach
1. Data ingestion and preprocessing
- Downloaded the compressed dataset directly from UCI.
- Parsed Date and Time into a single datetime index.
- Removed missing values and resampled Global_active_power to hourly averages.

2. Train/test split
- Training period: up to 2009-12-31 23:00:00.
- Testing period: from 2010-01-01 00:00:00 onward.

3. Models implemented
- ARIMA(5,1,0): baseline univariate time-series model.
- Prophet: additive model with yearly and weekly seasonality.
- XGBoost Regressor: supervised approach using lag features and calendar features (hour, day of week, month).

4. Evaluation and visualization
- Metrics: MAE and RMSE.
- Plotted first 200 test hours to visually compare actual vs predicted values.
- Printed a final model comparison summary.

## Results and Findings
Final test performance:
- ARIMA -> MAE: 1.171, RMSE: 1.310
- Prophet -> MAE: 0.590, RMSE: 0.748
- XGBoost -> MAE: 0.338, RMSE: 0.488

Key findings:
- XGBoost achieved the best performance (lowest MAE and RMSE).
- Prophet outperformed ARIMA and captured seasonality better than the ARIMA baseline.
- ARIMA served as a useful benchmark but was less accurate for this nonlinear and seasonal signal.

## Project Files
- Task3.ipynb: full implementation, model training, evaluation, and plots.
- README.md: project overview, methodology, and results.
