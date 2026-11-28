# Tidyverse essentials: the five verbs that do most of the work


**Level:** beginner · **Time:** about 40 minutes · **Language:** R ·
**Data:** [`hr_employees.csv`](../../../data/hr_employees.md)

**Question:** how do you go from a raw HR extract to the summaries and
charts a manager asks for, in a few readable lines of R?

**You will learn:** reading data with `readr`, the core `dplyr` verbs
(`filter`, `select`, `mutate`, `group_by` + `summarise`, `arrange`), the
pipe, reshaping with `tidyr`, and layered charts with `ggplot2`.

Open [`tidyverse-essentials-in-r.qmd`](tidyverse-essentials-in-r.qmd) in
RStudio or Positron to run it yourself.

``` r
library(tidyverse)

path <- "../../../data/hr_employees.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/hr_employees.csv"
hr <- read_csv(path)
glimpse(hr)
```

    Rows: 2,000
    Columns: 22
    $ employee_id                <chr> "E0001", "E0002", "E0003", "E0004", "E0005"~
    $ age                        <dbl> 54, 28, 23, 46, 35, 39, 25, 36, 46, 35, 53,~
    $ gender                     <chr> "Female", "Male", "Female", "Male", "Female~
    $ department                 <chr> "Sales", "Operations", "R&D", "R&D", "Opera~
    $ job_level                  <dbl> 2, 1, 1, 2, 1, 2, 1, 2, 4, 2, 2, 2, 2, 2, 3~
    $ education                  <chr> "Master", "Master", "Diploma", "Master", "B~
    $ city                       <chr> "Bengaluru", "Delhi NCR", "Chennai", "Pune"~
    $ tenure_years               <dbl> 1.2, 1.4, 2.0, 0.8, 0.9, 4.0, 3.4, 6.2, 11.~
    $ monthly_income_inr         <dbl> 47500, 27000, 22600, 67800, 22600, 51800, 2~
    $ performance_rating         <dbl> 3, 4, 3, 3, 5, 3, 4, 5, 3, 4, 3, 4, 3, 3, 4~
    $ engagement_score           <dbl> 87, 73, 85, 73, 96, 82, 76, 75, 80, 87, 77,~
    $ job_satisfaction           <dbl> 4, 3, 3, 1, 4, 1, 4, 1, 3, 4, 1, 4, 2, 2, 4~
    $ environment_satisfaction   <dbl> 4, 2, 4, 4, 3, 3, 2, 3, 4, 3, 3, 4, 1, 1, 1~
    $ work_life_balance          <dbl> 2, 2, 3, 3, 3, 4, 2, 2, 2, 1, 4, 2, 3, 3, 4~
    $ relationship_satisfaction  <dbl> 2, 3, 3, 4, 4, 2, 1, 2, 3, 2, 3, 1, 2, 3, 2~
    $ manager_rating             <dbl> 5, 3, 3, 3, 3, 4, 3, 5, 4, 4, 5, 4, 3, 2, 4~
    $ overtime                   <chr> "No", "No", "No", "No", "No", "No", "Yes", ~
    $ distance_from_home_km      <dbl> 22.4, 5.6, 11.4, 16.0, 1.9, 2.5, 10.2, 10.9~
    $ training_hours_last_year   <dbl> 2, 34, 25, 25, 0, 26, 41, 35, 25, 20, 39, 2~
    $ years_since_last_promotion <dbl> 1, 1, 2, 0, 1, 3, 0, 0, 4, 5, 1, 3, 4, 2, 1~
    $ absent_days_last_year      <dbl> 5, 15, 7, 5, 6, 12, 10, 11, 7, 7, 2, 9, 12,~
    $ attrition                  <chr> "No", "No", "No", "No", "No", "No", "Yes", ~

## 1. Pick rows and columns

`filter()` keeps rows that meet a condition; `select()` keeps columns.
The pipe `|>` passes the result of one step into the next, so the code
reads top to bottom like a recipe.

``` r
hr |>
  filter(department == "Sales", overtime == "Yes") |>
  select(employee_id, job_level, monthly_income_inr, engagement_score, attrition) |>
  head(6)
```

| employee_id | job_level | monthly_income_inr | engagement_score | attrition |
|:------------|----------:|-------------------:|-----------------:|:----------|
| E0009       |         4 |             129200 |               80 | No        |
| E0057       |         1 |              33700 |               79 | No        |
| E0071       |         3 |              74200 |               77 | Yes       |
| E0073       |         3 |              70900 |               78 | No        |
| E0094       |         1 |              31900 |               66 | Yes       |
| E0127       |         3 |              73800 |               65 | Yes       |

## 2. Create new columns

``` r
hr <- hr |>
  mutate(
    annual_income_lakh = monthly_income_inr * 12 / 1e5,
    left = attrition == "Yes",
    tenure_band = cut(tenure_years, c(0, 2, 5, 10, Inf), labels = c("<2 yrs", "2-5 yrs", "5-10 yrs", "10+ yrs"))
  )
hr |> count(tenure_band)
```

| tenure_band |   n |
|:------------|----:|
| \<2 yrs     | 413 |
| 2-5 yrs     | 803 |
| 5-10 yrs    | 602 |
| 10+ yrs     | 182 |

