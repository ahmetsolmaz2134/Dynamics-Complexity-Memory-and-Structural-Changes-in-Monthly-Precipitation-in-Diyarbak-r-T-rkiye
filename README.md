# Dynamics, Complexity, Memory, and Structural Changes in Monthly Precipitation in Diyarbakır, Türkiye

**Author: Ahmet Solmaz**  
**Study period: 1970–2023**  
**Study area: Diyarbakır, Türkiye**  
**Variable: Monthly precipitation**  
**Temporal resolution: Monthly**

---

## 1. Research Overview

This study investigates the temporal behaviour of monthly precipitation in Diyarbakır, southeastern Türkiye, over the 1970–2023 study period. It adopts an integrated hydroclimatological time-series framework to examine not only precipitation amounts and seasonal variability, but also intra-annual concentration, information content, temporal complexity, persistence, multi-scale variability, potential structural changes, and trends across the annual precipitation distribution.

Conventional climatological summaries are combined with information-theoretic indices, entropy-based complexity measures, long-range dependence diagnostics, continuous wavelet analysis, Bayesian change-point modelling, and quantile regression. The purpose is to characterize different dimensions of precipitation variability that cannot be represented adequately by a single trend coefficient or annual precipitation total.

The analysis is implemented in R through nine scripts. The repository currently contains 16 graphical outputs. The source Excel workbook and machine-readable numerical result tables are not included; therefore, empirical coefficients and estimates that cannot be verified from the committed materials are deliberately not reported as established findings.

## 2. Research Objectives and Questions

The central research question is:

> Have the temporal organization, complexity, persistence, and statistical distribution of monthly precipitation in Diyarbakır changed during 1970–2023, beyond variations in mean or annual precipitation totals?

The specific objectives are to:

1. characterize the monthly precipitation climatology and its variability;
2. quantify the concentration and seasonal allocation of precipitation;
3. evaluate the evenness of monthly precipitation distribution using Shannon entropy and Pielou evenness;
4. investigate temporal irregularity using Sample Entropy and normalized Permutation Entropy;
5. estimate persistence and scaling behaviour using rescaled-range analysis and Detrended Fluctuation Analysis;
6. identify time-localized variability across multiple temporal scales using the Continuous Wavelet Transform;
7. assess potential changes in annual precipitation regimes through Bayesian change-point analysis; and
8. compare annual precipitation trends across different quantiles rather than relying solely on the conditional mean.

## 3. Study Area and Data

The study focuses on Diyarbakır, Türkiye, and uses monthly precipitation observations covering **1970–2023**. This is a 54-calendar-year study period. A complete monthly record over this interval would contain 648 calendar-month observations (54 × 12); this is the theoretical calendar count, not a claim that all 648 records have been verified as present and valid.

| Data characteristic | Description |
|---|---|
| Study area | Diyarbakır, Türkiye |
| Climate variable | Precipitation |
| Observation period | 1970–2023 |
| Duration | 54 calendar years |
| Temporal resolution | Monthly |
| Expected input file | `Yagis.xlsx` |
| Required columns | Year, Month, Precipitation |
| Precipitation unit | mm, subject to confirmation from source metadata |
| Data preprocessing | Records coded as month 13 are excluded; variables are converted to numeric format |

The R scripts expect an Excel workbook containing year, month, and precipitation columns. Most scripts use `file.choose()` to select the input file. The original workbook is not currently committed to this repository, so the data source, station metadata, missing-data count, and completeness of the monthly series cannot be independently checked from the repository alone.

## 4. Analytical Framework

| Dimension | Method | Purpose |
|---|---|---|
| Monthly climatology | Monthly mean and standard deviation | Describe the seasonal cycle and month-to-month variability |
| Precipitation concentration | Precipitation Concentration Index (PCI) | Measure the concentration of annual precipitation among months |
| Information distribution | Shannon entropy | Quantify the diversity/evenness of monthly precipitation allocation |
| Distributional evenness | Pielou's evenness | Normalize Shannon entropy by its theoretical maximum |
| Temporal complexity | Sample Entropy (SampEn) | Assess the regularity and irregularity of the precipitation sequence |
| Ordinal complexity | Normalized Permutation Entropy (NPE) | Evaluate the diversity of temporal ordering patterns |
| Long-range dependence | Rescaled-range (R/S) analysis | Estimate the Hurst exponent |
| Scaling sensitivity | Detrended Fluctuation Analysis (DFA) | Provide a complementary scaling estimate |
| Multi-scale variability | Continuous Wavelet Transform (CWT) | Examine time-localized oscillatory power at different periods |
| Structural change | Bayesian Change-Point (BCP) analysis | Estimate posterior probabilities of changes in annual precipitation behaviour |
| Distributional trends | OLS and quantile regression | Compare mean and quantile-specific annual precipitation trends |

