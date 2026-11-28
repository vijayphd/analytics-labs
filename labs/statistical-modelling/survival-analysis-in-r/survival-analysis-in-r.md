# Survival analysis in R: when do employees leave?


**Level:** intermediate · **Time:** about 40 minutes · **Language:** R ·
**Data:** [`hr_employees.csv`](../../../data/hr_employees.md)

**Question:** attrition models usually ask *whether* someone leaves.
Survival analysis asks *when*, and it handles the people who have not
left yet without throwing them away. How does the risk of leaving change
with tenure, and what speeds it up?

**You will learn:** censoring, Kaplan-Meier survival curves, the
log-rank test, Cox proportional hazards regression with hazard ratios,
and checking the proportional-hazards assumption.

``` r
library(tidyverse)
library(survival)
library(broom)

path <- "../../../data/hr_employees.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/hr_employees.csv"
hr <- read_csv(path) |>
  mutate(left = as.integer(attrition == "Yes"),
         log_income = log(monthly_income_inr),
         overtime = factor(overtime, c("No", "Yes")))
```

**A note on the data.** `hr_employees` is a one-year snapshot: we know
each person’s tenure and whether they left during the year. Here we
treat tenure as the time to leaving (for leavers) or the time observed
so far (for stayers, who are **censored**: we know they lasted at least
this long). That is a standard simplification for teaching; a production
analysis would use hire and exit dates from the HR system.

## 1. Kaplan-Meier curves

The Kaplan-Meier estimate is the share of employees still with the
company after *t* years. Each drop is a leaver; each stayer counts for
as long as they were observed and then leaves the risk set without
counting as an event.

``` r
km <- survfit(Surv(tenure_years, left) ~ overtime, data = hr)
km
```

    Call: survfit(formula = Surv(tenure_years, left) ~ overtime, data = hr)

                    n events median 0.95LCL 0.95UCL
    overtime=No  1447    164     NA      NA      NA
    overtime=Yes  553    168   11.7     8.2      NA

``` r
tidy(km) |>
  mutate(group = str_remove(strata, "overtime=")) |>
  ggplot(aes(time, estimate, colour = group, fill = group)) +
  geom_step(linewidth = 1) +
  geom_ribbon(aes(ymin = conf.low, ymax = conf.high), stat = "identity", alpha = 0.15, colour = NA) +
  scale_colour_manual(values = c(No = "#2b4c7e", Yes = "#c0392b"), aesthetics = c("colour", "fill"), labels = c("No overtime", "Regular overtime")) +
  coord_cartesian(xlim = c(0, 15)) +
  scale_y_continuous(labels = scales::percent) +
  labs(title = "Share of employees still in the company by tenure", x = "Years with the company", y = "Still employed", colour = NULL, fill = NULL) +
  theme_minimal(base_size = 12) + theme(legend.position = "top")
```

![](survival-analysis-in-r_files/figure-commonmark/unnamed-chunk-3-1.png)

Employees on regular overtime leave faster at every stage of tenure, and
the gap widens with time:

``` r
tibble(years = c(1, 2, 5)) |>
  bind_cols(map_dfc(split(hr, hr$overtime), \(d) summary(survfit(Surv(tenure_years, left) ~ 1, data = d), times = c(1, 2, 5))$surv) |>
              rename_with(\(x) paste("still employed,", ifelse(x == "Yes", "overtime", "no overtime")))) |>
  mutate(across(-years, scales::percent_format(0.1)))
```

| years | still employed, no overtime | still employed, overtime |
|------:|:----------------------------|:-------------------------|
|     1 | 99.1%                       | 97.0%                    |
|     2 | 96.9%                       | 91.4%                    |
|     5 | 88.8%                       | 73.4%                    |

## 2. Log-rank test

Are the two curves different beyond chance?

``` r
survdiff(Surv(tenure_years, left) ~ overtime, data = hr)
```

    Call:
    survdiff(formula = Surv(tenure_years, left) ~ overtime, data = hr)

                    N Observed Expected (O-E)^2/E (O-E)^2/V
    overtime=No  1447      164    238.7      23.4      83.7
    overtime=Yes  553      168     93.3      59.8      83.7

     Chisq= 83.7  on 1 degrees of freedom, p= <2e-16 

