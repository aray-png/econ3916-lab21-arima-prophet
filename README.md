# Abigail Ray || ECON 3916 || Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I forecast U.S. consumer prices 24 months ahead with ARIMA and Prophet, and compared how accurate each model was against a naive forecast.

## Methodology
- I pulled monthly, seasonally adjusted CPI (CPIAUCSL) from FRED, from January 1990 to July 2026 (439 months). BLS never published a CPI for October 2025, so I filled that month by interpolation. Then I took logs.
- I looked at the ACF and PACF of the first difference of log CPI, which is roughly the monthly inflation rate, and guessed the ARIMA orders.
- I held out the last 24 months as a test period. On the remaining months I let `auto_arima` choose an order. I set it to no seasonal part, because the series is already seasonally adjusted, and to one difference.
- I tested the model's residuals for leftover autocorrelation with the Ljung-Box test at lags 6, 12, 18 and 24.
- I fit Prophet on the same training months and forecast the same 24 test months.
- I scored both 24-month forecasts with the Mean Absolute Scaled Error (MASE). MASE divides a forecast's mean absolute error by the mean absolute error of a one-month naive forecast on the training months.
- I wrote a function, `expanding_mae()`, that refits ARIMA before each of the 24 test months, using only the months before it. It forecasts one month ahead each time and returns the mean absolute error. This puts ARIMA and the naive forecast on the same one-month horizon.

## Key Findings
- `auto_arima` chose ARIMA(0,1,2) with an intercept, AIC -3821.21. The intercept shows a drift of about 0.2% a month in log CPI.
- Ljung-Box p-values were 0.5803 at lag 6, 0.0034 at lag 12, 0.0013 at lag 18 and 0.0022 at lag 24. The residuals pass at lag 6 but fail from lag 12 on. The leftover autocorrelation sits around lags 11 and 12, which points to a yearly pattern the model misses. My next step in the Box-Jenkins loop would be to try a seasonal term.
- On the 24-month forecasts from one fit, ARIMA's MASE was 1.2564 (MAE 0.00341) and Prophet's was 1.9529 (MAE 0.00530). ARIMA did better. Both scores are above 1, but that compares 1-to-24-month-ahead errors with one-month naive errors, so it does not mean either model loses to a random walk.
- When both forecast one month ahead over the same 24 months, ARIMA refitted every month had an MAE of 0.00140, against 0.00283 for the naive forecast. That's a ratio of 0.495, so ARIMA's errors were about half the size.