These methods represent complementary statistical properties. For example, entropy measures do not quantify rainfall amount, and a Hurst exponent should not be interpreted as direct evidence of a physical climate mechanism. Results should be considered jointly and in light of the assumptions of each method.

## 5. Results and Graphical Outputs

The repository contains 16 graphical files. The figures are retained below and grouped by their analytical role. They provide visual diagnostics of the implemented analyses. Because the underlying workbook and exported numerical tables are not available in the repository, the figures are not accompanied here by unverified numerical estimates or claims of statistical significance.

### 5.1. Monthly Precipitation Climatology and Variability

![Monthly precipitation climatology](0d23e77b-2e12-4d8c-b46a-512d300de47a.png)

**Figure 1.** Monthly precipitation climatology, showing mean precipitation and standard deviation by calendar month. This figure is intended to identify the seasonal distribution of precipitation and the months with relatively greater variability.

![Precipitation time-series overview](1a0fd506-aff1-4190-9579-9c4a092b7674.png)

**Figure 2.** Supplementary precipitation variability output. It provides additional visual context for the temporal behaviour of the precipitation record.

### 5.2. Precipitation Concentration and Seasonal Distribution

![Precipitation concentration index](2864e3f5-cda2-41a5-a0bc-7f1301695d40.png)

**Figure 3.** Annual Precipitation Concentration Index (PCI). PCI is calculated from the twelve monthly precipitation totals and describes the degree of intra-annual concentration.

![Additional concentration diagnostic](8f1f5a5f-5189-4d57-a2dc-f8ea0dedd900.png)

**Figure 4.** Supplementary concentration-related diagnostic, supporting the assessment of annual changes in precipitation allocation.

![Seasonal precipitation distribution](a47352e0-e406-4cfc-bd3e-3d1260c28471.png)

**Figure 5.** Seasonal precipitation distribution, illustrating the relative contribution of the defined seasons to annual precipitation.

![Seasonal and annual variability](a570d4a8-d964-407c-bc5d-3674036bc22a.png)

**Figure 6.** Additional annual and seasonal precipitation variability output.

The PCI calculation follows the formulation:

\[
PCI = 100\,\frac{\sum_{i=1}^{12} p_i^2}{\left(\sum_{i=1}^{12}p_i\right)^2},
\]

where \(p_i\) is precipitation in month \(i\). Higher values indicate that annual precipitation is more concentrated in a smaller number of months. Interpretation of PCI categories should follow a clearly cited classification scheme and should not be treated as a universal threshold system.

### 5.3. Shannon Entropy and Pielou Evenness

![Shannon entropy and evenness](3a334a42-5b24-4469-8d1a-676b024834e5.png)

**Figure 7.** Shannon entropy and evenness-based assessment of the annual distribution of monthly precipitation.

![Entropy diagnostic](b21b258a-b5ac-4078-ac98-ec7250e12433.png)

**Figure 8.** Supplementary entropy-related diagnostic.

Shannon entropy is calculated from the relative monthly precipitation shares. Pielou's evenness is obtained by dividing Shannon entropy by its theoretical maximum, \(\ln(12)\). The corresponding normalized measure describes how evenly annual precipitation is distributed across the twelve months. These indices characterize the distribution of precipitation, not its absolute annual volume.

### 5.4. Sample Entropy and Temporal Complexity

![Sample entropy dynamics](f1b08751-973c-4285-b8ec-cd20be0c7097.png)

**Figure 9.** Sample Entropy diagnostic for the monthly precipitation sequence.

![Additional sample entropy output](d7579416-912f-4393-968d-dfa45b030f0f.png)

**Figure 10.** Supplementary Sample Entropy output, including the temporal evolution of the complexity measure.

The implementation uses embedding dimension \(m=2\), with a tolerance equal to 0.2 times the standard deviation of the input series. A 120-month rolling estimate is also calculated. The 120-month window corresponds to ten years of monthly observations. Entropy values depend on parameter selection, data continuity, missing-value treatment, and the distribution of the series; they should not be interpreted independently of these factors.

### 5.5. Permutation Entropy and Ordinal Dynamics

![Hurst exponent analysis](41105c8a-e7b7-44b8-8069-7ef97fa8dd96.png)

**Figure 11.** Additional temporal-ordering and memory-related diagnostic retained among the repository's visual outputs.

![Additional permutation entropy output](f5dc9339-a675-4f48-b22e-f802e1b6dc3c.png)

