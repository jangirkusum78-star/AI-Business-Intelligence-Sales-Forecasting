# AI Business Intelligence – Superstore Sales Forecasting

## Project Overview

This project focuses on building an AI-driven Business Intelligence solution using the Sample Superstore dataset.

The objective is to analyze historical sales performance, identify sales trends and seasonal patterns, compare different time-series forecasting models, and predict future sales.

The project combines Python-based data analysis and forecasting with Microsoft Excel dashboard visualization to convert historical business data into meaningful insights.

## Dataset

The project uses the Sample Superstore dataset.

- Total records: 9,994
- Total columns: 21
- Historical period: 2014–2017
- Data type: Retail transaction-level sales data

Important columns include Order Date, Sales, Profit, Order ID, Category, Sub-Category, Region, and State.

## Project Workflow

### 1. Data Preparation
- Loaded and inspected the dataset.
- Checked missing values and duplicate records.
- Performed data cleaning and preprocessing.
- Prepared data for exploratory analysis and forecasting.

### 2. Exploratory Data Analysis
- Analyzed sales and profit.
- Examined category and sub-category performance.
- Explored regional sales distribution.
- Analyzed monthly sales trends.

### 3. Time-Series Forecasting

Monthly sales data was created from the historical transaction records, resulting in 48 monthly observations from January 2014 to December 2017.

The following forecasting approaches were evaluated:

1. Seasonal Naive
2. Holt-Winters Exponential Smoothing
3. ARIMA
4. SARIMA
5. Prophet

### 4. Model Evaluation

The models were evaluated using a 2017 testing period.

Evaluation metrics:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Seasonal Naive | 15467.89 | 18985.70 | 24.52% |
| Holt-Winters | 11453.06 | 12541.07 | 22.59% |
| ARIMA | 23450.63 | 27208.45 | 54.11% |
| SARIMA | 13580.18 | 16260.70 | 26.84% |
| Prophet | 11644.26 | 14393.83 | 20.80% |

**Model comparison findings:**
- Holt-Winters achieved the lowest MAE and RMSE.
- Prophet achieved the lowest MAPE.
- Holt-Winters was selected for the final forecasting stage based on its overall error performance.

### 5. Future Sales Forecasting

The selected Holt-Winters model was fitted using the complete historical monthly sales data from 2014–2017.

It generated monthly sales forecasts for January–December 2018.

### 6. Excel Business Intelligence Dashboard

An Excel dashboard was created using the exported CSV files.

Dashboard components:
- Total Sales
- Total Profit
- Total Orders
- 2018 Forecast
- Monthly Sales Trend
- Sales by Category
- Sales by Region
- 2017 Actual vs 2018 Forecast

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Prophet
- Scikit-learn
- Microsoft Excel

## Repository Structure

```text
AI-Business-Intelligence-Sales-Forecasting/
│
├── data/
│   ├── sales_data.csv
│   ├── monthly_sales.csv
│   └── forecast_2018.csv
│
├── notebook/
│   └── AI_Business_Intelligence.ipynb
│
├── dashboard/
│   └── Sales_Forecasting_Dashboard.xlsx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Conclusion

This project demonstrates an end-to-end Business Intelligence workflow, combining data cleaning, exploratory analysis, time-series forecasting, model evaluation, and Excel dashboard development.

The comparison of five forecasting approaches helped identify Holt-Winters as the selected model for the 2018 sales forecast based on MAE and RMSE performance.

The final Excel dashboard presents historical business performance and forecast results in an accessible visual format.
