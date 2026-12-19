# Dynamics, Complexity, Memory, and Structural Changes in Monthly Precipitation in Diyarbakır, Türkiye

## Research Overview

This project examines the temporal organization of monthly precipitation in Diyarbakır, Türkiye, using a multi-method hydroclimatological time-series framework. Rather than relying exclusively on linear trends or changes in annual totals, the analysis investigates how precipitation variability is distributed across the seasonal cycle, how irregular its temporal structure is, whether it exhibits persistence, and whether its statistical behaviour changes over time.

The analytical framework combines conventional precipitation climatology with concentration indices, information-theoretic measures, entropy-based complexity metrics, long-range dependence diagnostics, continuous wavelet analysis, Bayesian change-point detection, and quantile regression.

**Research focus:** precipitation seasonality, concentration, complexity, memory, multi-scale variability, structural change, and distributional dynamics.

## Research Question

> Have the temporal structure and statistical characteristics of monthly precipitation in Diyarbakır changed beyond variations in mean or annual precipitation totals?

The project addresses this question through complementary analyses. Each method describes a different property of the precipitation series; the results should therefore be interpreted jointly rather than as interchangeable measures.

## Study Area and Data

- **Study area:** Diyarbakır, Türkiye
- **Climate variable:** precipitation
- **Temporal resolution:** monthly
- **Input format expected by the scripts:** Excel workbook (`Yagis.xlsx`)
- **Expected input columns:** year, month, precipitation
- **Preprocessing:** records coded as month 13 are excluded; year, month, and precipitation are converted to numeric values.
- **Temporal coverage:** the exact start and end years are not documented in the repository and should be reported after checking the original workbook.

The current repository contains the analysis scripts and visual outputs, but does not include the source workbook or machine-readable result tables. Consequently, the temporal coverage and numerical estimates cannot yet be independently reproduced from the repository alone.

## Analytical Framework

| Research dimension | Method | Analytical purpose |
|---|---|---|
| Seasonal behaviour | Monthly climatology | Describe the mean and standard deviation of precipitation by calendar month |
| Precipitation concentration | Precipitation Concentration Index (PCI) | Quantify the concentration of annual precipitation among months |
| Information distribution | Shannon entropy and Pielou evenness | Measure the evenness of monthly precipitation distribution |
| Temporal complexity | Sample Entropy (SampEn) | Evaluate the regularity and complexity of the precipitation sequence |
| Ordinal complexity | Normalized Permutation Entropy (NPE) | Characterize temporal ordering patterns |
| Memory and persistence | Rescaled-range (R/S) analysis | Estimate long-range dependence using the Hurst exponent |
| Memory sensitivity analysis | Detrended Fluctuation Analysis (DFA) | Provide a complementary scaling estimate |
| Multi-scale variability | Continuous Wavelet Transform (CWT) | Examine how variability is distributed across time scales |
| Structural change | Bayesian Change-Point (BCP) analysis | Estimate posterior probabilities of changes in annual precipitation behaviour |
| Distributional trends | Quantile regression | Compare temporal slopes across low, median, and high annual precipitation quantiles |

## Results and Figures

The figures below are the visual outputs currently stored in the repository. They are presented as diagnostic and exploratory evidence. Since numerical result tables and the original input data are not committed, this README does not assign unverified values to trend slopes, entropy estimates, Hurst exponents, wavelet periods, posterior probabilities, or change-point years.

### 1. Monthly and Annual Precipitation Behaviour

![Monthly precipitation climatology](0d23e77b-2e12-4d8c-b46a-512d300de47a.png)

*Figure 1. Monthly precipitation climatology, including mean precipitation and standard deviation.*

![Precipitation time-series overview](1a0fd506-aff1-4190-9579-9c4a092b7674.png)

*Figure 2. Additional precipitation variability diagnostic.*

### 2. Precipitation Concentration and Seasonality

![Precipitation concentration index](2864e3f5-cda2-41a5-a0bc-7f1301695d40.png)

*Figure 3. Precipitation concentration diagnostic. The PCI is calculated annually from the monthly precipitation distribution.*

![Additional concentration diagnostic](8f1f5a5f-5189-4d57-a2dc-f8ea0dedd900.png)

*Figure 4. Supplementary concentration-related visual output.*