**Figure 12.** Supplementary normalized Permutation Entropy output.

The Permutation Entropy implementation uses embedding dimension \(m=3\), a time delay of one month, and normalization by \(\ln(3!)\). Its rolling calculation uses a 120-month window. The measure evaluates the diversity of ordinal patterns in the series. Tied values and missing months require consistent treatment because they can affect ordinal-pattern frequencies and temporal comparability.

### 5.6. Long-Range Dependence and Memory: R/S and DFA

![Continuous wavelet power spectrum](51a68513-8ab1-4ccc-a0b8-880815f7dc99.png)

**Figure 13.** Multi-scale precipitation variability output associated with the time-series diagnostics.

![Precipitation regime diagnostic](6e1a8c7c-4fd7-4617-8c91-73cf47c3d7be.png)

**Figure 14.** Supplementary precipitation-regime and temporal-dependence diagnostic.

The R/S procedure estimates the Hurst exponent from the relationship between rescaled range and window length. DFA is used as a complementary scaling diagnostic. Both overall and 120-month rolling estimates are calculated. In general, estimates around 0.5 are consistent with an uncorrelated reference process, while estimates above or below 0.5 may indicate persistence or anti-persistence, respectively. However, trends, seasonality, non-stationarity, finite record length, and scale selection can bias these estimates. Agreement between R/S and DFA is useful sensitivity evidence, not proof of a physical memory mechanism.

### 5.7. Continuous Wavelet Transform and Multi-Scale Variability

![Wavelet analysis](6bbea741-414e-4324-ae9b-b46b770bac69.png)

**Figure 15.** Wavelet-related diagnostic output retained in the repository.

The CWT script specifies monthly sampling (\(dt=1/12\)), a period range from 1/6 to 8 years, and 100 simulations for significance calculations. Wavelet analysis is designed to identify time-localized variability at different temporal scales. Interpretation should consider the cone of influence, edge effects, the selected background-noise model, and the uncertainty associated with Monte Carlo significance estimation. The 100 simulations specified in the current script should be increased for more stable significance estimates in a publication-oriented analysis.

### 5.8. Bayesian Change-Point Analysis and Quantile Regression

![Bayesian change-point and quantile-related output](7c34239e-8be0-4f77-94bc-f2f20aa6af44.png)

**Figure 16.** Structural-change and distributional-analysis output. The relevant scripts implement Bayesian change-point analysis and quantile regression as separate analytical procedures.

The Bayesian change-point script models annual precipitation totals using the `bcp` package, with 1,000 burn-in iterations and 10,000 MCMC iterations. It extracts posterior probabilities of change and posterior estimates of annual precipitation behaviour. The script uses a posterior probability of 0.50 as a screening threshold; this is an exploratory rule and should not be described as a conventional significance test.

The quantile-regression script estimates annual precipitation trends at five quantiles: \(\tau=0.10, 0.25, 0.50, 0.75, 0.90\). These represent the lower tail, lower-middle, median, upper-middle, and upper tail of the annual precipitation distribution. The script also estimates an OLS mean trend and uses 1,000 bootstrap replicates for quantile-regression uncertainty estimation. Quantile-specific slopes and confidence intervals must be taken from the actual R output before numerical conclusions are reported.

## 6. Quantitative Design and Reproducible Settings

The following numerical details are directly specified by the study period or the analysis scripts. They describe the design and computational settings, not empirical results.

| Quantity | Value | Interpretation |
|---|---:|---|
| Study period | 1970–2023 | 54 calendar years |
| Potential monthly calendar positions | 648 | 54 years × 12 months; actual data completeness is unverified |
| Rolling window for SampEn | 120 months | 10 years |
| SampEn embedding dimension | 2 | Pattern length |
| SampEn tolerance | 0.2 × SD | Tolerance specified in the script |
| NPE embedding dimension | 3 | Ordinal pattern length |
| NPE time delay | 1 month | Delay between observations |
| NPE normalization | \(\ln(3!)\) | Normalization by the six possible ordinal patterns |
| Rolling NPE window | 120 months | 10 years |
| Rolling R/S and DFA window | 120 months | 10 years |
| CWT sampling interval | 1/12 year | Monthly sampling |
| CWT period range | 1/6–8 years | Specified analysis scale |
| CWT simulations | 100 | Current Monte Carlo setting |
| BCP burn-in | 1,000 iterations | MCMC configuration |
| BCP sampling | 10,000 iterations | MCMC configuration |
| Quantile levels | 0.10, 0.25, 0.50, 0.75, 0.90 | Distributional trend assessment |
| Quantile bootstrap | 1,000 replicates | Uncertainty estimation setting |

