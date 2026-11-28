# Reliability and exploratory factor analysis in R


**Level:** intermediate · **Time:** about 45 minutes · **Language:** R ·
**Data:** [`workplace_survey.csv`](../../../data/workplace_survey.md),
600 respondents, 22 Likert items

**Question:** before testing any hypotheses, a survey researcher must
show the scales are reliable and measure what they claim. Do the 22
items form five clean constructs?

**You will learn:** Cronbach’s alpha and McDonald’s omega with `psych`,
how alpha exposes a reverse-coded item, KMO and Bartlett’s test,
parallel analysis for the number of factors, and an oblique EFA with a
clean loading table. The confirmatory next step (CFA, CR, AVE, HTMT,
invariance, SEM) is in [sem-in-r](https://github.com/vijayphd/sem-in-r).

``` r
library(tidyverse)
library(psych)

path <- "../../../data/workplace_survey.csv"
if (!file.exists(path)) path <- "https://raw.githubusercontent.com/vijayphd/analytics-labs/main/data/workplace_survey.csv"
survey <- read_csv(path)
constructs <- list(PP = paste0("PP", 1:5), PSS = paste0("PSS", 1:4), WE = paste0("WE", 1:4),
                   CWI = paste0("CWI", 1:4), UPB = paste0("UPB", 1:5))
items <- unlist(constructs, use.names = FALSE)
```

## 1. Reliability, first pass

``` r
alpha_table <- function(data) {
  imap_dfr(constructs, \(cols, name) {
    a <- suppressWarnings(alpha(data[cols], check.keys = FALSE))
    tibble(construct = name, items = length(cols), alpha = a$total$raw_alpha,
           lowest_item_total_r = min(a$item.stats$r.drop), weakest_item = rownames(a$item.stats)[which.min(a$item.stats$r.drop)])
  }) |> mutate(across(where(is.double), \(x) round(x, 3)))
}
alpha_table(survey)
```

    Some items ( PP5 ) were negatively correlated with the first principal component and 
    probably should be reversed.  
    To do this, run the function again with the 'check.keys=TRUE' option

| construct | items | alpha | lowest_item_total_r | weakest_item |
|:----------|------:|------:|--------------------:|:-------------|
| PP        |     5 | 0.411 |              -0.752 | PP5          |
| PSS       |     4 | 0.699 |               0.195 | PSS4         |
| WE        |     4 | 0.865 |               0.679 | WE2          |
| CWI       |     4 | 0.839 |               0.645 | CWI4         |
| UPB       |     5 | 0.890 |               0.685 | UPB5         |

Performance pressure has a *negative* item-total correlation for `PP5`.
That is the signature of a **reverse-worded item** that was not
reverse-scored. `psych::alpha()` warns about this when
`check.keys = FALSE`. Reverse it (6 − score on a 1-5 scale) and
recompute.

``` r
survey <- survey |> mutate(PP5 = 6 - PP5)
alpha_table(survey)
```

| construct | items | alpha | lowest_item_total_r | weakest_item |
|:----------|------:|------:|--------------------:|:-------------|
| PP        |     5 | 0.890 |               0.691 | PP2          |
| PSS       |     4 | 0.699 |               0.195 | PSS4         |
| WE        |     4 | 0.865 |               0.679 | WE2          |
| CWI       |     4 | 0.839 |               0.645 | CWI4         |
| UPB       |     5 | 0.890 |               0.685 | UPB5         |

`PSS4` is now the weakest item: its item-total correlation is low and
supervisor-support alpha would rise without it. Check “alpha if item
deleted”:

``` r
alpha(survey[constructs$PSS])$alpha.drop |> select(raw_alpha) |> round(3)
```

|      | raw_alpha |
|:-----|----------:|
| PSS1 |     0.536 |
| PSS2 |     0.559 |
| PSS3 |     0.591 |
| PSS4 |     0.796 |

**Omega** is often preferred to alpha because it does not assume all
items load equally:

``` r
map_dbl(constructs, \(cols) omega(survey[cols], nfactors = 1, plot = FALSE)$omega.tot) |> round(3)
```

       PP   PSS    WE   CWI   UPB 
    0.891 0.731 0.867 0.839 0.891 

## 2. Is the data suitable for factor analysis?

KMO above about 0.8 is good; Bartlett’s test should reject the
hypothesis that the items are uncorrelated.

``` r
kmo <- KMO(survey[items])
round(kmo$MSA, 3)
```

    [1] 0.895

``` r
cortest.bartlett(cor(survey[items]), n = nrow(survey))[c("chisq", "df", "p.value")]
```

    $chisq
    [1] 6464.104

    $df
    [1] 231

    $p.value
    [1] 0

## 3. How many factors?

Parallel analysis compares the eigenvalues of the data with those of
random data of the same size.

``` r
pa <- fa.parallel(survey[items], fm = "ml", fa = "fa", plot = TRUE, main = "Parallel analysis")
```

![](reliability-and-efa-in-r_files/figure-commonmark/unnamed-chunk-7-1.png)

    Parallel analysis suggests that the number of factors =  5  and the number of components =  NA 

``` r
pa$nfact
```

    [1] 5

## 4. Exploratory factor analysis

Maximum likelihood extraction with an **oblique** rotation (oblimin),
because constructs in social science are usually correlated. Loadings
below 0.30 are hidden to make the pattern readable.

``` r
efa <- fa(survey[items], nfactors = 5, fm = "ml", rotate = "oblimin")
loads <- unclass(efa$loadings)
# name each factor after the construct whose items load most on it
names_f <- apply(loads, 2, \(col) str_remove(names(which.max(abs(col))), "\\d+$"))
colnames(loads) <- names_f
loads <- loads[, names(constructs)]
loads_tbl <- as_tibble(round(loads, 2), rownames = "item") |>
  mutate(across(-item, \(x) ifelse(abs(x) < 0.30, "", sprintf("%.2f", x))),
         communality = round(efa$communality[item], 2))
loads_tbl
```

| item | PP   | PSS  | WE   | CWI  | UPB  | communality |
|:-----|:-----|:-----|:-----|:-----|:-----|------------:|
| PP1  | 0.86 |      |      |      |      |        0.72 |
| PP2  | 0.73 |      |      |      |      |        0.54 |
| PP3  | 0.79 |      |      |      |      |        0.61 |
| PP4  | 0.73 |      |      |      |      |        0.58 |
| PP5  | 0.81 |      |      |      |      |        0.66 |
| PSS1 |      | 0.79 |      |      |      |        0.65 |
| PSS2 |      | 0.72 |      |      |      |        0.55 |
| PSS3 |      | 0.72 |      |      |      |        0.51 |
| PSS4 |      |      |      |      |      |        0.06 |
| WE1  |      |      | 0.79 |      |      |        0.65 |
| WE2  |      |      | 0.74 |      |      |        0.55 |
| WE3  |      |      | 0.61 |      |      |        0.62 |
| WE4  |      |      | 0.87 |      |      |        0.72 |
| CWI1 |      |      |      | 0.78 |      |        0.62 |
| CWI2 |      |      |      | 0.72 |      |        0.60 |
| CWI3 |      |      |      | 0.69 |      |        0.55 |
| CWI4 |      |      |      | 0.76 |      |        0.53 |
| UPB1 |      |      |      |      | 0.82 |        0.67 |
| UPB2 |      |      |      |      | 0.85 |        0.71 |
| UPB3 |      |      |      |      | 0.76 |        0.64 |
| UPB4 |      |      |      |      | 0.74 |        0.57 |
| UPB5 |      |      |      |      | 0.75 |        0.54 |

``` r
round(efa$Phi[match(names(constructs), names_f), match(names(constructs), names_f)] |> `dimnames<-`(list(names(constructs), names(constructs))), 2)
```

           PP   PSS   WE  CWI   UPB
    PP   1.00 -0.23 0.22 0.27  0.45
    PSS -0.23  1.00 0.36 0.15 -0.40
    WE   0.22  0.36 1.00 0.55  0.00
    CWI  0.27  0.15 0.55 1.00  0.04
    UPB  0.45 -0.40 0.00 0.04  1.00

``` r
efa$TLI; efa$RMSEA["RMSEA"]
```

    [1] 0.9981438

          RMSEA 
    0.008955664 

Two items need a decision before the confirmatory stage. `PSS4` loads on
nothing (communality near zero). `WE3` has the lowest engagement loading
despite a healthy communality, which means part of what it shares is
with another factor: an orthogonal (varimax) rotation shows it
cross-loading on creative work involvement (see the Python [PCA and
factor analysis
lab](../../machine-learning/pca-and-factor-analysis/pca-and-factor-analysis.ipynb)),
while the oblique rotation here absorbs some of that overlap into the
WE-CWI factor correlation. Whether to drop, keep or reword such items is
the researcher’s call, and it must be justified in the write-up.

## Takeaways

- Run **reliability first**; a negative item-total correlation means a
  reverse-coded item.
- Report **alpha and omega**, with “alpha if item deleted” for weak
  items.
- Use **KMO**, **Bartlett** and **parallel analysis** to justify the
  EFA.
- Use **oblique** rotation for correlated constructs, and resolve weak
  and cross-loading items before CFA.

## Try next

1.  Drop `PSS4` and re-run the EFA. What happens to the PSS factor and
    the overall fit?
2.  Run `fa()` with `rotate = "varimax"` and compare the loadings. Why
    do they barely change here?
3.  Take the cleaned item set to
    [sem-in-r](https://github.com/vijayphd/sem-in-r) and run the CFA.
