# Forecasting Methodology

## 1. Time-Series Preparation

The transaction-level sales data was aggregated into monthly total sales.

The resulting historical time series contains 48 monthly observations, covering January 2014 through December 2017.

The year 2017 was used as the testing period for model evaluation.

## 2. Forecasting Models

### Seasonal Naive

A baseline forecasting approach that uses sales from the corresponding previous seasonal period as the prediction.

### Holt-Winters Exponential Smoothing

An exponential smoothing method that models level, trend, and seasonality.

The selected final configuration used:
- Additive trend
- Additive seasonality

### ARIMA

AutoRegressive Integrated Moving Average models use autoregression, differencing, and moving averages to model time-series patterns.

The evaluated configuration was ARIMA(1,1,1).

### SARIMA

Seasonal ARIMA extends ARIMA by including seasonal autoregressive, differencing, and moving-average components.

The evaluated configuration was SARIMA(1,1,1)(1,1,1,12).

### Prophet

Prophet is a forecasting approach that models time-series trends and seasonal patterns.

## 3. Model Evaluation Metrics

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted values.

### Root Mean Squared Error (RMSE)

Measures prediction errors while penalizing larger errors more strongly.

### Mean Absolute Percentage Error (MAPE)

Measures average absolute percentage prediction error.

## 4. Evaluation Results

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Seasonal Naive | 15467.89 | 18985.70 | 24.52% |
| Holt-Winters | 11453.06 | 12541.07 | 22.59% |
| ARIMA | 23450.63 | 27208.45 | 54.11% |
| SARIMA | 13580.18 | 16260.70 | 26.84% |
| Prophet | 11644.26 | 14393.83 | 20.80% |

## 5. Model Selection

Holt-Winters produced the lowest MAE and RMSE among the evaluated models. Prophet produced the lowest MAPE.

Holt-Winters was selected for the final forecasting stage based on its overall error performance.

## 6. Final Forecast

After model evaluation, the Holt-Winters model was fitted on the full historical monthly sales series covering 2014–2017.

The fitted model generated monthly sales predictions for January–December 2018.

## 7. Important Note

The 2017 test-period evaluation and the final 2018 forecast are separate stages.

The evaluation results measure model performance on the held-out period. The final model uses the complete historical series to generate future predictions.
