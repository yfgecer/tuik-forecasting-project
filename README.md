# TÜİK Forecasting Project

## 1. Project Overview
The purpose of this project is to build an end-to-end, fully reproducible time series forecasting pipeline in R. To ensure institutional data compliance and total reproducibility without manual downloads, the data retrieval process aligns with the `tuikr` package ecosystem framework, utilizing programmatic HTTP stream handlers to ingest the official dataset directly from the TÜİK data repository.
Focusing specifically on the BIST 100 Monthly Real Returns (CPI-adjusted), the study applies, evaluates, and compares various statistical forecasting methods—such as Naïve, Moving Average, and Exponential Smoothing. The ultimate goal is to identify the superior forecasting method based on standard accuracy metrics (MAD, MSE, MAPE) and to generate a data-driven prediction for the next period

## 2. Data Source and TÜİK Connection
The data were accessed directly from the TÜİK Data Portal using the `tuikr` R package.

- **TÜİK data set name:** Rates of Return on Financial Investment Instruments
- **TÜİK theme/category:** Short-Term Economic Indicators
- **TÜİK table name:** The Rates of Profits Created by Means of Financial Investment
- **TÜİK dataflow ID:** 9
- **Selected variable:** BIST 100 Index (Real returns adjusted for Consumer Price Index)
- **Data frequency:** Monthly
- **Time coverage:** January 1997 - February 2026
- **Latest available observation:** February 2026
- **Forecast target period:** March 2026
- **Date of data access:** June 1, 2026
- **R package used for data access:** `tuikr`
- **Package source:** https://github.com/emraher/tuikr

## 3. Research Objective
The primary objective of this project is to forecast the **BIST 100 Monthly Real Return (adjusted for Consumer Price Index)**. 
Forecasting this specific variable is highly meaningful in macroeconomic and financial analysis because it reveals the true purchasing power and historical performance of stock market investments against inflation. By accurately modeling this indicator, the project aims to statistically evaluate whether the Turkish equities market is providing a real yield to investors or depreciating in real terms. This insight is critical for understanding market momentum, guiding portfolio management decisions.

## 4. Use of TÜİK Data in R

The data pipeline for this project was strictly programmatic. **No manually prepared, manually edited, or newly created datasets were used.** The raw TÜİK data, targeted and mapped using the `tuikr` package (specifically via the `statistical_tables("9")` function), was imported and formatted entirely within the R environment using the `tidyverse` ecosystem for forecasting.

- **Selected variable:** BIST 100 Monthly Real Return (CPI-adjusted), programmatically extracted from Column 21 using `dplyr::select(1, 2, 21)`.
- **Time or period variable:** Derived dynamically from Column 1 (Year) and Column 2 (Month). The parsed time variables were consolidated into a standard Date object using `lubridate::make_date()`.
- **Data frequency:** Monthly, defined strictly as `frequency = 12` within the final time series object.
- **Latest available observation:** February 2026.
- **Forecast target period:** March 2026.
- **R-based filtering or formatting required for the analysis:**
  * **Header Truncation:** The first 5 rows of TÜİK metadata were automatically bypassed during import (`skip = 5`).
  * **Downward Imputation:** The `tidyr::fill(.direction = "down")` function was utilized to resolve the missing Year values caused by merged Excel cells.
  * **String Manipulation:** Turkish decimal commas were converted to standard computational dots using `stringr::str_replace_all()`, and the target column was coerced to a numeric type.
  * **Regex Parsing:** A comprehensive `case_when` logic block utilizing regular expressions (`str_detect`) was implemented to parse complex Turkish/English month strings (e.g., "Oca|Jan") into standard numeric months (1-12).
  * **Missing Value Handling & Time Series Coercion:** Empty rows were automatically eliminated via `drop_na()`, and the cleaned data was converted into a formal R time series object (`bist_ts`) via the `ts()` function starting from `c(1997, 1)`.

## 5. Exploratory Time Series Analysis

An initial visual inspection of the BIST 100 Real Returns time series reveals the following structural characteristics:

- **Trend:** The series does not exhibit any long-term deterministic upward or downward trend. Instead, it behaves as a stationary, mean-reverting series fluctuating around the zero baseline (indicating periods of beating vs. losing to inflation).
- **Seasonality:** As is typical with efficient financial market data, there is no rigid, predictable seasonality. Monthly returns are not deterministically bound to specific months of the year.
- **Cyclical movements:** There is visible cyclicality and volatility clustering over the years, largely driven by domestic macroeconomic cycles, interest rate regimes, and global financial conditions.
- **Random variation:** The data exhibits extremely high random variation. Monthly real returns are highly susceptible to sudden market shocks and unpredictable news flows.
- **Missing values:** There are no missing values in the final time series object, as structural gaps in the raw Excel file were programmatically imputed or dropped during the data wrangling phase.
- **Outliers:** The series contains several distinct outliers (massive positive and negative spikes). The most prominent negative spikes correspond to historical economic shocks, such as the 2001 Turkish financial crisis and the 2008 Global Financial Crisis, demonstrating extreme temporary deviations from the mean.

