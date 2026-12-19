# Can routine lab measurements predict Vinho Verde quality scores?

A statistical modeling report in R, written for DATA2902 (Learning from Data) at the University of Sydney. It asks whether routine laboratory measurements can predict sensory panel quality scores for Portuguese Vinho Verde wines, as a cheaper way to prioritise samples for tasting.

**Read the report:** [wine_report_final.pdf](wine_report_final.pdf)

## Key results

- Modeled **5,318 de-duplicated wines** (1,359 red, 3,959 white) using eleven lab measurements per wine.
- A partial F-test rejected pooling red and white wines (p < 0.0001), so I fitted a separate model for each type.
- **Cross-validated RMSE of 0.66 (red) and 0.74 (white), which is 20% and 17% below a mean-only baseline.**
- Bootstrapping the whole model selection 500 times showed that only **alcohol and volatile acidity** were selected in at least 90% of resamples for both wine types.
- The models are good enough to prioritise samples for tasting, but not to replace the panel.

## Methods

- BIC-based model selection for multiple linear regression, with log transforms for skewed predictors and a dropped predictor (density) because of collinearity (VIF)
- Repeated 10-fold cross-validation, with model selection repeated inside each fold to avoid optimistic estimates
- Bootstrap stability analysis of the selection procedure (500 resamples)
- HC3 heteroscedasticity-robust confidence intervals
- Full diagnostics: residual, normality, influence and collinearity checks

## Reproducing the analysis

The report is a Quarto document, `wine_report.qmd`. It downloads the data directly from the UCI Machine Learning Repository when rendered, so no data file is included here.

1. Install [R](https://www.r-project.org/) and [Quarto](https://quarto.org/).
2. Install the packages: `install.packages(c("tidyverse", "broom", "car", "knitr", "sandwich", "lmtest"))`
3. Render the report: `quarto render wine_report.qmd`

## Data

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Modeling wine preferences by data mining from physicochemical properties.* Decision Support Systems, 47(4), 547-553. Data: [Wine Quality, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality).

## Limitations

The data cover one region and one period (2004 to 2007), so performance on current vintages is unknown. Confidence intervals do not account for uncertainty from choosing predictors.

---

Joseph Garey, University of Sydney
