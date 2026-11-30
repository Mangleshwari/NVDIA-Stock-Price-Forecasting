
# NVIDIA Stock Price Forecasting Using Time Series Analysis

## About the Project

This project focuses on analysing and forecasting the stock prices of **NVIDIA Corporation (NASDAQ: NVDA)** using statistical time series models and machine learning techniques.

The study uses historical daily stock market data from January 2010 to August 2026. It explores stock price trends, returns, trading volume, volatility, and the predictive performance of different forecasting models.

Four major modelling approaches are investigated: ARIMA, GARCH, LSTM, and Prophet. Their performance is evaluated to understand whether they can provide better forecasts than a simple naive benchmark.

This project was completed as part of **MTH442 – Time Series Analysis** at the **Indian Institute of Technology Kanpur (IIT Kanpur)**.

## Objectives

- Analyse historical NVIDIA stock price movements.
- Perform Exploratory Data Analysis (EDA).
- Examine trends, returns, trading volume, and volatility.
- Test stationarity using ADF and KPSS tests.
- Apply differencing to achieve stationarity.
- Develop an ARIMA model for stock price forecasting.
- Investigate volatility clustering using ARCH/GARCH models.
- Implement an LSTM neural network to predict next-day log returns.
- Apply Prophet for time series forecasting.
- Compare forecasting models against a naive benchmark.
- Evaluate model performance using statistical metrics.

## Dataset

The historical stock market data was collected from **Yahoo Finance** using the `yfinance` Python library.

| Attribute | Description |
|---|---|
| Company | NVIDIA Corporation |
| Stock Symbol | NVDA |
| Data Frequency | Daily |
| Start Date | January 2010 |
| End Date | August 2026 |
| Data Source | Yahoo Finance |

### Variables Used

- **Open:** Opening stock price.
- **High:** Highest price during the trading day.
- **Low:** Lowest price during the trading day.
- **Close:** Closing stock price.
- **Adjusted Close:** Closing price adjusted for corporate actions.
- **Volume:** Number of shares traded.

## Exploratory Data Analysis

The following analyses were performed:

- Historical stock price visualisation.
- Daily trading volume analysis.
- Simple Moving Average (SMA).
- Exponential Moving Average (EMA).
- Daily returns analysis.
- Rolling volatility using 20-day and 50-day windows.
- Comparison with AMD, Intel, and the Nasdaq Composite.
- Additive and multiplicative time series decomposition.

## Methodology

### 1. Stationarity Analysis

Stationarity was examined using:

- Augmented Dickey-Fuller (ADF) Test.
- KPSS Test.
- First-order differencing.
- Autocorrelation Function (ACF).
- Partial Autocorrelation Function (PACF).

The closing price series was found to be non-stationary, while first-order differencing helped achieve stationarity according to the ADF test.

### 2. ARIMA Model

An **ARIMA(1,1,1)** model was fitted to the NVIDIA stock price series.

The analysis included:
- Model fitting and parameter estimation.
- Chronological training and testing.
- Forecasting with 95% confidence intervals.
- Residual diagnostics.
- Evaluation using MAE, RMSE, and MAPE.

### 3. ARCH/GARCH Model

A **GARCH(1,1) model with Student's t-distributed errors** was implemented to analyse and forecast stock return volatility.

The analysis included:
- Testing for ARCH effects.
- GARCH parameter estimation.
- Model diagnostics.
- Rolling one-day-ahead volatility forecasting.

### 4. LSTM Model

A Long Short-Term Memory (LSTM) neural network was developed to predict next-day log returns.

Key steps included:
- Time series data preparation.
- Feature and target construction.
- Hyperparameter tuning.
- Model training and validation.
- Early stopping.
- Overfitting analysis.
- Comparison with the naive benchmark.

### 5. Prophet Model

Prophet was implemented to capture trends and seasonal patterns in NVIDIA stock prices.

The analysis included:
- Hyperparameter exploration.
- Rolling-origin cross-validation.
- Trend and seasonality analysis.
- Residual diagnostics.
- Forecast evaluation against the naive benchmark.

## Model Evaluation

The following performance metrics were considered:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| MAPE | Mean Absolute Percentage Error |
| Relative MAE | Model MAE relative to the naive benchmark |
| Out-of-Sample R² | Predictive performance relative to a zero-return forecast |
| Direction Accuracy | Percentage of correctly predicted return directions |

The naive benchmark assumes that the next day's closing price will be equal to the current day's closing price.

## Key Findings and Results

- NVIDIA's closing price exhibits strong non-stationary behaviour.
- First-order differencing helps achieve stationarity.
- Stock returns exhibit volatility clustering and heavy-tailed behaviour.
- ARIMA(1,1,1) produces a relatively flat long-horizon forecast and fails to capture NVIDIA's strong upward price movement.
- GARCH(1,1) with Student's t errors captures volatility clustering and provides useful volatility forecasts.
- The LSTM model performs approximately at the level of the naive benchmark.
- Prophet does not outperform the naive benchmark in the tested configurations.

### Overall Conclusion

The results indicate that the tested price forecasting models provide little evidence of predictive skill over the naive benchmark.

However, GARCH modelling provides useful insights into the changing volatility of NVIDIA stock returns.

The study highlights the challenges of forecasting financial time series, particularly when stock prices exhibit strong trends, changing volatility, and unpredictable market movements.

## Technologies and Libraries

- **Python** – Programming language.
- **Pandas** – Data manipulation.
- **NumPy** – Numerical computing.
- **Matplotlib** – Data visualisation.
- **Seaborn** – Statistical visualisation.
- **yfinance** – Stock market data collection.
- **Statsmodels** – Statistical tests and ARIMA modelling.
- **ARCH** – ARCH/GARCH modelling.
- **TensorFlow/Keras** – LSTM implementation.
- **Prophet** – Time series forecasting.
- **Scikit-learn** – Data preprocessing and evaluation.

## Future Scope

- Explore different ARIMA model specifications using AIC and BIC.
- Combine ARIMA and GARCH for improved forecasting intervals.
- Investigate asymmetric volatility models such as EGARCH and GJR-GARCH.
- Incorporate external variables such as Nasdaq indices, VIX, competitor stock prices, and earnings dates.
- Explore LSTM-based volatility forecasting.
- Evaluate models across multiple forecasting horizons.
- Apply formal forecast comparison tests such as Diebold-Mariano and Clark-West tests.

## Project Team

This project was completed collaboratively by students of the Department of Statistics and Data Science, IIT Kanpur.

- Disha Kanojia
- Ibakmenlang
- Mangleshwari
- Shiwangi Yadav
- Tanya Nailwal

**Supervisor:** Prof. Amit Mitra

**Institution:** Indian Institute of Technology Kanpur

**Course:** MTH442 – Time Series Analysis

**Academic Session:** 2026–2027

## References

- Yahoo Finance – Historical NVIDIA Stock Data.
- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. – *Time Series Analysis: Forecasting and Control*.
- Hamilton, J. D. – *Time Series Analysis*.
- Engle, R. F. – ARCH Models.
- Bollerslev, T. – Generalized Autoregressive Conditional Heteroskedasticity (GARCH).

## Disclaimer

This project is intended for academic and educational purposes only. The forecasts and analysis presented in this repository should not be considered financial or investment advice.

