<div align="center">

# Analytics Labs

**26 hands-on business analytics labs in Python and R. Each starts from a real decision, works through a real method on documented data, and ends with what a manager should do.**

Statistics · Regression · Machine learning · Forecasting · Optimisation · Marketing · Research methods

[![labs](https://github.com/vijayphd/analytics-labs/actions/workflows/labs.yml/badge.svg)](https://github.com/vijayphd/analytics-labs/actions/workflows/labs.yml)
[![Labs](https://img.shields.io/badge/labs-26-2b4c7e.svg)](#the-labs)
[![Python](https://img.shields.io/badge/Python-18%20notebooks-3776AB.svg?logo=python&logoColor=white)](requirements.txt)
[![R](https://img.shields.io/badge/R-8%20Quarto%20labs-276DC3.svg?logo=r&logoColor=white)](#run-the-r-labs)
[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey.svg)](https://github.com/vijayphd/teaching-datasets/blob/main/LICENSE-DATA)

</div>

<table>
  <tr>
    <td width="33%" align="center"><a href="labs/forecasting/sales-forecasting/sales-forecasting.ipynb"><img src="docs/gallery/sales-forecast.png" alt="Forecasts for the festive quarter against actual sales"></a><br><sub><b>Forecasting Diwali before it happens</b></sub></td>
    <td width="33%" align="center"><a href="labs/machine-learning/customer-segmentation/customer-segmentation.ipynb"><img src="docs/gallery/customer-segments.png" alt="Customer segments on two principal components"></a><br><sub><b>Five customer segments, found by k-means</b></sub></td>
    <td width="33%" align="center"><a href="labs/statistical-modelling/survival-analysis-in-r/survival-analysis-in-r.md"><img src="docs/gallery/survival-curves.png" alt="Kaplan-Meier curves of employee retention by overtime"></a><br><sub><b>When employees leave (R)</b></sub></td>
  </tr>
  <tr>
    <td align="center"><a href="labs/statistical-modelling/logistic-regression-credit-risk/logistic-regression-credit-risk.ipynb"><img src="docs/gallery/credit-cutoff.png" alt="Expected cost of a loan approval policy by cut-off"></a><br><sub><b>The cost-optimal credit cut-off</b></sub></td>
    <td align="center"><a href="labs/machine-learning/pca-and-factor-analysis/pca-and-factor-analysis.ipynb"><img src="docs/gallery/factor-loadings.png" alt="Rotated factor loadings of 22 survey items"></a><br><sub><b>Survey items finding their constructs</b></sub></td>
    <td align="center"><a href="labs/statistical-modelling/ab-testing/ab-testing.ipynb"><img src="docs/gallery/ab-peeking.png" alt="False-positive rate when peeking at an A/B test"></a><br><sub><b>What peeking does to an A/B test</b></sub></td>
  </tr>
</table>

## Why these labs

- **A decision in every lab.** Not "here is k-means" but "where should the retention budget go?". Each lab ends with takeaways for a manager and *try next* exercises for a student.
- **Data with a known truth.** All data is synthetic and documented in [teaching-datasets](https://github.com/vijayphd/teaching-datasets), with the effects built in on purpose. So you can check whether a method *recovers* the truth, and instructors know the right answers.
- **Honest analysis.** Baselines before fancy models, effect sizes next to p-values, prediction intervals, leakage checks, assumption tests. Several labs show a common method failing and why.
- **Runs anywhere.** Python labs open in Google Colab with one click; every notebook is saved with its outputs so you can read it on GitHub without running anything. R labs are Quarto files rendered to Markdown, so they read well here and run in RStudio or Positron.
- **Indian business context.** Rupees, lakh and crore, kharif and rabi crops, Diwali and Pongal sales, NBFC loans.

## Run one now

**In the browser:** click any **Open in Colab** badge below. The notebook fetches its data automatically.

**On your machine (Python):**

```bash
git clone https://github.com/vijayphd/analytics-labs.git
cd analytics-labs
pip install -r requirements.txt jupyterlab
jupyter lab
```

### Run the R labs

Install R (4.3 or later), [Quarto](https://quarto.org), and the packages once:

```r
install.packages(c("tidyverse", "broom", "car", "forecast", "psych", "GPArotation", "survival", "knitr", "rmarkdown"))
```

Then open any `.qmd` file in RStudio or Positron and run the chunks, or render it with `quarto render <file>.qmd`.

## The labs

### Foundations

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 01 | [**Descriptive statistics**](labs/foundations/descriptive-statistics/descriptive-statistics.ipynb) <sub>Python</sub> | What does this workforce look like, and which values are odd? | Mean vs median, IQR, grouped summaries, outliers within groups | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/foundations/descriptive-statistics/descriptive-statistics.ipynb) |
| 02 | [**Data cleaning**](labs/foundations/data-cleaning/data-cleaning.ipynb) <sub>Python</sub> | How do you clean a messy CRM export without losing or inventing data? | Profiling, label standardising, de-duplication, imputation flags, audit log | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/foundations/data-cleaning/data-cleaning.ipynb) |
| 03 | [**Data visualisation**](labs/foundations/data-visualisation/data-visualisation.ipynb) <sub>Python</sub> | Which charts answer a manager's question, and which only look busy? | Aggregation, small multiples, direct labels, decomposing an outcome | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/foundations/data-visualisation/data-visualisation.ipynb) |
| 04 | [**Sampling and the bootstrap**](labs/foundations/sampling-and-bootstrap/sampling-and-bootstrap.ipynb) <sub>Python</sub> | How close is a sample estimate, and how sure can we be? | Sampling distributions, CLT, confidence intervals, bootstrap | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/foundations/sampling-and-bootstrap/sampling-and-bootstrap.ipynb) |
| 05 | [**Hypothesis testing**](labs/foundations/hypothesis-testing/hypothesis-testing.ipynb) <sub>Python</sub> | Which of four HR hunches survive a test, and do the effects matter? | Chi-square, Mann-Whitney, ANOVA, Welch t, effect sizes, Holm correction | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/foundations/hypothesis-testing/hypothesis-testing.ipynb) |
| 06 | [**Tidyverse essentials**](labs/foundations/tidyverse-essentials-in-r/tidyverse-essentials-in-r.md) <sub>R</sub> | How do you go from a raw extract to manager-ready summaries in R? | dplyr verbs, tidyr reshaping, ggplot2 layers | [R source](labs/foundations/tidyverse-essentials-in-r/tidyverse-essentials-in-r.qmd) |

### Statistical modelling

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 07 | [**Linear regression**](labs/statistical-modelling/linear-regression/linear-regression.ipynb) <sub>Python</sub> | What drives crop yield, and what should we tell one farmer? | Fixed effects, quadratic terms, interactions, log outcome, prediction intervals | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/statistical-modelling/linear-regression/linear-regression.ipynb) |
| 08 | [**Logistic regression for credit risk**](labs/statistical-modelling/logistic-regression-credit-risk/logistic-regression-credit-risk.ipynb) <sub>Python</sub> | Who will default, and where should the approval cut-off be? | Odds ratios, ROC-AUC, precision-recall, calibration, cost-based cut-off | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/statistical-modelling/logistic-regression-credit-risk/logistic-regression-credit-risk.ipynb) |
| 09 | [**A/B testing**](labs/statistical-modelling/ab-testing/ab-testing.ipynb) <sub>Python</sub> | Did the new checkout page work, and what does peeking do? | Power and sample size, two-proportion test, CI for lift, sequential peeking | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/statistical-modelling/ab-testing/ab-testing.ipynb) |
| 10 | [**Multiple regression in R**](labs/statistical-modelling/regression-in-r/regression-in-r.md) <sub>R</sub> | The crop-yield model with lm(), broom and car | Nested F-tests, tidy tables, GVIF, prediction intervals | [R source](labs/statistical-modelling/regression-in-r/regression-in-r.qmd) |
| 11 | [**ANOVA in R**](labs/statistical-modelling/anova-in-r/anova-in-r.md) <sub>R</sub> | Does hybrid seed help every crop equally? | One- and two-way ANOVA, Tukey HSD, Welch, interactions on raw vs log scale | [R source](labs/statistical-modelling/anova-in-r/anova-in-r.qmd) |
| 12 | [**Logistic regression in R**](labs/statistical-modelling/logistic-regression-in-r/logistic-regression-in-r.md) <sub>R</sub> | How do you report a default model in a paper? | glm(), odds ratios, likelihood-ratio test, average marginal effects, AUC | [R source](labs/statistical-modelling/logistic-regression-in-r/logistic-regression-in-r.qmd) |
| 13 | [**Survival analysis in R**](labs/statistical-modelling/survival-analysis-in-r/survival-analysis-in-r.md) <sub>R</sub> | When do employees leave, and what speeds it up? | Censoring, Kaplan-Meier, log-rank test, Cox model, proportional-hazards check | [R source](labs/statistical-modelling/survival-analysis-in-r/survival-analysis-in-r.qmd) |

### Machine learning

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 14 | [**Decision trees and random forests**](labs/machine-learning/decision-trees-and-forests/decision-trees-and-forests.ipynb) <sub>Python</sub> | Can simple rules predict a poor harvest, and what does a forest add? | Tree depth and overfitting, random forest, permutation importance | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/machine-learning/decision-trees-and-forests/decision-trees-and-forests.ipynb) |
| 15 | [**Customer segmentation**](labs/machine-learning/customer-segmentation/customer-segmentation.ipynb) <sub>Python</sub> | Which natural customer groups exist, and do they differ in churn? | Scaling, k-means, elbow and silhouette, cluster profiling, PCA view | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/machine-learning/customer-segmentation/customer-segmentation.ipynb) |
| 16 | [**PCA and factor analysis**](labs/machine-learning/pca-and-factor-analysis/pca-and-factor-analysis.ipynb) <sub>Python</sub> | Do 22 survey items really measure five constructs? | Reverse-coded items, scree and parallel analysis, varimax loadings | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/machine-learning/pca-and-factor-analysis/pca-and-factor-analysis.ipynb) |
| 17 | [**Model validation**](labs/machine-learning/model-validation/model-validation.ipynb) <sub>Python</sub> | Should you believe a vendor's AUC of 0.999? | k-fold CV, pipelines, target leakage, learning curves | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/machine-learning/model-validation/model-validation.ipynb) |

