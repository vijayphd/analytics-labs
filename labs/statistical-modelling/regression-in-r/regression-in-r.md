# Multiple regression in R: crop yield


**Level:** intermediate · **Time:** about 40 minutes · **Language:** R ·
**Data:** [`crop_yield.csv`](../../../data/crop_yield.md)

**Question:** how much do rainfall, irrigation, fertilizer and hybrid
seed each contribute to yield? This is the R companion to the Python
[linear regression lab](../linear-regression/linear-regression.ipynb),
with the tools R users reach for: `lm()`, `broom`, `car` and
`predict()`.

**You will learn:** formula syntax for factors, polynomials and
interactions; tidy coefficient tables; comparing nested models with an
F-test; diagnostics; and prediction intervals.

``` r
library(tidyverse)
library(broom)
library(car)

path <- "../../../data/crop_yield.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/crop_yield.csv"
crops <- read_csv(path) |>
  group_by(crop) |>
  mutate(rain_rel = rainfall_mm / median(rainfall_mm)) |>
  ungroup() |>
  mutate(hybrid = as.integer(seed_type == "Hybrid"))
```

## 1. Build up the model in steps

R’s formula language does the work: `crop` becomes dummy variables
automatically, `I(x^2)` adds a squared term, and `a:b` adds an
interaction.

``` r
m1 <- lm(yield_t_per_ha ~ rainfall_mm + irrigation_pct + fertilizer_kg_per_ha + hybrid, data = crops)
m2 <- lm(log(yield_t_per_ha) ~ crop + rainfall_mm + irrigation_pct + fertilizer_kg_per_ha + hybrid, data = crops)
m3 <- lm(log(yield_t_per_ha) ~ crop + I((rain_rel - 1)^2) * irrigation_pct + fertilizer_kg_per_ha +
           I(fertilizer_kg_per_ha^2) + hybrid + avg_temp_c, data = crops)

map_dfr(list(naive = m1, `+ crop, log` = m2, full = m3), glance, .id = "model") |>
  select(model, r.squared, adj.r.squared, AIC, df) |>
  mutate(across(where(is.double), \(x) round(x, 3)))
```

| model        | r.squared | adj.r.squared |       AIC |  df |
|:-------------|----------:|--------------:|----------:|----:|
| naive        |     0.179 |         0.176 |  5073.655 |   4 |
| \+ crop, log |     0.935 |         0.935 | -2109.387 |   9 |
| full         |     0.947 |         0.947 | -2420.034 |  12 |

Each step adds structure the agronomy calls for, and the fit improves
sharply. `m2` and `m3` share the same outcome, so we can test whether
the extra terms help with an F-test on the nested models:

``` r
anova(m2, m3)
```

| Res.Df |      RSS |  Df | Sum of Sq |        F | Pr(\>F) |
|-------:|---------:|----:|----------:|---------:|--------:|
|   1490 | 21.20885 |  NA |        NA |       NA |      NA |
|   1487 | 17.17269 |   3 |  4.036155 | 116.4982 |       0 |

## 2. The coefficient table

``` r
tidy(m3, conf.int = TRUE) |>
  mutate(across(where(is.double), \(x) signif(x, 3)))
```

| term | estimate | std.error | statistic | p.value | conf.low | conf.high |
|:---|---:|---:|---:|---:|---:|---:|
| (Intercept) | 3.44e-01 | 3.82e-02 | 9.02 | 0.00000 | 2.69e-01 | 4.19e-01 |
| cropCotton | 3.63e-01 | 1.44e-02 | 25.20 | 0.00000 | 3.35e-01 | 3.91e-01 |
| cropGroundnut | 4.75e-01 | 1.43e-02 | 33.30 | 0.00000 | 4.47e-01 | 5.03e-01 |
| cropMaize | 1.07e+00 | 1.40e-02 | 76.10 | 0.00000 | 1.04e+00 | 1.09e+00 |
| cropRice | 1.22e+00 | 1.43e-02 | 85.20 | 0.00000 | 1.19e+00 | 1.25e+00 |
| cropWheat | 1.06e+00 | 9.45e-03 | 112.00 | 0.00000 | 1.04e+00 | 1.08e+00 |
| I((rain_rel - 1)^2) | -5.37e-01 | 4.74e-02 | -11.30 | 0.00000 | -6.30e-01 | -4.44e-01 |
| irrigation_pct | 2.33e-03 | 1.57e-04 | 14.80 | 0.00000 | 2.02e-03 | 2.64e-03 |
| fertilizer_kg_per_ha | 1.74e-03 | 3.01e-04 | 5.78 | 0.00000 | 1.15e-03 | 2.33e-03 |
| I(fertilizer_kg_per_ha^2) | -3.80e-06 | 1.30e-06 | -3.03 | 0.00251 | -6.20e-06 | -1.30e-06 |
| hybrid | 1.67e-01 | 5.59e-03 | 29.80 | 0.00000 | 1.56e-01 | 1.78e-01 |
| avg_temp_c | -8.86e-03 | 1.52e-03 | -5.82 | 0.00000 | -1.18e-02 | -5.87e-03 |
| I((rain_rel - 1)^2):irrigation_pct | 3.60e-03 | 1.00e-03 | 3.58 | 0.00035 | 1.63e-03 | 5.57e-03 |

With a log outcome, `exp(b) - 1` is the percentage effect:

