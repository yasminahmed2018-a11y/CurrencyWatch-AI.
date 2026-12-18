# CurrencyWatch-AI.
# CurrencyWatch AI
### USD/EGP Exchange Rate Forecasting & Analysis

## Project Overview

CurrencyWatch AI is a time-series analysis and forecasting project that examines the historical movement of the US Dollar against the Egyptian Pound (USD/EGP).

Using historical official exchange rate data published by the Central Bank of Egypt (CBE), the project explores exchange rate trends, volatility, feature engineering, and predictive modelling.

The main objective is to evaluate whether machine learning and statistical time-series models can improve short-term exchange rate forecasts compared with a simple baseline.

## Dataset

- **Source:** Central Bank of Egypt (CBE) – Official Exchange Rates.
- **Currency:** US Dollar (USD).
- **Period:** January 2016 – December 2026.
- **Observations:** 2,663.
- **Variables:** Date, Currency, USD Buy Rate, USD Sell Rate.

A midpoint exchange rate was calculated using:

`USD_Mid = (USD_Buy + USD_Sell) / 2`

## Project Workflow

### 1. Data Cleaning & Preparation
- Corrected column names and data types.
- Converted dates into datetime format.
- Converted exchange rate columns into numeric values.
- Sorted observations chronologically.
- Checked for missing values and duplicate dates.
- Created the midpoint exchange rate.

### 2. Exploratory Data Analysis (EDA)
- Examined historical exchange rate trends.
- Analysed annual exchange rate statistics.
- Investigated changes in the exchange rate over time.
- Examined exchange rate movements and volatility.

### 3. Feature Engineering

Created time-series features to capture historical patterns:

- Daily percentage changes.
- Absolute exchange rate changes.
- Lag features (1, 2, 3, 5, and 10 observations).
- Moving averages (5, 10, and 20 observations).
- Rolling volatility measures.
- Calendar features (year, month, and day).

### 4. Forecasting Models

Four machine learning/statistical approaches were evaluated:

- Naive Forecast (Baseline).
- Linear Regression.
- Random Forest Regressor.
- XGBoost Regressor.
- ARIMA (1,1,1).

The target variable was the next available observed USD/EGP midpoint rate.

### 5. Model Evaluation

The dataset was divided chronologically:
- 80% Training Data.
- 20% Testing Data.

Models were evaluated using:
- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- Mean Absolute Percentage Error (MAPE).

## Model Performance

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Naive Forecast | 0.1457 | 0.2502 | 0.2800% |
| Linear Regression | 0.1603 | 0.2546 | 0.3144% |
| Random Forest | 1.6040 | 2.3222 | 3.0656% |
| XGBoost | 1.6917 | 2.4028 | 3.2383% |
| **ARIMA (1,1,1)** | **0.1440** | **0.2485** | **0.2812%** |

*MAE and RMSE are measured in Egyptian Pounds (EGP).*

## Key Findings

1. ARIMA achieved the lowest MAE and RMSE among the evaluated models, although its improvement over the Naive Forecast baseline was marginal.
2. The Naive Forecast achieved the lowest MAPE, demonstrating the strong predictive value of the most recently observed exchange rate.
3. Linear Regression performed relatively close to the baseline.
4. Random Forest and XGBoost recorded substantially higher forecasting errors.
5. The results highlight the importance of benchmarking complex models against simple forecasting methods.

## Limitations

- The evaluation focuses on one-step-ahead forecasting of the next available official exchange rate observation.
- The test period may contain structural changes that differ from historical training patterns.
- The ARIMA experiment uses a single model specification (1,1,1).
- Results should not be interpreted as evidence of reliable long-term exchange rate prediction.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- XGBoost
- Google Colab

## Future Improvements

- Explore additional time-series forecasting approaches.
- Investigate structural breaks and changes in exchange rate behaviour.
- Incorporate relevant macroeconomic indicators.
- Develop an interactive dashboard for monitoring exchange rate trends and forecasts.
## Six-Month Exchange Rate Forecast (January–June 2027)

Following the initial one-step-ahead forecasting experiment, the project was extended to explore the potential trajectory of the USD/EGP exchange rate over a six-month horizon.

Monthly exchange rate observations were used to develop an ARIMA (1,1,1) model with drift.

### Backtesting Results

The model was evaluated against a Naive Baseline over the last six available monthly observations.

| Model | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| ARIMA (1,1,1) | 3.9875 | 4.4110 | 7.3912% |
| Naive Baseline | 3.8864 | 4.3205 | 7.2004% |
| **ARIMA with Drift** | **2.5658** | **2.9557** | **4.7432%** |

ARIMA with Drift recorded lower forecasting errors than the two alternative approaches in this six-month backtest.

### Forecast Results

| Month | Forecast (EGP/USD) |
|---|---:|
| January 2027 | 54.41 |
| February 2027 | 54.68 |
| March 2027 | 54.94 |
| April 2027 | 55.21 |
| May 2027 | 55.48 |
| June 2027 | 55.75 |

The model's central forecast indicates a gradual upward trajectory over the forecast horizon. However, the prediction intervals widen considerably, reflecting substantial uncertainty.

**Important limitation:** The backtest covers only one six-month testing window. These forecasts are statistical projections based on historical exchange rate patterns, not definitive predictions or economic scenarios. Additional rolling backtests and macroeconomic variables are needed to assess forecasting reliability.

### Forecast Visualization

![USD/EGP Six-Month Forecast](images/USD_EGP_Six_Month_Forecast.png)
## Disclaimer

This project is for educational and analytical purposes only. Forecasts are not financial advice and should not be used as the sole basis for financial or investment decisions.

## Author

**Yasmin Ahmed**

Economics Researcher | Data Analysis | Machine Learning

[GitHub Profile](https://github.com/yasminahmed2018-a11y)
