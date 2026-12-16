# Analyzing the Relationship Between Socioeconomic Indicators and Changes in GDP per Capita in Afghanistan (2001–2024)

**Independent Research Project**  
**Author:** Hasibullah Elham  
**Date:** December 2026

## Overview

This project examines the relationship between GDP per capita and selected socioeconomic indicators in Afghanistan from 2001 to 2024. The analysis uses World Bank data and regression-based methods, with particular attention to annual changes in the indicators.

## Research questions

1. How did GDP per capita, primary school gross enrollment, and unemployment evolve in Afghanistan between 2001 and 2024?
2. Are annual changes in unemployment associated with annual changes in GDP per capita?
3. Does the change in primary school gross enrollment add explanatory value to a first-difference regression model?

## Data sources

The indicators are sourced from the World Bank:

- GDP per capita (current US$), indicator **NY.GDP.PCAP.CD**: https://data.worldbank.org/indicator/NY.GDP.PCAP.CD?locations=AF
- Unemployment, total (% of total labor force; modeled ILO estimate), indicator **SL.UEM.TOTL.ZS**: https://data.worldbank.org/indicator/SL.UEM.TOTL.ZS?locations=AF
- School enrollment, primary (% gross), indicator **SE.PRM.ENRR**: https://data.worldbank.org/indicator/SE.PRM.ENRR?locations=AF

## Main approach

The project includes data cleaning, exploratory data analysis, correlation analysis, OLS regression, heteroskedasticity/autocorrelation-consistent (HAC/Newey–West) standard errors, residual diagnostics, stationarity checks, cointegration testing, structural-break exploration, and sensitivity analysis.

The principal short-run specification uses first differences. In the 23-observation sample, the HAC-adjusted estimate for the change in unemployment is negative (approximately **−33.11**) and statistically significant at the 5% level (p ≈ **0.043**). The model's R-squared is approximately **0.117**. This is an association, not evidence of causation.

A separate 18-observation comparison including changes in school enrollment found that the school-enrollment-change coefficient was not statistically significant (HAC p ≈ 0.586). The smaller sample results from missing school-enrollment observations.

## Important limitations

- GDP per capita is measured in **current US dollars**, not inflation-adjusted real terms. Changes can reflect exchange-rate and price movements as well as economic activity.
- Primary school gross enrollment is not the same as attendance or education quality, and its gross rate can exceed 100%.
- School-enrollment data are missing for 2020, 2021, 2022, and 2024.
- The annual sample is small, limiting statistical power and the reliability of complex time-series tests.
- Regression estimates describe conditional associations and should not be interpreted causally.

## Repository contents

- [Research report (PDF)](Afghanistan_Socioeconomic_Research_Report_Times_New_Roman_Fixed.pdf)
- [Research report (Word)](Afghanistan_Socioeconomic_Research_Report_Times_New_Roman_Fixed.docx)
- [Python analysis notebook](Afghanistan_Socioeconomic_Analysis%20(1).ipynb)
- [Source dataset (CSV)](Afghanistan_Socioeconomic_Data.csv)
- [Methodology](METHODOLOGY.md)
- [All research figures](figures/)

## Selected figures

The figures are stored separately in the `figures/` directory:

| Figure | Preview |
|---|---|
| Socioeconomic indicators | ![Socioeconomic indicators](figures/Afghanistan_Socioeconomic_Indicators.png) |
| GDP per capita, 2001–2024 | ![GDP per capita](figures/Afghanistan_GDP_Per_Capita_2001_2024.png) |
| GDP per capita – Figure 2 | [View PNG](figures/Afghanistan_GDP_Figure2_Fixed.png) |
| Primary school enrollment | ![School enrollment](figures/Afghanistan_School_Enrollment_2001_2024.png) |
| Unemployment rate | ![Unemployment rate](figures/Afghanistan_Unemployment_Rate_2001_2024.png) |
| Correlation heatmap | ![Correlation heatmap](figures/Afghanistan_Correlation_Heatmap.png) |
| Unemployment and GDP regression | ![Regression plot](figures/Unemployment_GDP_Regression.png) |
| Annotated unemployment–GDP regression | [View PNG](figures/Unemployment_GDP_Regression_Annotated.png) |
| Regression coefficients and confidence intervals | [View PNG](figures/Regression_Coefficients_Confidence_Intervals.png) |
| Residuals versus fitted values | [View PNG](figures/Residuals_vs_Fitted_Main_Model.png) |

## Reproducibility

The analysis was conducted in Python using Google Colab. The repository includes the analysis notebook and the CSV dataset used for the reported analysis. Open the notebook in Google Colab or Jupyter and run the cells in order.

## Citation

If you use or refer to this project, please cite it as:

Elham, H. (2026). *Analyzing the Relationship Between Socioeconomic Indicators and Changes in GDP per Capita in Afghanistan: A Regression-Based Study (2001–2024).* Independent Research Project.