## 3. Summarise by group

`group_by()` + `summarise()` is the workhorse of reporting: one row per
group, any summaries you name.

``` r
by_dept <- hr |>
  group_by(department) |>
  summarise(
    employees = n(),
    median_income_lakh = median(annual_income_lakh),
    engagement = mean(engagement_score),
    attrition_rate = mean(left),
    .groups = "drop"
  ) |>
  arrange(desc(attrition_rate))
by_dept |> mutate(across(where(is.double), \(x) round(x, 3)))
```

| department | employees | median_income_lakh | engagement | attrition_rate |
|:-----------|----------:|-------------------:|-----------:|---------------:|
| Operations |       433 |              5.340 |     80.372 |          0.192 |
| R&D        |       408 |              6.726 |     79.243 |          0.184 |
| HR         |       134 |              5.304 |     80.284 |          0.179 |
| IT         |       366 |              6.516 |     79.730 |          0.161 |
| Sales      |       479 |              5.700 |     80.420 |          0.148 |
| Finance    |       180 |              6.150 |     81.889 |          0.111 |

## 4. Reshape: long and wide

Many charts and models want *long* data (one row per measurement).
`pivot_longer()` turns several rating columns into two: which rating,
and its value.

``` r
ratings <- hr |>
  select(employee_id, attrition, job_satisfaction, environment_satisfaction, work_life_balance, relationship_satisfaction) |>
  pivot_longer(-c(employee_id, attrition), names_to = "rating", values_to = "score")
head(ratings)
```

| employee_id | attrition | rating                    | score |
|:------------|:----------|:--------------------------|------:|
| E0001       | No        | job_satisfaction          |     4 |
| E0001       | No        | environment_satisfaction  |     4 |
| E0001       | No        | work_life_balance         |     2 |
| E0001       | No        | relationship_satisfaction |     2 |
| E0002       | No        | job_satisfaction          |     3 |
| E0002       | No        | environment_satisfaction  |     2 |

``` r
ratings |>
  group_by(rating, attrition) |>
  summarise(mean_score = mean(score), .groups = "drop") |>
  pivot_wider(names_from = attrition, values_from = mean_score, names_prefix = "attrition_") |>
  mutate(gap = attrition_No - attrition_Yes) |>
  arrange(desc(gap))
```

| rating                    | attrition_No | attrition_Yes |       gap |
|:--------------------------|-------------:|--------------:|----------:|
| job_satisfaction          |     2.791367 |      2.313253 | 0.4781139 |
| work_life_balance         |     2.794364 |      2.566265 | 0.2280994 |
| relationship_satisfaction |     2.696643 |      2.599398 | 0.0972451 |
| environment_satisfaction  |     2.740408 |      2.686747 | 0.0536607 |

The ratings with the largest gap between stayers and leavers are the
first places to look in an exit-risk analysis.

## 5. Charts with ggplot2

A ggplot is built in layers: data, aesthetic mappings (`aes`), geometric
objects (`geom_*`), then scales, facets and labels.

``` r
ggplot(by_dept, aes(x = attrition_rate, y = reorder(department, attrition_rate))) +
  geom_col(fill = "#2b4c7e") +
  geom_text(aes(label = scales::percent(attrition_rate, 0.1)), hjust = -0.1, size = 3.5) +
  scale_x_continuous(labels = scales::percent, expand = expansion(mult = c(0, 0.15))) +
  labs(title = "Attrition by department", x = "Share who left during the year", y = NULL) +
  theme_minimal(base_size = 12)
```

![](tidyverse-essentials-in-r_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
hr |>
  ggplot(aes(x = factor(job_level), y = annual_income_lakh, fill = gender)) +
  geom_boxplot(outlier.size = 0.6) +
  scale_fill_manual(values = c(Female = "#e08e45", Male = "#2b4c7e")) +
  labs(title = "Annual income by job level and gender", x = "Job level", y = "INR lakh per year", fill = NULL) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "top")
```

![](tidyverse-essentials-in-r_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
hr |>
  ggplot(aes(x = engagement_score, fill = attrition)) +
  geom_density(alpha = 0.5) +
  facet_wrap(~ overtime, labeller = labeller(overtime = c(No = "No overtime", Yes = "Regular overtime"))) +
  scale_fill_manual(values = c(No = "#9fb3c8", Yes = "#c0392b")) +
  labs(title = "Leavers are less engaged, with or without overtime", x = "Engagement score", y = "Density", fill = "Left?") +
  theme_minimal(base_size = 12)
```

![](tidyverse-essentials-in-r_files/figure-commonmark/unnamed-chunk-8-1.png)

## Takeaways

- Five verbs (`filter`, `select`, `mutate`, `group_by` + `summarise`,
  `arrange`) cover most data preparation.
- Write each analysis as a **pipeline** that reads top to bottom.
- Reshape to **long** format for grouped summaries and faceted charts.
- Build charts in **layers**, and put the finding in the title.

## Try next

1.  Which city has the highest share of employees on overtime? Answer in
    one pipeline.
2.  Make a heat map (`geom_tile`) of attrition rate by department and
    job level.
3.  Re-create the Python [descriptive statistics
    lab](../descriptive-statistics/descriptive-statistics.ipynb) summary
    table in R.
