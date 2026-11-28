# Forecasting in R with the forecast package


**Level:** intermediate · **Time:** about 40 minutes · **Language:** R ·
**Data:** [`retail_sales.csv`](../../../data/retail_sales.md)

**Question:** forecast daily chain sales for October to December 2025
and pick the method to trust. This is the R companion to the Python
[sales forecasting lab](../sales-forecasting/sales-forecasting.ipynb),
using Rob Hyndman’s `forecast` package, a standard in business
forecasting courses.

**You will learn:** `ts` and `msts` objects for multiple seasonalities,
benchmark methods (`naive`, `snaive`), `ets()`, `auto.arima()` with
regressors and Fourier terms, `accuracy()` on a hold-out period, and
residual checks.

``` r
library(tidyverse)
library(forecast)

path <- "../../../data/retail_sales.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/retail_sales.csv"
chain <- read_csv(path) |>
  group_by(date) |>
  summarise(sales = sum(sales_inr) / 1e5, festival = max(festival_window), promo = mean(promo), .groups = "drop")

# Two seasonal periods: weekly (7) and yearly (365.25)
y <- msts(chain$sales, seasonal.periods = c(7, 365.25), start = c(2024, 1))
n_test <- sum(chain$date >= as.Date("2025-10-01"))
train <- subset(y, end = length(y) - n_test)
test <- subset(y, start = length(y) - n_test + 1)
c(train = length(train), test = length(test))
```

    train  test 
      639    92 

## 1. Benchmarks

``` r
h <- length(test)
fc_naive <- naive(train, h = h)
fc_snaive <- snaive(ts(train, frequency = 7), h = h)
```

## 2. Exponential smoothing (ETS)

`ets()` chooses the error, trend and seasonal form automatically by AIC.
It handles one seasonal period, so we give it the weekly one and model
log sales (`lambda = 0`).

``` r
fit_ets <- ets(ts(train, frequency = 7), lambda = 0)
fit_ets
```

    ETS(A,N,A) 

    Call:
    ets(y = ts(train, frequency = 7), lambda = 0)

      Box-Cox transformation: lambda= 0 

      Smoothing parameters:
        alpha = 0.8203 
        gamma = 1e-04 

      Initial states:
        l = 4.0076 
        s = 0.165 0.1583 -0.0587 -0.0703 -0.0702 -0.0629
               -0.0613

      sigma:  0.1108

         AIC     AICc      BIC 
    1326.917 1327.268 1371.517 

``` r
fc_ets <- forecast(fit_ets, h = h)
```

## 3. Regression with ARIMA errors

`auto.arima()` with `xreg` fits a regression on known inputs (festival
days, promotion share, and Fourier terms for the weekly and yearly
cycles) and models what is left with ARIMA. Fourier terms are smooth
sine-cosine waves; `K` sets how many pairs each season gets.

``` r
K <- c(3, 1)
x_train <- cbind(festival = head(chain$festival, -n_test), promo = head(chain$promo, -n_test), fourier(train, K = K))
x_test <- cbind(festival = tail(chain$festival, n_test), promo = tail(chain$promo, n_test), fourier(train, K = K, h = h))
fit_arima <- auto.arima(train, xreg = x_train, lambda = 0, seasonal = FALSE)
fit_arima
```

    Series: train 
    Regression with ARIMA(4,1,1) errors 
    Box Cox transformation: lambda= 0 

    Coefficients:
              ar1      ar2     ar3     ar4      ma1  festival   promo     S1-7
          -0.0251  -0.0319  0.0205  0.0043  -0.9561    0.7526  0.0854  -0.0512
    s.e.   0.0411   0.0411  0.0411  0.0408   0.0103    0.0092  0.0113   0.0022
            C1-7     S2-7    C2-7     S3-7    C3-7   S1-365  C1-365
          0.1004  -0.0631  0.0501  -0.0283  0.0102  -0.0091  0.0774
    s.e.  0.0022   0.0024  0.0024   0.0022  0.0022   0.0063  0.0063

    sigma^2 = 0.001709:  log likelihood = 1133.59
    AIC=-2235.18   AICc=-2234.3   BIC=-2163.85

``` r
fc_arima <- forecast(fit_arima, xreg = x_test, h = h)
```

## 4. Compare on the hold-out quarter

``` r
models <- list(naive = fc_naive, `seasonal naive` = fc_snaive, ETS = fc_ets, `regression + ARIMA errors` = fc_arima)
map_dfr(models, \(f) as_tibble(accuracy(as.numeric(f$mean), as.numeric(test))), .id = "model") |>
  select(model, ME, MAE, RMSE, MAPE) |>
  arrange(MAPE) |>
  mutate(across(where(is.double), \(x) round(x, 2)))
```

| model                     |    ME |   MAE |  RMSE |  MAPE |
|:--------------------------|------:|------:|------:|------:|
| regression + ARIMA errors |  1.98 |  3.27 |  4.27 |  3.89 |
| seasonal naive            | 11.02 | 11.25 | 22.39 | 11.33 |
| ETS                       | 13.15 | 13.15 | 23.51 | 13.68 |
| naive                     | 18.59 | 18.59 | 28.72 | 19.65 |

`ME` (mean error) is the bias. `accuracy()` defines errors as actual
minus forecast, so a **positive** ME means the forecast is too low on
average. Every method without the yearly Fourier terms under-forecasts
the busy quarter.

``` r
tail_n <- 60
plot_df <- tibble(date = chain$date, actual = chain$sales) |> tail(tail_n + h) |>
  left_join(tibble(date = tail(chain$date, h), ETS = as.numeric(fc_ets$mean),
                   `regression + ARIMA errors` = as.numeric(fc_arima$mean),
                   lo = as.numeric(fc_arima$lower[, "80%"]), hi = as.numeric(fc_arima$upper[, "80%"])), by = "date")
ggplot(plot_df, aes(date)) +
  geom_ribbon(aes(ymin = lo, ymax = hi), fill = "#2b4c7e", alpha = 0.15) +
  geom_line(aes(y = actual), colour = "black") +
  geom_line(aes(y = ETS), colour = "#e08e45") +
  geom_line(aes(y = `regression + ARIMA errors`), colour = "#2b4c7e", linewidth = 0.9) +
  geom_vline(xintercept = as.Date("2025-10-01"), linetype = "dotted") +
  labs(title = "Q4 2025: actual (black), ETS (orange), regression + ARIMA errors (blue, 80% band)", x = NULL, y = "INR lakh per day") +
  theme_minimal(base_size = 11)
```

![](forecasting-in-r_files/figure-commonmark/unnamed-chunk-6-1.png)

## 5. Check the residuals

Good residuals look like noise: no autocorrelation left for the model to
use. `checkresiduals()` plots them and runs a Ljung-Box test.

``` r
checkresiduals(fit_arima, test = FALSE)
```

![](forecasting-in-r_files/figure-commonmark/unnamed-chunk-7-1.png)

## Takeaways

- Always compare against **naive and seasonal naive** benchmarks.
- `msts` and **Fourier terms** handle several seasonal cycles, including
  yearly seasonality from short histories.
- Known future events go in as **regressors** (`xreg`), which is what
  lets the model anticipate Diwali.
- Check **bias (ME)** as well as MAPE, and inspect residuals before
  trusting intervals.

## Try next

1.  Try `K <- c(3, 3)` and `c(2, 0)`. How sensitive is the forecast to
    the number of Fourier terms?
2.  Fit `tbats(train)`, which handles multiple seasonalities without
    regressors. How does it compare?
3.  Use `tsCV()` for rolling-origin cross-validation of the seasonal
    naive method.