### Forecasting

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 18 | [**Time-series decomposition**](labs/forecasting/time-series-decomposition/time-series-decomposition.ipynb) <sub>Python</sub> | Is this month's rise growth, season, festival or promotion? | Rolling averages, STL, residual events, regression on calendar effects | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/forecasting/time-series-decomposition/time-series-decomposition.ipynb) |
| 19 | [**Sales forecasting**](labs/forecasting/sales-forecasting/sales-forecasting.ipynb) <sub>Python</sub> | Which method should plan staff and stock for the festive quarter? | Baselines, Holt-Winters, SARIMAX with events and Fourier terms, bias | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/forecasting/sales-forecasting/sales-forecasting.ipynb) |
| 20 | [**Forecasting in R**](labs/forecasting/forecasting-in-r/forecasting-in-r.md) <sub>R</sub> | The festive-quarter forecast with the forecast package | msts, ets(), auto.arima() with xreg and Fourier terms, accuracy() | [R source](labs/forecasting/forecasting-in-r/forecasting-in-r.qmd) |

### Decision science

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 21 | [**Linear programming**](labs/decision-science/linear-programming/linear-programming.ipynb) <sub>Python</sub> | What product mix earns a dairy the most, and which bottleneck to relax? | linprog (HiGHS), shadow prices, what-if analysis, integer programming | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/decision-science/linear-programming/linear-programming.ipynb) |
| 22 | [**Inventory simulation**](labs/decision-science/inventory-simulation/inventory-simulation.ipynb) <sub>Python</sub> | Which reorder policy keeps rice on the shelf at least cost? | EOQ, safety stock, Monte Carlo with block bootstrap, service levels | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/decision-science/inventory-simulation/inventory-simulation.ipynb) |