## 6. Forecasting Methods Applied

Based on the structural characteristics of the BIST 100 Real Returns time series, specific forecasting methods were selected, while others were intentionally omitted to maintain statistical validity.

### Applied Methods & Parameter Justifications

The following models were applied to the dataset:

* **Naïve Forecast:** Used as a fundamental baseline to evaluate the performance of more sophisticated models.
* **Simple Moving Average (SMA):** Parameter: Window size (k) = 3 months. Justification: The series exhibits high volatility with no persistent trend. A shorter 3-month window ensures the forecast remains highly responsive to recent market shifts rather than being dragged down by outdated historical data.
* **Weighted Moving Average (WMA):** Parameters: Window size (k) = 3 months. Weights = 0.50 for the most recent month, 0.33 for the previous, and 0.17 for the oldest. Justification: Financial markets are highly sensitive to immediate economic shocks. This arithmetic progression assigns half of the total weight to the most recent observation, forcing the model to react significantly faster to sudden volatility than a simple average.
* **Exponential Smoothing (SES):** Parameter: Smoothing constant (alpha) = 0.5. Justification: Selected as an optimal middle ground. A low alpha (e.g., 0.2) would make the model too sluggish to react to sudden economic shocks, while a high alpha (e.g., 0.8) would cause it to overreact to random monthly noise. An alpha of 0.5 perfectly balances historical memory with recent shock adaptation.

### Omitted Methods & Justifications

The following models were excluded from the forecasting pipeline due to mathematical and structural incompatibilities with the dataset:

* **Trend-Adjusted Exponential Smoothing & Linear Trend Projection:** The dataset consists of inflation-adjusted real returns, which are stationary and mean-reverting. Forcing a linear or exponential trend component onto a trendless series would artificially project non-existent trajectories.
* **Seasonal Indices & Additive Decomposition:** Stock market returns do not exhibit rigid, predictable calendar seasonality. Applying these methods would yield flat trend lines and near-zero seasonal indices, providing no forecasting value.
* **Multiplicative Decomposition:** Mathematically impossible to apply. The BIST 100 real return series frequently contains zero and negative values (representing monthly market losses). Multiplicative models ($Y = T \times S \times I$) cannot process non-positive integers.
* **Regression with Trend and Seasonal Dummy Variables:** Since the data lacks both a structural linear trend and predictable monthly seasonality, introducing a continuous time trend and 11 seasonal dummies would lead to severe over-parameterization and statistically insignificant coefficients.

## 7. Forecast Accuracy Comparison

| Forecasting Method | Forecast (Mar 2026) | Bias (Mean Error) | MAD | MSE | MAPE (%) | RSFE | Tracking Signal |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Naïve Method** | 7.0600% | -0.0626 | 8.1338 | 129.6701 | 428.0586 | -21.8400 | -2.6851 |
| **Moving Average (k=3)** | 5.6533% | -0.0025 | 7.6711 | 109.7758 | 395.0064 | -0.8633 | -0.1125 |
| **Weighted Moving Average** | 6.3850% | 0.0153 | 7.5358 | 105.5508 | 396.6543 | 5.3033 | 0.7037 |
| **Exponential Smoothing** | 5.6132% | -0.0681 | 7.3270 | 100.8891 | 349.4264 | -23.8248 | -3.2516 |
| **Trend-Adjusted ES** | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **Linear Trend** | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **Seasonal Indices** | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **Additive Decomposition** | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **Multiplicative Decomp.** | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| **Regression** | N/A | N/A | N/A | N/A | N/A | N/A | N/A |

## 8. Selection of the Superior Method

To determine the most robust forecasting model for the BIST 100 Real Returns series, the four applied methods were systematically evaluated using standard accuracy measures: Mean Absolute Deviation (MAD), Mean Squared Error (MSE), and Mean Absolute Percentage Error (MAPE). 

### Performance Comparison
- The **Naïve Method** exhibited the poorest performance across all metrics (MAD: 8.13, MSE: 129.67, MAPE: 428.06%), struggling significantly with the high volatility and sharp reversals of the financial dataset.
- The **Moving Average (k=3)** and **Weighted Moving Average** showed notable improvements by smoothing out short-term fluctuations. The WMA performed slightly better in terms of MAD (7.54) and MSE (105.55) due to its heavier weighting on recent market observations.
- **Exponential Smoothing ($\alpha = 0.5$)** conclusively outperformed all other models, achieving the lowest error rates across the board: a MAD of 7.33, an MSE of 100.89, and a MAPE of 349.43%.

