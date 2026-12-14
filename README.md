# econ5200-lab20-time-series
# Time Series Diagnostics and Decomposition

## Objective

I analyzed U.S. retail sales, real GDP, and simulated hourly electricity demand to see how seasonal patterns, trends, and structural breaks affect time series analysis.

## Methodology

- I compared robust STL on monthly retail sales in dollars and on the log scale.
- I used ADF and KPSS to test log real GDP for stationarity around a linear trend, then tested quarterly GDP growth for stationarity around a constant.
- I used MSTL to separate daily and weekly cycles in simulated electricity demand.
- I used a moving block bootstrap to estimate a pointwise uncertainty band for the log GDP trend.
- I used PELT to detect breaks in GDP growth, tested each regime separately, and packaged the reusable functions in `src/decompose.py`.

## Key Findings

- The ratio of the 2025 retail seasonal swing to the 2000 swing was **2.18** in dollars and **0.90** on the log scale. The dollar swing grew as retail sales rose, while the swing relative to the sales level fell by about 10%.
- The tests found log real GDP non-stationary even after allowing for a linear trend. Quarterly GDP growth was consistent with stationarity at the 5% level.
- MSTL estimated larger seasonal swings and a smaller residual standard deviation than the known simulation values, suggesting that the estimated seasonal components absorbed some of the noise.
- At a penalty of 2, PELT detected breaks after **1983 Q4** and **2000 Q1**. All three regimes passed the stationarity checks, but their average growth and volatility differed. A forecast based on the full sample would blend those regimes.

## Run the Notebook

Open [`lab_ch20_diagnostic.ipynb`](lab_ch20_diagnostic.ipynb) to view the saved charts and results. To rerun the notebook in Google Colab, add a secret named `FRED_API_KEY`, enable notebook access, and run all cells. The notebook uses monthly retail sales (`RSXFSN`) and quarterly real GDP (`GDPC1`) through June 2026, with the FRED vintage set to October 9, 2026.