![Seasonal precipitation distribution](a47352e0-e406-4cfc-bd3e-3d1260c28471.png)

*Figure 5. Seasonal distribution diagnostic.*

![Seasonal and annual variability](a570d4a8-d964-407c-bc5d-3674036bc22a.png)

*Figure 6. Additional annual or seasonal precipitation diagnostic.*

### 3. Shannon Entropy and Evenness

![Shannon entropy and evenness](3a334a42-5b24-4469-8d1a-676b024834e5.png)

*Figure 7. Entropy-based assessment of the distribution of monthly precipitation.*

![Entropy diagnostic](b21b258a-b5ac-4078-ac98-ec7250e12433.png)

*Figure 8. Supplementary entropy-related visual output.*

The Shannon entropy calculation describes how evenly annual precipitation is distributed among the twelve calendar months. Pielou's evenness expresses the observed entropy relative to its theoretical maximum, log(12). These measures describe within-year distribution; they should not be interpreted as direct measures of rainfall amount.

### 4. Sample Entropy and Temporal Complexity

![Sample entropy dynamics](f1b08751-973c-4285-b8ec-cd20be0c7097.png)

*Figure 9. Entropy-based temporal complexity diagnostic.*

![Additional sample entropy output](d7579416-912f-4393-968d-dfa45b030f0f.png)

*Figure 10. Supplementary complexity diagnostic.*

The Sample Entropy script uses embedding dimension m = 2 and a tolerance based on 0.2 times the standard deviation. It also calculates a 120-month rolling estimate. Lower or higher entropy values should be interpreted in relation to the chosen parameters and the properties of the input series.

### 5. Permutation Entropy

![Hurst exponent analysis](41105c8a-e7b7-44b8-8069-7ef97fa8dd96.png)

*Figure 11. Hurst-exponent and precipitation-memory diagnostic.*

![Additional permutation entropy output](f5dc9339-a675-4f48-b22e-f802e1b6dc3c.png)

*Figure 12. Supplementary entropy-related visual output.*

The permutation entropy implementation uses an embedding dimension of three and a delay of one month, with normalization by log(3!). The rolling analysis uses a 120-month window. Tied values and missing-month handling should be assessed before treating the resulting ordinal patterns as fully comparable through time.

### 6. Long-Range Dependence and Memory

![Continuous wavelet power spectrum](51a68513-8ab1-4ccc-a0b8-880815f7dc99.png)

*Figure 13. Continuous wavelet analysis of precipitation variability across time scales.*

![Precipitation regime diagnostic](6e1a8c7c-4fd7-4617-8c91-73cf47c3d7be.png)

*Figure 14. Precipitation-regime diagnostic.*

The Hurst analysis compares classical R/S estimates with DFA scaling estimates, including 120-month rolling windows. Agreement between methods can provide useful sensitivity evidence, but neither estimate alone proves a physical memory mechanism. Trends, seasonality, non-stationarity, and finite sample length can influence scaling estimates.

### 7. Wavelet-Based Multi-Scale Variability

![Bayesian change-point analysis](6bbea741-414e-4324-ae9b-b46b770bac69.png)

*Figure 15. Bayesian change-point diagnostic.*

The CWT script specifies monthly sampling (dt = 1/12), a period range from 1/6 to 8 years, and 100 simulations for significance calculations. The resulting spectrum is intended to identify time-localized variability at different scales. Interpretation should account for the cone of influence, edge effects, and the relatively small number of Monte Carlo simulations.

### 8. Bayesian Structural Change and Distributional Dynamics

![Bayesian change-point analysis](7c34239e-8be0-4f77-94bc-f2f20aa6af44.png)

*Figure 16. Quantile-regression-related diagnostic.*

The Bayesian change-point script applies the BCP model to annual precipitation totals and extracts posterior change probabilities. The quantile-regression script separately estimates annual precipitation trends at the 10th, 25th, 50th, 75th, and 90th quantiles. Their numerical outputs should be exported and reported before specific break years or quantile trends are claimed.

## Reproducible Workflow

The repository contains nine numbered R scripts:

