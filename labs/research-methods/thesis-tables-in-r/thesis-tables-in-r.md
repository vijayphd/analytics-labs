# Thesis tables in R: profile, descriptives and correlations


**Level:** beginner to intermediate · **Time:** about 30 minutes ·
**Language:** R · **Data:**
[`workplace_survey.csv`](../../../data/workplace_survey.md)

**Question:** almost every survey-based thesis or paper needs the same
three tables: a respondent profile, descriptive statistics for each
construct, and a correlation matrix with reliabilities on the diagonal.
How do you produce them reproducibly, so they update when the data does?

**You will learn:** frequency tables with percentages, construct scores,
skewness and kurtosis for normality screening, a correlation matrix with
significance stars and Cronbach’s alpha on the diagonal, and exporting
tables to CSV for Word.

``` r
library(tidyverse)
library(psych)
library(knitr)

path <- "../../../data/workplace_survey.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/workplace_survey.csv"
survey <- read_csv(path) |> mutate(PP5 = 6 - PP5)   # PP5 is reverse-worded
constructs <- list(`Performance pressure` = paste0("PP", 1:5), `Supervisor support` = paste0("PSS", 1:4),
                   `Work engagement` = paste0("WE", 1:4), `Creative work involvement` = paste0("CWI", 1:4),
                   `Unethical pro-org. behaviour` = paste0("UPB", 1:5))
```

## Table 1. Respondent profile

``` r
profile <- survey |>
  select(Gender = gender, Sector = sector, `Age group` = age_group, Tenure = tenure_group) |>
  pivot_longer(everything(), names_to = "Characteristic", values_to = "Category") |>
  count(Characteristic, Category, name = "n") |>
  group_by(Characteristic) |>
  mutate(`%` = round(100 * n / sum(n), 1)) |>
  ungroup() |>
  mutate(Characteristic = factor(Characteristic, c("Gender", "Age group", "Tenure", "Sector")),
         Category = fct_relevel(Category, "<2 yrs", "2-5 yrs", "6-10 yrs", ">10 yrs", after = Inf)) |>
  arrange(Characteristic, Category)
kable(profile, caption = sprintf("Table 1. Profile of respondents (N = %d)", nrow(survey)))
```

| Characteristic | Category      |   n |    % |
|:---------------|:--------------|----:|-----:|
| Gender         | Female        | 255 | 42.5 |
| Gender         | Male          | 345 | 57.5 |
| Age group      | 21-30         | 237 | 39.5 |
| Age group      | 31-40         | 205 | 34.2 |
| Age group      | 41-50         | 117 | 19.5 |
| Age group      | 51+           |  41 |  6.8 |
| Tenure         | \<2 yrs       | 128 | 21.3 |
| Tenure         | 2-5 yrs       | 212 | 35.3 |
| Tenure         | 6-10 yrs      | 156 | 26.0 |
| Tenure         | \>10 yrs      | 104 | 17.3 |
| Sector         | Banking       | 137 | 22.8 |
| Sector         | IT            | 188 | 31.3 |
| Sector         | Manufacturing | 153 | 25.5 |
| Sector         | Services      | 122 | 20.3 |

Table 1. Profile of respondents (N = 600)

## Table 2. Descriptive statistics

Construct scores are the mean of their items. Skewness and kurtosis
within ±2 are a common rule of thumb for approximate normality (George &
Mallery); with large samples, judge by the size of the values, not by
significance tests.

``` r
scores <- map_dfc(constructs, \(cols) rowMeans(survey[cols]))
desc <- describe(scores) |> as.data.frame() |> rownames_to_column("Construct") |>
  transmute(Construct, Items = lengths(constructs)[Construct], Mean = mean, SD = sd, Min = min, Max = max,
            Skewness = skew, Kurtosis = kurtosis)
desc |> mutate(across(where(is.double), \(x) round(x, 2))) |>
  kable(caption = "Table 2. Descriptive statistics of study constructs (5-point scales)")
```