### Marketing analytics

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 23 | [**Market basket analysis**](labs/marketing-analytics/market-basket-analysis/market-basket-analysis.ipynb) <sub>Python</sub> | Which products are really bought together? | Support, confidence, lift, the popular-item trap | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/marketing-analytics/market-basket-analysis/market-basket-analysis.ipynb) |
| 24 | [**RFM and customer lifetime value**](labs/marketing-analytics/rfm-and-clv/rfm-and-clv.ipynb) <sub>Python</sub> | Where should a fixed retention budget go? | RFM quintiles, rule-based segments, simple CLV, offer break-even | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vijayphd/analytics-labs/blob/main/labs/marketing-analytics/rfm-and-clv/rfm-and-clv.ipynb) |

### Research methods

| # | Lab | Business question | Methods | Open |
|---|---|---|---|---|
| 25 | [**Reliability and EFA in R**](labs/research-methods/reliability-and-efa-in-r/reliability-and-efa-in-r.md) <sub>R</sub> | Are the scales reliable, and do the items form clean constructs? | Alpha, omega, KMO, Bartlett, parallel analysis, oblimin EFA | [R source](labs/research-methods/reliability-and-efa-in-r/reliability-and-efa-in-r.qmd) |
| 26 | [**Thesis tables in R**](labs/research-methods/thesis-tables-in-r/thesis-tables-in-r.md) <sub>R</sub> | How do you produce the three tables every survey thesis needs? | Respondent profile, descriptives, correlations with alpha on the diagonal | [R source](labs/research-methods/thesis-tables-in-r/thesis-tables-in-r.qmd) |

