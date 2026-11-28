# ANOVA in R: comparing groups, and why the scale matters


**Level:** intermediate · **Time:** about 40 minutes · **Language:** R ·
**Data:** [`crop_yield.csv`](../../../data/crop_yield.md)

**Question:** does hybrid seed raise yield equally for every crop? A
two-way ANOVA answers this, and it also teaches a lesson many published
papers miss: whether an interaction “exists” can depend on the scale of
the outcome.

**You will learn:** one-way and two-way ANOVA with `aov()`, Type II sums
of squares with `car::Anova()`, eta squared, post-hoc comparisons with
Tukey’s HSD, assumption checks (Levene’s test, residuals), and
interactions on raw versus log scales.

``` r
library(tidyverse)
library(car)

path <- "../../../data/crop_yield.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/crop_yield.csv"
crops <- read_csv(path) |> mutate(crop = factor(crop), seed_type = factor(seed_type, c("Traditional", "Hybrid")))

eta_sq <- function(model) {
  a <- Anova(model, type = 2)
  ss <- a[["Sum Sq"]]
  tibble(term = rownames(a), F = a[["F value"]], p = a[["Pr(>F)"]], partial_eta_sq = ss / (ss + ss[length(ss)])) |>
    filter(term != "Residuals")
}
```

## 1. One-way ANOVA: do crops differ?

``` r
crops |> group_by(crop) |> summarise(n = n(), mean_yield = mean(yield_t_per_ha), sd = sd(yield_t_per_ha)) |>
  mutate(across(where(is.double), \(x) round(x, 2)))
```

| crop      |   n | mean_yield |   sd |
|:----------|----:|-----------:|-----:|
| Chickpea  | 254 |       1.57 | 0.27 |
| Cotton    | 254 |       2.13 | 0.33 |
| Groundnut | 248 |       2.39 | 0.38 |
| Maize     | 249 |       4.26 | 0.67 |
| Rice      | 228 |       5.02 | 0.77 |
| Wheat     | 267 |       4.57 | 0.74 |

``` r
one <- aov(yield_t_per_ha ~ crop, data = crops)
summary(one)
```

                  Df Sum Sq Mean Sq F value Pr(>F)    
    crop           5   2651   530.1    1678 <2e-16 ***
    Residuals   1494    472     0.3                   
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Of course they differ: rice and chickpea are different plants. The
useful output is *which* pairs differ, and by how much. Tukey’s HSD
compares every pair while holding the family-wise error rate at 5%.

``` r
TukeyHSD(one)$crop |> as.data.frame() |> rownames_to_column("comparison") |>
  mutate(across(where(is.double), \(x) round(x, 3))) |> arrange(desc(abs(diff))) |> head(8)
```

| comparison      |  diff |   lwr |   upr | p adj |
|:----------------|------:|------:|------:|------:|
| Rice-Chickpea   | 3.449 | 3.303 | 3.595 |     0 |
| Wheat-Chickpea  | 3.003 | 2.863 | 3.144 |     0 |
| Rice-Cotton     | 2.889 | 2.743 | 3.035 |     0 |
| Maize-Chickpea  | 2.687 | 2.544 | 2.830 |     0 |
| Rice-Groundnut  | 2.634 | 2.487 | 2.781 |     0 |
| Wheat-Cotton    | 2.444 | 2.303 | 2.584 |     0 |
| Wheat-Groundnut | 2.189 | 2.047 | 2.330 |     0 |
| Maize-Cotton    | 2.128 | 1.985 | 2.271 |     0 |

## 2. Check the assumptions

ANOVA assumes similar variance in each group. Levene’s test checks it
formally; a residual plot shows it.

``` r
leveneTest(yield_t_per_ha ~ crop, data = crops)
```

|       |   Df |  F value | Pr(\>F) |
|:------|-----:|---------:|--------:|
| group |    5 | 75.64034 |       0 |
|       | 1494 |       NA |      NA |

