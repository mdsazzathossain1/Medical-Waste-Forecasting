# Medical-Waste-Forecasting
This project forecasts monthly medical waste for five targets:  Infectious Waste (Kg), Recyclable Waste (kg), Sharp Waste (Kg), Others (kg), General Waste (kg)\
Below is each logical section, what it does, and what to tweak.\

1) Data loading & cleaning\

Reads Excel file (originally '/kaggle/input/anzandata6/Corrected_Monthly-Data.xlsx'), creates a monthly Date index from 2016-01 to 2023-12.\

Drops Year and Month columns, keeping Date + 5 targets.\

Preps numeric frame for modeling.\

Change if needed: update file path once you move data to data/Corrected_Monthly-Data.xlsx.\

2) EDA (exploratory analysis)\

Histograms + Boxplots for every numeric column (shape, outliers).\

Pairplot (quick relationships view).\

Correlation heatmap → saved as correlation_heatmap.png.\

Outputs: visual sanity checks, correlations\

3) Baselines & classical ML\
3.1 Linear Regression (multi-output baseline)\

Simple benchmark on all 5 targets together.

Reports MSE, MAE, R² per target.\

Why keep it: gives you a fast, transparent baseline.\

3.2 SVR (Support Vector Regressor) with GridSearchCV\

Scales data with MinMaxScaler.\

Trains one SVR per target with a parameter grid (C, epsilon, gamma).\

Iterative 72-month forecast (generates future values step-by-step).\

Plots historical vs. SVR predictions; prints metrics.\

Where to tweak: widen/narrow the grid; adjust forecast horizon (currently 72 months).\

3.3 Random Forest Regressor (multi-output) with GridSearchCV\

Uses RandomForestRegressor on all 5 targets at once.\

Grid search for core hyperparameters; metrics + plots similar to SVR.\

When to prefer: non-linear relations, decent performance with fewer assumptions.\

4) LSTM (deep learning baseline)\

Two LSTM layers (50 units each) + Dropout(0.2), Adam(1e-3), EarlyStopping(patience=10).\

Scales inputs to [0,1]; uses sliding windows with time_steps = 40.\

72-step autoregressive forecast loop; applies a growth-floor rule so future steps don’t collapse unrealistically.\

Produces line and bar plots; compares to history.\

Tweak: time_steps, epochs (max 1000), batch size, architecture depth.\

5) Exports\

Forecasts saved to forecasted_data.csv.\

Heatmap saved to correlation_heatmap.png.

Multiple figures displayed (history vs. forecast; bar charts by month).
