# Logistic regression in R: odds ratios, marginal effects and AUC


**Level:** intermediate · **Time:** about 40 minutes · **Language:** R ·
**Data:** [`loan_applications.csv`](../../../data/loan_applications.md)

**Question:** which applicant characteristics raise the risk of default,
and how would you report the model in a paper or to a credit committee?
This is the R companion to the Python [credit-risk
lab](../logistic-regression-credit-risk/logistic-regression-credit-risk.ipynb).

**You will learn:** `glm()` with a binomial family, odds ratios with
confidence intervals, average marginal effects (the effect on
probability, which readers find easier than odds), AUC without extra
packages, and a likelihood-ratio test.

``` r
library(tidyverse)
library(broom)

path <- "../../../data/loan_applications.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/loan_applications.csv"
loans <- read_csv(path) |>
  mutate(defaulted = as.integer(default == "Yes"),
         score_100 = credit_score / 100,
         employment_type = relevel(factor(employment_type), "Salaried"),
         loan_purpose = relevel(factor(loan_purpose), "Home"))
mean(loans$defaulted)
```

    [1] 0.088

## 1. Fit the model

``` r
fit <- glm(defaulted ~ score_100 + debt_to_income + prior_defaults + employment_type + loan_purpose + age,
           data = loans, family = binomial)
tidy(fit, exponentiate = TRUE, conf.int = TRUE, conf.method = "Wald") |>
  filter(term != "(Intercept)") |>
  transmute(term, odds_ratio = estimate, lower = conf.low, upper = conf.high, p = p.value) |>
  mutate(across(where(is.double), \(x) signif(x, 3)))
```

| term                          | odds_ratio | lower | upper |       p |
|:------------------------------|-----------:|------:|------:|--------:|
| score_100                     |      0.248 | 0.191 |  0.32 | 0.00000 |
| debt_to_income                |     11.400 | 9.290 | 14.30 | 0.00000 |
| prior_defaults                |      1.510 | 1.030 |  2.18 | 0.03000 |
| employment_typeBusiness owner |      1.170 | 0.754 |  1.80 | 0.47100 |
| employment_typeSelf-employed  |      1.230 | 0.840 |  1.80 | 0.28000 |
| loan_purposeBusiness          |      0.900 | 0.403 |  1.84 | 0.78400 |
| loan_purposeEducation         |      2.320 | 1.140 |  4.50 | 0.01530 |
| loan_purposePersonal          |      2.110 | 1.300 |  3.41 | 0.00222 |
| loan_purposeVehicle           |      1.210 | 0.716 |  2.01 | 0.46900 |
| age                           |      0.992 | 0.980 |  1.00 | 0.21400 |

Each odds ratio is the factor by which the odds of default multiply for
a one-unit increase, holding the rest constant. With
`exponentiate = TRUE`, `broom` does the conversion for you. (Here
`conf.method = "Wald"` keeps it fast; profile-likelihood intervals from
`confint()` are slightly more accurate in small samples.)

## 2. Does a block of variables matter? Likelihood-ratio test

``` r
fit_small <- update(fit, . ~ . - loan_purpose - employment_type)
anova(fit_small, fit, test = "LRT")
```

| Resid. Df | Resid. Dev |  Df | Deviance | Pr(\>Chi) |
|----------:|-----------:|----:|---------:|----------:|
|      4995 |   1133.761 |  NA |       NA |        NA |
|      4989 |   1119.592 |   6 | 14.16917 | 0.0278025 |

## 3. Average marginal effects

Odds ratios are hard to explain. The **average marginal effect** (AME)
of a variable is the average change in predicted *probability* across
all applicants when that variable rises by a small amount (or, for a
dummy, switches from 0 to 1). It can be computed by hand in a few lines.