``` r
b <- coef(m3); ci <- confint(m3)
tibble(
  effect = c("hybrid seed", "+10 points irrigation"),
  estimate = c(exp(b["hybrid"]) - 1, exp(10 * b["irrigation_pct"]) - 1),
  lower = c(exp(ci["hybrid", 1]) - 1, exp(10 * ci["irrigation_pct", 1]) - 1),
  upper = c(exp(ci["hybrid", 2]) - 1, exp(10 * ci["irrigation_pct", 2]) - 1)
) |> mutate(across(where(is.double), scales::percent_format(0.1)))
```

| effect                | estimate | lower | upper |
|:----------------------|:---------|:------|:------|
| hybrid seed           | 18.2%    | 16.9% | 19.5% |
| +10 points irrigation | 2.4%     | 2.0%  | 2.7%  |

## 3. Diagnostics

`plot()` on an `lm` gives the four standard diagnostic plots;
`car::vif()` checks multicollinearity.

``` r
par(mfrow = c(2, 2)); plot(m3, pch = 20, cex = 0.4); par(mfrow = c(1, 1))
```

![](regression-in-r_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
vif(m3, type = "predictor")
```

|  | GVIF | Df | GVIF^(1/(2\*Df)) | Interacts With | Other Predictors |
|:---|---:|---:|---:|:---|:---|
| crop | 4.374628 | 5 | 1.159029 | – | rain_rel, irrigation_pct, fertilizer_kg_per_ha, hybrid, avg_temp_c |
| rain_rel | 1.456126 | 1 | 1.206700 | irrigation_pct | crop, rain_rel, fertilizer_kg_per_ha, hybrid, avg_temp_c |
| irrigation_pct | 1.456126 | 1 | 1.206700 | I((rain_rel - 1)^2) | crop, rain_rel, fertilizer_kg_per_ha, hybrid, avg_temp_c |
| fertilizer_kg_per_ha | 1.012145 | 2 | 1.003022 | I(fertilizer_kg_per_ha^2) | crop, rain_rel, irrigation_pct, hybrid, avg_temp_c |
| hybrid | 1.006612 | 1 | 1.003300 | – | crop, rain_rel, irrigation_pct, fertilizer_kg_per_ha, avg_temp_c |
| avg_temp_c | 4.299400 | 1 | 2.073499 | – | crop, rain_rel, irrigation_pct, fertilizer_kg_per_ha, hybrid |

With `type = "predictor"`, `car` groups each variable with its own
square and interactions, so the values compare like for like. The last
column, GVIF^(1/(2·Df)), is on the same scale as the square root of an
ordinary VIF; values below about 2.2 (a VIF below 5) are no cause for
concern, and all are below that here.

## 4. Visualise the interaction

``` r
grid <- expand_grid(rain_rel = seq(0.4, 1.6, by = 0.02), irrigation_pct = c(10, 80)) |>
  mutate(crop = "Maize", fertilizer_kg_per_ha = 120, hybrid = 0, avg_temp_c = 28.5)
grid$pred <- exp(predict(m3, newdata = grid))

ggplot(grid, aes(rain_rel, pred, colour = factor(irrigation_pct))) +
  geom_line(linewidth = 1.2) +
  geom_vline(xintercept = 1, linetype = "dotted") +
  scale_colour_manual(values = c(`10` = "#c0392b", `80` = "#2b4c7e"), labels = c("10% irrigated", "80% irrigated")) +
  labs(title = "Maize: irrigation cushions a poor monsoon", x = "Rainfall relative to a typical season",
       y = "Predicted yield (t/ha)", colour = NULL) +
  theme_minimal(base_size = 12) + theme(legend.position = "top")
```

![](regression-in-r_files/figure-commonmark/unnamed-chunk-8-1.png)

## 5. Prediction for one farm

`interval = "confidence"` describes the average plot;
`interval = "prediction"` describes one plot and is the one to use for
advice.

``` r
farm <- tibble(crop = "Rice", rain_rel = 0.7, irrigation_pct = 20, fertilizer_kg_per_ha = 100, avg_temp_c = 29, hybrid = c(0, 1))
bind_cols(
  seed = c("Traditional", "Hybrid"),
  exp(predict(m3, farm, interval = "confidence")) |> as_tibble() |> rename_with(\(x) paste0("mean_", x)),
  exp(predict(m3, farm, interval = "prediction")) |> as_tibble() |> select(-fit) |> rename_with(\(x) paste0("plot_", x))
) |> mutate(across(where(is.double), \(x) round(x, 2)))
```

| seed        | mean_fit | mean_lwr | mean_upr | plot_lwr | plot_upr |
|:------------|---------:|---------:|---------:|---------:|---------:|
| Traditional |     4.26 |     4.19 |     4.33 |     3.45 |     5.26 |
| Hybrid      |     5.03 |     4.94 |     5.12 |     4.07 |     6.21 |

## Takeaways

- R’s **formula syntax** expresses factors, curves and interactions in
  one line.
- `broom::tidy()` and `glance()` turn models into data frames you can
  compare, plot and export.
- Compare **nested models** with `anova()`; check diagnostics and VIFs
  before trusting p-values.
- Use **prediction intervals** for single cases.

## Try next

1.  Add `state` to `m3`. Does `anova()` say it helps?
2.  Fit `m3` separately for Kharif and Rabi with
    `group_by(season) |> group_modify(~ tidy(lm(..., data = .x)))`.
3.  Plot the fertilizer response curve with 95% confidence bands.
