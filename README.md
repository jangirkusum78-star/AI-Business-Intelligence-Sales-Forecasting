# AI Business Intelligence: Superstore Sales Forecasting

## Project Overview

This project focuses on developing an AI-powered Business Intelligence solution using historical Superstore sales data. It combines data analysis, time-series forecasting, machine learning techniques, and business intelligence visualization to understand historical sales performance and predict future sales.

The project evaluates multiple time-series forecasting models and uses the forecasting results to support business planning and decision-making. An interactive Excel dashboard is developed to present important business KPIs, sales trends, regional performance, category analysis, and future sales forecasts.

## Project Objectives

- Analyze historical Superstore sales data.
- Perform data cleaning and exploratory data analysis.
- Identify monthly and seasonal sales patterns.
- Develop and compare multiple time-series forecasting models.
- Evaluate forecasting performance using statistical metrics.
- Generate future sales predictions for 2018.
- Build an Excel dashboard to communicate business insights.

## Dataset

The project uses the Sample Superstore dataset.

**Dataset characteristics:**
- 9,994 records
- 21 columns
- Transaction-level sales information
- Historical order dates from 2014 to 2017

Important features include:
- Order Date
- Sales
- Profit
- Category
- Sub-Category
- Region
- State
- Order ID

## Project Workflow

### 1. Data Preparation
- Data loading and inspection
- Missing-value analysis
- Duplicate detection and handling
- Data type conversion
- Data cleaning and preparation

### 2. Exploratory Data Analysis
- Sales and profit analysis
- Category and sub-category performance
- Regional sales analysis
- Monthly sales trends
- Historical business performance

### 3. Time-Series Forecasting

Five forecasting approaches were evaluated:

1. Seasonal Naive Forecasting
2. Holt-Winters Exponential Smoothing
3. ARIMA
4. SARIMA
5. Prophet

Historical sales were aggregated into monthly observations to create a time series containing 48 monthly records from January 2014 to December 2017.

### 4. Model Evaluation

The forecasting models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

### Model Comparison

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Seasonal Naive | 15467.89 | 18985.70 | 24.52% |
| Holt-Winters | 11453.06 | 12541.07 | 22.59% |
| ARIMA | 23450.63 | 27208.45 | 54.11% |
| SARIMA | 13580.18 | 16260.70 | 26.84% |
| Prophet | 11644.26 | 14393.83 | 20.80% |

**Key finding:** Holt-Winters achieved the lowest MAE and RMSE, while Prophet achieved the lowest MAPE.

Holt-Winters was selected for the final forecasting stage based on its overall error performance.

### 5. Future Sales Forecasting

The selected Holt-Winters model was fitted using the complete historical monthly sales series from 2014 to 2017 to generate monthly sales forecasts for 2018.

### 6. Business Intelligence Dashboard

An Excel dashboard was developed to present the analysis and forecasting outcomes.

Dashboard components:
- Total Sales KPI
- Total Profit KPI
- Total Orders KPI
- 2018 Forecast KPI
- Monthly Sales Trend
- Sales by Category
- Sales by Region
- 2017 Actual vs 2018 Forecast comparison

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
- GitHub

## Project Structure

```text
AI-Business-Intelligence-Sales-Forecasting/
│
├── 01_Data/
├── 02_Notebooks/
├── 03_Model_Results/
├── 04_Excel_Dashboard/
├── 05_Documentation/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Business Insights

This project demonstrates how historical sales data can be transformed into useful business intelligence.

The forecasting analysis helps identify:
- Historical sales trends
- Seasonal sales patterns
- Differences in forecasting model performance
- Expected future sales
- Potential support for sales planning and business decisions

## Conclusion

The project integrates data analytics, time-series forecasting, model evaluation, and Excel-based business intelligence into one end-to-end workflow.

By comparing five forecasting approaches, the project identifies Holt-Winters as the selected model for generating the 2018 sales forecast based on MAE and RMSE performance. The Excel dashboard provides a business-friendly view of historical performance and forecasted sales.

## Author
Kusum Jangir

Developed as an end-to-end Data Science and Business Intelligence portfolio project.
