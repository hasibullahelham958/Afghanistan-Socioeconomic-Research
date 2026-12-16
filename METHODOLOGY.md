# Research Methodology and Statistical Results

## Study design

This is an independent, quantitative, observational study of Afghanistan using annual World Bank indicators for 2001–2024. The analysis explores associations; it does not identify causal effects.

## Variables and sources

| Variable | World Bank indicator | Definition |
|---|---|---|
| GDP per capita | NY.GDP.PCAP.CD | GDP per capita (current US$) |
| Unemployment rate | SL.UEM.TOTL.ZS | Unemployment, total (% of total labor force; modeled ILO estimate) |
| Primary school enrollment | SE.PRM.ENRR | School enrollment, primary (% gross) |

Sources:
- https://data.worldbank.org/indicator/NY.GDP.PCAP.CD?locations=AF
- https://data.worldbank.org/indicator/SL.UEM.TOTL.ZS?locations=AF
- https://data.worldbank.org/indicator/SE.PRM.ENRR?locations=AF

## Data preparation

The original dataset contains 24 annual observations from 2001 through 2024. GDP per capita and unemployment are complete. Primary school gross enrollment is missing in 2020, 2021, 2022, and 2024, leaving 20 complete observations for analyses that include enrollment. No duplicate years or rows were identified.

For first-difference analysis, observations were sorted by year and annual differences were calculated. Only consecutive-year changes were retained. The unemployment-only first-difference model therefore uses 23 observations (2002–2024). The model including both unemployment and school-enrollment changes uses 18 observations (2002–2019), because school-enrollment observations are unavailable after 2019.

## Statistical methods

1. Descriptive statistics and time-series plots.
2. Pearson pairwise correlations.
3. Ordinary least squares (OLS) regressions in levels and first differences.
4. Newey–West/HAC standard errors to make inference more robust to heteroskedasticity and serial dependence.
5. Residual diagnostics: Breusch–Pagan, Breusch–Godfrey, Jarque–Bera, Durbin–Watson, and influence diagnostics.
6. Augmented Dickey–Fuller tests and an Engle–Granger cointegration test as exploratory time-series checks.
7. Exploratory Chow tests for selected potential break dates.
8. Sensitivity analysis, including leave-one-out checks.

## Main first-difference result

The main unemployment-only first-difference model has 23 observations and an OLS R-squared of approximately 0.117. With HAC standard errors, the estimated coefficient on the annual change in unemployment is approximately **−33.11** (p ≈ **0.043**).

Interpretation: within this sample, a one-percentage-point increase in the annual change in the unemployment rate is associated with approximately US$33.11 lower annual change in GDP per capita, on average. This is a conditional statistical association, not a causal effect.

Residual diagnostics for this model found no significant evidence of first-order autocorrelation (Breusch–Godfrey p ≈ 0.819) or heteroskedasticity (Breusch–Pagan p ≈ 0.931). The Jarque–Bera test rejected residual normality (p ≈ 0.00175), which warrants caution, particularly given the small sample.

## Additional model with education indicator

A multiple first-difference model including both unemployment change and school-enrollment change uses 18 observations. The unemployment-change coefficient is approximately −63.02 (HAC p ≈ 0.005); the school-enrollment-change coefficient is approximately −0.228 (HAC p ≈ 0.586). Adding school-enrollment change does not significantly improve the model in this small complete-case sample. This does not establish that education is economically unimportant.

## Time-series cautions

The level series show evidence consistent with non-stationarity in preliminary ADF tests. The Engle–Granger test for GDP per capita and unemployment did not find evidence of cointegration (p ≈ 0.915). Consequently, high fit in some level regressions should not be treated as evidence of a valid long-run relationship. First-difference results are emphasized for short-run association.

## Limitations

- GDP per capita is in current US dollars, not constant-price or inflation-adjusted dollars. Exchange-rate and price changes can affect it.
- Gross enrollment is not equivalent to attendance, completion, or education quality; gross enrollment rates may exceed 100%.
- Four school-enrollment years are missing.
- The sample is small for time-series estimation and structural-break testing.
- HAC standard errors adjust estimated uncertainty; they do not correct omitted variables, non-stationarity, measurement error, or model misspecification.
- Observational regressions do not establish causation.

## Reproducibility note

The repository should include the exact CSV data file (subject to source terms), the executed Jupyter/Colab notebook, and the final report. Before publication, re-run all sensitivity tables from the final corrected dataset and ensure the notebook reproduces the reported numbers.