``` r
ame_numeric <- function(model, data, var, h = 1e-4) {
  up <- data; up[[var]] <- up[[var]] + h
  mean((predict(model, up, type = "response") - predict(model, data, type = "response")) / h)
}
ame_level <- function(model, data, var, level) {
  base_level <- levels(data[[var]])[1]
  on <- data; on[[var]] <- factor(level, levels(data[[var]]))
  off <- data; off[[var]] <- factor(base_level, levels(data[[var]]))
  mean(predict(model, on, type = "response") - predict(model, off, type = "response"))
}
tibble(
  change = c("+100 credit score points", "+0.10 debt-to-income", "+1 prior default", "Personal vs Home loan"),
  ame = c(ame_numeric(fit, loans, "score_100"), 0.10 * ame_numeric(fit, loans, "debt_to_income"),
          ame_numeric(fit, loans, "prior_defaults"), ame_level(fit, loans, "loan_purpose", "Personal"))
) |> mutate(ame = scales::percent(ame, 0.01))
```

| change                   | ame    |
|:-------------------------|:-------|
| +100 credit score points | -4.31% |
| +0.10 debt-to-income     | 0.76%  |
| +1 prior default         | 1.29%  |
| Personal vs Home loan    | 2.39%  |

Read: “on average, 100 more bureau points lower the probability of
default by about this many percentage points”. That is a sentence a
credit committee understands. The `marginaleffects` package automates
this with standard errors.

## 4. How well does it discriminate?

AUC is the probability that a random defaulter gets a higher predicted
risk than a random non-defaulter, which is exactly a scaled Mann-Whitney
statistic.

``` r
loans$p <- predict(fit, type = "response")
auc <- function(y, p) {
  r <- rank(p); n1 <- sum(y == 1); n0 <- sum(y == 0)
  (sum(r[y == 1]) - n1 * (n1 + 1) / 2) / (n1 * n0)
}
auc(loans$defaulted, loans$p)
```

    [1] 0.9626535

This AUC is measured on the same data used to fit the model, so it is
optimistic. See the [model validation
lab](../../machine-learning/model-validation/model-validation.ipynb) for
honest, cross-validated estimates.

``` r
loans |>
  mutate(band = cut(p, c(0, 0.02, 0.05, 0.1, 0.2, 0.5, 1), include.lowest = TRUE)) |>
  group_by(band) |> summarise(applicants = n(), predicted = mean(p), actual = mean(defaulted)) |>
  ggplot(aes(predicted, actual)) + geom_abline(linetype = "dotted") + geom_point(aes(size = applicants), colour = "#2b4c7e") +
  labs(title = "Predicted vs actual default rate by risk band", x = "Predicted", y = "Actual") + theme_minimal(base_size = 12)
```

![](logistic-regression-in-r_files/figure-commonmark/unnamed-chunk-6-1.png)

## Reporting it

A results sentence in APA style, with numbers filled in from the model:

``` r
or <- exp(coef(fit)); ci <- exp(confint.default(fit))
cat(sprintf(
  "Holding other factors constant, each 100-point increase in credit score was associated with %.0f%% lower odds of default (OR = %.2f, 95%% CI [%.2f, %.2f]), and each 0.1 increase in debt-to-income with %.0f%% higher odds (OR = %.2f per 0.1).",
  100 * (1 - or["score_100"]), or["score_100"], ci["score_100", 1], ci["score_100", 2],
  100 * (exp(0.1 * coef(fit)["debt_to_income"]) - 1), exp(0.1 * coef(fit)["debt_to_income"])))
```

    Holding other factors constant, each 100-point increase in credit score was associated with 75% lower odds of default (OR = 0.25, 95% CI [0.19, 0.32]), and each 0.1 increase in debt-to-income with 28% higher odds (OR = 1.28 per 0.1).

## Takeaways

- `glm(..., family = binomial)` plus `broom::tidy(exponentiate = TRUE)`
  gives a publication-ready odds-ratio table.
- Test **blocks** of variables with a likelihood-ratio test.
- Report **average marginal effects** when the audience thinks in
  probabilities.
- In-sample AUC is optimistic; validate out of sample.

## Try next

1.  Add an interaction `score_100:debt_to_income`. Does the effect of
    debt depend on credit score?
2.  Compute the AME of `debt_to_income` separately for salaried and
    self-employed applicants.
3.  Fit the model with `family = binomial(link = "probit")`. Do the
    conclusions change?