| Script | Main task |
|---|---|
| `1..R` | Monthly climatology: mean precipitation and standard deviation |
| `2..R` | Annual PCI, Shannon-based concentration, and seasonal precipitation shares |
| `3..R` | Annual Shannon entropy, Pielou evenness, and entropy anomalies |
| `4..R` | Overall and 120-month rolling Sample Entropy |
| `5..R` | Overall and 120-month rolling normalized Permutation Entropy |
| `6..R` | R/S Hurst exponent, DFA, and rolling memory estimates |
| `7..R` | Continuous Wavelet Transform of monthly precipitation |
| `8..R` | Bayesian change-point analysis of annual precipitation totals |
| `9..R` | OLS and quantile regression of annual precipitation totals |

Most scripts request the input workbook interactively through `file.choose()`. Place the data in an Excel workbook with the expected three-column structure, then run the scripts in an R environment with the packages specified at the beginning of each script.

## Methodological Notes and Reproducibility Improvements

The current scripts provide a broad exploratory framework. The following points should be addressed before the results are treated as publication-ready:

1. **Document the observation period and data source.** Add the station/source metadata, units, exact start and end dates, missing-data rules, and a data dictionary. The workbook is not currently included in the repository.
2. **Validate monthly continuity.** Several scripts remove missing precipitation values and then analyse the remaining observations as a continuous sequence. If a month is missing, this can compress the time axis and distort rolling entropy, Hurst, and wavelet calculations. Preserve the complete monthly calendar and apply an explicit missing-data strategy.
3. **Check annual completeness.** Annual totals and monthly concentration metrics should only be calculated for years with an adequate and documented number of valid months. Summing available months without a completeness rule can bias annual comparisons.
4. **Clarify concentration-index interpretation.** The PCI implementation is based on the twelve monthly totals. State the classification convention used and avoid treating threshold categories as universal without a cited reference.
5. **Handle zero values and ties consistently.** Entropy calculations need explicit treatment of zero precipitation, tied observations, and incomplete years. The permutation-entropy code uses `order()`, so tied values may receive deterministic ordinal ranks rather than a tie-aware treatment.
6. **Validate rolling-window estimates.** A 120-month window is meaningful only when it contains 120 consecutive calendar months. Report the number of valid windows and test sensitivity to window length and parameter choices.
7. **Strengthen scaling diagnostics.** R/S and DFA estimates should be checked for sensitivity to detrending order, scale selection, seasonal structure, and non-stationarity. The present DFA implementation uses forward non-overlapping blocks; alternative segmentation can be examined as a robustness check.
8. **Improve wavelet significance assessment.** Increase Monte Carlo simulations beyond 100 for more stable significance estimates, document the background-noise model, and report the cone-of-influence treatment.
9. **Interpret Bayesian probabilities carefully.** A posterior probability threshold of 0.50 is a screening rule in the current script, not a universal significance threshold. Report posterior probabilities and uncertainty rather than presenting every selected year as a confirmed break.
10. **Report quantile-regression uncertainty transparently.** Include the bootstrap procedure, replicate count, confidence intervals, and model diagnostics. The annual sample size may be limited, especially for tail quantiles.
11. **Export numerical outputs.** Save the annual PCI and entropy tables, rolling SampEn/NPE/Hurst series, wavelet summaries, BCP posterior probabilities, and quantile-regression coefficients as CSV files. This will make the findings independently verifiable.

## Scientific Contribution

The principal contribution of this project is its integrated perspective on precipitation dynamics. It treats monthly precipitation as a time-dependent hydroclimatic process whose behaviour may be expressed through several distinct dimensions:

- seasonal allocation and intra-annual concentration;
- information content and ordinal complexity;
- persistence and scaling behaviour;
- time-localized, multi-scale variability;
- possible changes in annual precipitation regimes; and
- changes across the precipitation distribution, not only at its mean.

This combination can provide a more comprehensive characterization of hydroclimatic variability than a single trend statistic. The methods are complementary, however, and their results must be interpreted in the context of data quality, temporal continuity, and model assumptions.

## Author

**Prepared and developed by Ahmet Solmaz**

Research interests: Geography · Climatology · Hydroclimatology · Climate Variability · Time-Series Analysis · Environmental Research

This repository is an independently developed research project focused on the dynamics, complexity, memory, and structural characteristics of monthly precipitation in Diyarbakır, Türkiye.