``` r
crops |> mutate(resid = resid(one), fitted = fitted(one)) |>
  ggplot(aes(fitted, resid)) + geom_jitter(width = 0.03, alpha = 0.3, size = 0.8) +
  labs(title = "Spread grows with the group mean", x = "Group mean yield (t/ha)", y = "Residual") + theme_minimal(base_size = 12)
```

![](anova-in-r_files/figure-commonmark/unnamed-chunk-5-1.png)

The variance grows with the mean, a common pattern for yields, incomes
and sales. Two standard responses: Welch’s ANOVA
(`oneway.test(..., var.equal = FALSE)`), which does not assume equal
variances, or modelling the **log** of the outcome.

``` r
oneway.test(yield_t_per_ha ~ crop, data = crops, var.equal = FALSE)
```

        One-way analysis of means (not assuming equal variances)

    data:  yield_t_per_ha and crop
    F = 1878.2, num df = 5.00, denom df = 676.94, p-value < 2.2e-16

## 3. Two-way ANOVA: crop × seed type

``` r
two_raw <- lm(yield_t_per_ha ~ crop * seed_type, data = crops)
two_log <- lm(log(yield_t_per_ha) ~ crop * seed_type, data = crops)
bind_rows(`raw yield` = eta_sq(two_raw), `log yield` = eta_sq(two_log), .id = "scale") |>
  mutate(F = round(F, 2), p = signif(p, 3), partial_eta_sq = round(partial_eta_sq, 3))
```

| scale     | term           |       F |     p | partial_eta_sq |
|:----------|:---------------|--------:|------:|---------------:|
| raw yield | crop           | 2235.13 | 0.000 |          0.882 |
| raw yield | seed_type      |  439.84 | 0.000 |          0.228 |
| raw yield | crop:seed_type |   10.17 | 0.000 |          0.033 |
| log yield | crop           | 3099.27 | 0.000 |          0.912 |
| log yield | seed_type      |  556.48 | 0.000 |          0.272 |
| log yield | crop:seed_type |    1.20 | 0.306 |          0.004 |

On the raw scale the crop × seed interaction is significant: hybrid seed
adds more tonnes per hectare to rice than to chickpea. On the log scale
the interaction largely disappears: hybrid seed adds about the same
**percentage** to every crop.

``` r
crops |> group_by(crop, seed_type) |>
  summarise(raw = mean(yield_t_per_ha), log = mean(log(yield_t_per_ha)), .groups = "drop") |>
  pivot_longer(c(raw, log), names_to = "scale") |>
  mutate(scale = factor(scale, c("raw", "log"), c("Raw yield (t/ha): lines fan out", "Log yield: lines run parallel"))) |>
  ggplot(aes(seed_type, value, group = crop, colour = crop)) +
  geom_line(linewidth = 1) + geom_point() +
  facet_wrap(~ scale, scales = "free_y") +
  labs(title = "Interaction plots", x = NULL, y = NULL, colour = NULL) + theme_minimal(base_size = 12)
```

![](anova-in-r_files/figure-commonmark/unnamed-chunk-8-1.png)

Both answers are correct; they answer different questions. “Does hybrid
seed add the same tonnes everywhere?” No. “Does it add the same
percentage everywhere?” Roughly yes. Say which one your hypothesis is
about **before** you test it.

## Takeaways

- ANOVA says groups differ; **post-hoc tests** and **effect sizes** say
  which and by how much.
- Check **equal variances**; use Welch’s ANOVA or a log transform when
  spread grows with the mean.
- Use **Type II** sums of squares (`car::Anova`) for unbalanced designs.
- An interaction on one scale can vanish on another. Choose the scale
  that matches the **hypothesis**.

## Try next

1.  Add `season` as a factor. Why is `crop * season` a problem? (Hint:
    each crop belongs to one season.)
2.  Run the two-way model on `irrigation_pct` cut into three bands
    instead of seed type. Is there an interaction on the log scale?
3.  Report the hybrid effect for each crop with `emmeans` (install it
    first) and compare with this notebook.