**Empirical numerical results:** The repository does not currently contain the source workbook or exported result tables. Therefore, the observed monthly means, annual precipitation statistics, PCI values, Shannon entropy, Pielou evenness, SampEn, NPE, Hurst and DFA estimates, wavelet periods, posterior change probabilities, OLS slope, and quantile-regression coefficients cannot be independently verified from the committed files. They are intentionally not fabricated or inferred from figure filenames.

## 7. R Scripts and Computational Workflow

The project is organized into nine numbered R scripts:

| Script | Analysis |
|---|---|
| `1..R` | Monthly precipitation climatology: mean and standard deviation |
| `2..R` | Annual PCI, Shannon-based concentration, and seasonal precipitation shares |
| `3..R` | Annual Shannon entropy, Pielou evenness, and entropy anomalies |
| `4..R` | Overall and 120-month rolling Sample Entropy |
| `5..R` | Overall and 120-month rolling normalized Permutation Entropy |
| `6..R` | R/S Hurst exponent, DFA, and rolling memory estimates |
| `7..R` | Continuous Wavelet Transform |
| `8..R` | Bayesian change-point analysis of annual precipitation totals |
| `9..R` | OLS and quantile regression of annual precipitation totals |

### Reproduction

1. Prepare an Excel workbook named `Yagis.xlsx` with three columns: year, month, and precipitation.
2. Ensure that month values follow the standard calendar (1–12). The scripts exclude records coded as month 13.
3. Check for missing months, duplicate records, invalid precipitation values, and incomplete calendar years before analysis.
4. Run the numbered R scripts in sequence, selecting the workbook when prompted.
5. Retain the generated figures and export the numerical summaries and model outputs to machine-readable CSV files.

## 8. Methodological Considerations and Limitations

Several issues should be addressed before the results are used for formal scientific inference or publication:

- **Data provenance:** The precipitation data source, station identifier, station coordinates, units, and quality-control procedures should be documented.
- **Temporal continuity:** Missing months must not be silently removed before rolling, Hurst, DFA, or wavelet analyses. Removing observations can compress the time axis and alter the temporal meaning of the calculations.
- **Annual completeness:** Annual totals and concentration metrics should be calculated only for years meeting a predefined completeness criterion.
- **PCI classification:** The classification thresholds and their bibliographic source should be stated explicitly.
- **Zero precipitation and ties:** Entropy calculations require transparent handling of zero values and tied observations. The current ordinal-ranking implementation should be checked for tie sensitivity.
- **Rolling estimates:** A 120-month window should contain 120 consecutive calendar months. Sensitivity to alternative window lengths should be examined.
- **Scaling diagnostics:** R/S and DFA estimates should be tested for sensitivity to detrending, scale selection, seasonality, and non-stationarity.
- **Wavelet significance:** The current 100 simulations are limited for stable Monte Carlo inference. The background-noise model and cone-of-influence treatment should be documented.
- **Bayesian interpretation:** A posterior probability threshold of 0.50 is a screening convention in the script, not a universal significance threshold. Posterior uncertainty should be reported.
- **Quantile-regression inference:** Bootstrap confidence intervals, convergence, model diagnostics, and the limited annual sample size should be considered, particularly for tail quantiles.
- **Numerical transparency:** Annual metrics, rolling estimates, wavelet summaries, posterior probabilities, and regression coefficients should be exported to CSV and committed alongside the figures.

## 9. Scientific Contribution

The study's principal contribution is its multidimensional treatment of monthly precipitation variability in Diyarbakır. By integrating climatological, information-theoretic, nonlinear time-series, scaling, time-frequency, Bayesian, and distributional approaches, the framework moves beyond a description based solely on annual totals or linear trends.

The approach distinguishes between several related but non-equivalent properties: how precipitation is distributed through the year, how concentrated or even that distribution is, how complex the temporal sequence appears, whether scaling diagnostics suggest persistence, how variability changes across time scales, whether annual precipitation may contain structural shifts, and whether trends differ across the precipitation distribution.

This integrated framework can support a more detailed hydroclimatological characterization of the 1970–2023 period. Its empirical conclusions, however, must be based on verified data and exported numerical outputs. The methods provide complementary evidence; they do not by themselves establish causal attribution to climate change or identify a physical mechanism.

## 10. Author

**Prepared and developed by Ahmet Solmaz**

Research interests: Geography · Climatology · Hydroclimatology · Climate Variability and Change · Precipitation Dynamics · Time-Series Analysis · Environmental Research

This independently developed research project examines the dynamics, complexity, memory, and structural characteristics of monthly precipitation in Diyarbakır, Türkiye, during 1970–2023.