| Construct                    | Items | Mean |   SD |  Min |  Max | Skewness | Kurtosis |
|:-----------------------------|------:|-----:|-----:|-----:|-----:|---------:|---------:|
| Performance pressure         |     5 | 2.98 | 0.85 | 1.00 | 5.00 |     0.01 |    -0.37 |
| Supervisor support           |     4 | 3.02 | 0.74 | 1.00 | 4.75 |    -0.01 |    -0.33 |
| Work engagement              |     4 | 2.95 | 0.88 | 1.00 | 5.00 |     0.00 |    -0.63 |
| Creative work involvement    |     4 | 3.11 | 0.80 | 1.25 | 5.00 |     0.13 |    -0.34 |
| Unethical pro-org. behaviour |     5 | 2.52 | 0.83 | 1.00 | 5.00 |     0.37 |    -0.24 |

Table 2. Descriptive statistics of study constructs (5-point scales)

## Table 3. Correlations with reliabilities

The diagonal shows Cronbach’s alpha in brackets. Stars mark
significance: \* p \< .05, \*\* p \< .01, \*\*\* p \< .001.

``` r
ct <- corr.test(scores)
alphas <- map_dbl(constructs, \(cols) alpha(survey[cols])$total$raw_alpha)
star <- function(p) case_when(p < .001 ~ "***", p < .01 ~ "**", p < .05 ~ "*", TRUE ~ "")
k <- length(constructs)
cells <- matrix("", k, k, dimnames = list(paste0(seq_len(k), ". ", names(constructs)), seq_len(k)))
for (i in seq_len(k)) for (j in seq_len(k)) {
  if (i == j) cells[i, j] <- paste0("(", sub("^0", "", sprintf("%.2f", alphas[i])), ")")
  if (i > j)  cells[i, j] <- paste0(sub("^(-?)0", "\\1", sprintf("%.2f", ct$r[i, j])), star(ct$p[i, j]))
}
corr_table <- as_tibble(cells, rownames = "Construct") |>
  mutate(Mean = round(desc$Mean, 2), SD = round(desc$SD, 2), .after = Construct)
kable(corr_table, caption = sprintf("Table 3. Means, standard deviations, correlations and reliabilities (N = %d)", nrow(survey)))
```

| Construct | Mean | SD | 1 | 2 | 3 | 4 | 5 |
|:---|---:|---:|:---|:---|:---|:---|:---|
| 1\. Performance pressure | 2.98 | 0.85 | (.89) |  |  |  |  |
| 2\. Supervisor support | 3.02 | 0.74 | -.18\*\*\* | (.70) |  |  |  |
| 3\. Work engagement | 2.95 | 0.88 | .20\*\*\* | .32\*\*\* | (.86) |  |  |
| 4\. Creative work involvement | 3.11 | 0.80 | .24\*\*\* | .12\*\* | .52\*\*\* | (.84) |  |
| 5\. Unethical pro-org. behaviour | 2.52 | 0.83 | .42\*\*\* | -.33\*\*\* | -.01 | .04 | (.89) |

Table 3. Means, standard deviations, correlations and reliabilities (N =
600)

APA style drops the leading zero for values that cannot exceed 1
(correlations, p-values), which the code above does.

## Exporting

``` r
dir.create("tables", showWarnings = FALSE)
write_csv(profile, "tables/table1_profile.csv")
write_csv(desc, "tables/table2_descriptives.csv")
write_csv(corr_table, "tables/table3_correlations.csv")
```

Open the CSVs in Excel and paste into Word, or render this file straight
to Word with `quarto render thesis-tables-in-r.qmd --to docx`. Packages
such as `flextable`, `gt` and `apaTables` produce fully formatted APA
tables if you install them.

## Takeaways

- Generate thesis tables **from code**, so a corrected data file updates
  every table at once.
- Report **reliability on the diagonal** of the correlation table;
  reviewers look for it.
- Screen **skewness and kurtosis** by size, not by significance tests,
  in large samples.
- Remember to **reverse-score** reverse-worded items before building
  construct scores.

## Try next

1.  Add a column to Table 2 with the share of respondents above the
    scale midpoint (3).
2.  Produce Table 3 separately for men and women. Do any correlations
    differ noticeably?
3.  Add square roots of AVE from a CFA (see
    [sem-in-r](https://github.com/vijayphd/sem-in-r)) to build a
    Fornell-Larcker table.