### Justification of the Superior Method
**Exponential Smoothing** is officially selected as the superior forecasting method for this dataset. The mathematical structure of this model—applying exponentially decreasing weights to older observations—proved highly effective for the unpredictable nature of the BIST 100 index. The balanced smoothing parameter ($\alpha = 0.5$) successfully filtered out the extreme random noise inherent in Turkish financial markets. Unlike simple moving averages, which suffer from rigid operational lags, this model maintained optimal responsiveness to genuine macroeconomic shocks, making it structurally superior for stationary but highly volatile return data.

## 9. Final Next-Period Forecast

- **Selected superior method:** Exponential Smoothing ($\alpha = 0.5$)
- **Date of data access:** June 1, 2026
- **Latest available TÜİK observation:** February 2026
- **Forecast target period:** March 2026
- **Forecasted value:** **5.61%**

## 10. Interpretation of Results

The Exponential Smoothing model predicts that in March 2026, the Borsa Istanbul (BIST 100) index will yield a **real return of 5.61%**. 
Because this historical data set is strictly adjusted for inflation (Consumer Price Index - CPI), this positive percentage means that stock market investments are expected to outpace the inflation rate by 5.61% during that month. For an investor whose portfolio mirrors the BIST 100, this indicates a genuine forecasted increase in wealth and purchasing power, rather than just a nominal (numerical) gain that merely offsets the rising cost of living. In short, the model projects a profitable month for the Turkish equities market in real terms based on the historical baseline.
However, it is essential to acknowledge that financial markets are inherently unpredictable. While quantitative forecasting provides a robust mathematical baseline derived from historical data, real-world economic outcomes are highly susceptible to sudden macroeconomic shocks, policy changes, and global geopolitical events. Therefore, this 5.61% prediction should be interpreted as a statistical projection rather than a guaranteed future certainty.

## 11. Limitations

While the selected Exponential Smoothing model provides a mathematically sound baseline forecast, this analysis is subject to several inherent limitations driven by the nature of the Turkish financial markets and the dataset itself:

- **High Volatility and Economic Shocks:** The BIST 100 real return series is characterized by extreme volatility. Financial markets are highly sensitive to sudden macroeconomic shocks, geopolitical events, and unexpected daily news flows. Univariate smoothing models can filter historical noise but cannot anticipate these sudden future spikes or crashes.
- **Structural Breaks:** Although the time series is sufficiently long (spanning 1997 to 2026), this extensive timeframe includes major structural breaks. Events such as the 2001 Turkish financial crisis, the 2008 Global Financial Crisis, and various radical shifts in domestic monetary policy alter the fundamental behavior of the market, sometimes rendering older historical data less relevant for future predictions.
- **Limited Explanatory Variables:** This project relies strictly on univariate time series forecasting, meaning it uses only historical past returns to predict future returns. It does not incorporate crucial external explanatory variables (such as USD/TRY exchange rates, Central Bank interest rate decisions, or global market indices) that actually drive stock market performance.
- **Weak Seasonality:** As established in the exploratory analysis, efficient stock market returns exhibit weak to non-existent seasonality. The models cannot rely on predictable calendar cycles to improve forecast accuracy, leaving the projections vulnerable to pure random variation.
- **Data Revisions:** The real returns in this dataset are adjusted based on TÜİK's Consumer Price Index (CPI). Any retrospective revisions, updates, or methodological changes in how the official CPI is calculated would inherently alter the historical real return values, thereby shifting the mathematical baseline of our forecast.

## 12. Reproducibility
To reproduce this analysis exactly:
1. Clone or download this repository.
2. Open the `forecasting_project.Rproj` file in RStudio.
3. The `renv` environment will initialize. Run `renv::restore()` in the console to install the exact package versions used.
4. Click the **"Knit"** button in RStudio while `forecasting_project.Rmd` is open. The script will dynamically fetch the data and re-generate the entire HTML report and CSV outputs.

## 13. Repository Structure

```text
tuik-forecasting-project/
│
├── outputs/                       
│   ├── figures/                   
│   └── tables/                      
├── renv/                          
│
├── .gitignore                     
├── .Rprofile                      
├── forecasting_project.html       
├── forecasting_project.Rmd        
├── README.md                      
├── renv.lock                      
└── tuik-forecasting-project.Rproj
```

## 14. Author
- **Student Name:** Yasin Geçer
- **Student Number:** 138725823
- **Course Name:** 	Quantitative Analysis For Decision Making