## Learning paths

The numbers refer to the table above.

| If you are... | Start with |
|---|---|
| An **MBA student** in a first analytics course | 01 → 02 → 03 → 05 → 07 → 08 → 09 → 15 → 19 → 24 |
| A **PhD scholar** working with survey data | 06 → 05 → 10 → 11 → 12 → 16 → 25 → 26, then [sem-in-r](https://github.com/vijayphd/sem-in-r) |
| Moving into **machine learning for business** | 07 → 08 → 17 → 14 → 15 → 16 |
| Working in **operations or supply chain** | 18 → 19 → 20 → 22 → 21 |

## Data

Seven synthetic datasets, copied from [teaching-datasets](https://github.com/vijayphd/teaching-datasets) with full data dictionaries:

| Dataset | Rows | Used in |
|---|---|---|
| [`hr_employees`](data/hr_employees.md) | 2,000 | Descriptive statistics, sampling, hypothesis testing, tidyverse, survival |
| [`customers`](data/customers.md) | 4,000 | Data cleaning, segmentation, RFM and CLV |
| [`retail_sales`](data/retail_sales.md) | 3,655 | Visualisation, decomposition, forecasting (Python and R), inventory |
| [`crop_yield`](data/crop_yield.md) | 1,500 | Regression (Python and R), ANOVA, decision trees |
| [`loan_applications`](data/loan_applications.md) | 5,000 | Credit risk (Python and R), model validation |
| [`workplace_survey`](data/workplace_survey.md) | 600 | PCA and factor analysis, reliability and EFA, thesis tables |
| [`hr_recruitment`](data/hr_recruitment.md) | 3,000 | Used in [people-analytics-projects](https://github.com/vijayphd/people-analytics-projects) |

The A/B test, linear programme and market baskets are generated inside their notebooks with a fixed seed.

## For instructors

- Each lab fits a **60 to 90 minute session**: walk through it live, then set the *try next* items as homework.
- Because the data has documented built-in effects, you can grade answers against a known truth.
- Fork the repository and swap in your own datasets with the same column names; the notebooks still run.
- The theory behind the labs is in the free textbooks at [yuvijen.com](https://yuvijen.com): [Business Analytics](https://business-analytics.yuvijen.com/), [Decision Science](https://decision-science.yuvijen.com/), [Business Forecasting with R](https://business-forecasting-with-r.yuvijen.com/), [R Programming](https://r-programming.yuvijen.com/) and [HR Metrics and Analytics](https://hr-metrics-and-analytics.yuvijen.com/).

## Related repositories

- [**people-analytics-projects**](https://github.com/vijayphd/people-analytics-projects): five end-to-end HR analytics cases and a Streamlit app
- [**sem-in-r**](https://github.com/vijayphd/sem-in-r): the full CFA and SEM workflow for survey research
- [**teaching-datasets**](https://github.com/vijayphd/teaching-datasets): the generator behind all the data here

## Contributing

Found an error, a broken link or a confusing explanation? Please [open an issue](https://github.com/vijayphd/analytics-labs/issues). Ideas for new labs are welcome too; the bar is a real decision, documented data and an honest method.

## License

Code is [MIT](LICENSE). Data is [CC BY 4.0](https://github.com/vijayphd/teaching-datasets/blob/main/LICENSE-DATA). If you use the labs in teaching or research, a link back is appreciated.

---

<sub>Made by [Dr. Vijayakumar P](https://vijayphd.com) · Ph.D. (Management), MBA, UGC JRF · free open textbooks at [yuvijen.com](https://yuvijen.com) · [YouTube](https://www.youtube.com/@Yuvijen) · [LinkedIn](https://www.linkedin.com/in/vijaymbaphd)</sub>