## 3. Cox proportional hazards model

The Cox model estimates how each factor multiplies the **hazard**, the
instantaneous risk of leaving at any given tenure, without assuming a
shape for the baseline risk. Exponentiated coefficients are **hazard
ratios**.

``` r
cox <- coxph(Surv(tenure_years, left) ~ overtime + job_satisfaction + work_life_balance + engagement_score +
               log_income + distance_from_home_km + years_since_last_promotion + manager_rating, data = hr)
tidy(cox, exponentiate = TRUE, conf.int = TRUE) |>
  transmute(term, hazard_ratio = estimate, lower = conf.low, upper = conf.high, p = p.value) |>
  mutate(across(where(is.double), \(x) signif(x, 3))) |>
  arrange(p)
```

| term                       | hazard_ratio | lower | upper |        p |
|:---------------------------|-------------:|------:|------:|---------:|
| log_income                 |        0.230 | 0.181 | 0.292 | 0.00e+00 |
| overtimeYes                |        2.370 | 1.890 | 2.980 | 0.00e+00 |
| job_satisfaction           |        0.759 | 0.667 | 0.864 | 3.06e-05 |
| years_since_last_promotion |        0.894 | 0.829 | 0.963 | 3.20e-03 |
| work_life_balance          |        0.805 | 0.688 | 0.942 | 6.66e-03 |
| engagement_score           |        0.983 | 0.968 | 0.997 | 1.78e-02 |
| distance_from_home_km      |        1.010 | 0.991 | 1.020 | 4.06e-01 |
| manager_rating             |        0.974 | 0.854 | 1.110 | 6.96e-01 |

``` r
glance(cox) |> select(n, nevent, concordance, logLik, AIC) |> mutate(across(where(is.double), \(x) round(x, 3)))
```

|    n | nevent | concordance |    logLik |      AIC |
|-----:|-------:|------------:|----------:|---------:|
| 2000 |    332 |       0.785 | -2110.057 | 4236.114 |

A hazard ratio of 2 means the risk of leaving at any given tenure is
twice as high. `concordance` is the survival equivalent of AUC.

## 4. Check proportional hazards

The model assumes each factor’s effect is constant over tenure.
`cox.zph()` tests that with scaled Schoenfeld residuals; small p-values
flag effects that change over time.

``` r
cox.zph(cox)
```

                                 chisq df     p
    overtime                    0.7592  1 0.384
    job_satisfaction            0.0676  1 0.795
    work_life_balance           0.0686  1 0.793
    engagement_score            0.2154  1 0.643
    log_income                  3.9260  1 0.048
    distance_from_home_km       0.2501  1 0.617
    years_since_last_promotion 10.7439  1 0.001
    manager_rating              0.7094  1 0.400
    GLOBAL                     16.3044  8 0.038

Two variables fail here. `years_since_last_promotion` fails clearly, and
for a structural reason: it is bounded by tenure itself (nobody with one
year of service can be five years past a promotion), so its effect is
tangled up with the time scale. That also explains its odd-looking
hazard ratio below 1. Do not interpret it; drop it, or model it as a
time-varying covariate with proper promotion dates. `log_income` is
borderline.

If a variable fails, common fixes are to stratify on it (`strata(x)`) or
to let its effect vary with time (`tt()` terms).

## Takeaways

- Survival analysis uses **everyone**: stayers contribute information up
  to their current tenure (censoring) rather than being dropped.
- **Kaplan-Meier curves** show when people leave; the **log-rank test**
  compares groups.
- The **Cox model** gives hazard ratios for several factors at once.
- Always **check proportional hazards** before reporting a Cox model.

## Try next

1.  Plot Kaplan-Meier curves by `job_level`. Who leaves earliest?
2.  Stratify the Cox model by department with `strata(department)`. Do
    the hazard ratios change?
3.  Compare the Cox model’s conclusions with the logistic model in
    [people-analytics-projects](https://github.com/vijayphd/people-analytics-projects).
    What does each answer that the other cannot?
