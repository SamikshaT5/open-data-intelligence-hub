# Time Series Analysis & Forecasting: Retail Sales

**Student:** <Your Full Name> | **Batch:** G41 AI/ML | **Task:** Task 3

## Objective
Analyse monthly retail sales, compare forecasting models, and predict sales for the next six months (Jan–Jun 2018).

## Dataset
Kaggle Store Item Demand Forecasting Challenge: https://www.kaggle.com/competitions/demand-forecasting-kernels-only
Daily sales (10 stores × 50 items, 2013–2017) were aggregated to 60 months of total sales, saved as `monthly_sales.csv`.

## How to run
1. Open `time_series.ipynb` in Google Colab.
2. Run all cells. When asked, upload `train.csv` from the Kaggle link above.
3. Required libraries (pandas, numpy, matplotlib, statsmodels, scikit-learn) are already available in Colab.

## Method
Preprocessing → EDA → decomposition (period 12) → ADF/KPSS stationarity tests → chronological split (last 6 months as test) → Naive, Moving Average, ARIMA, Holt-Winters, plus SARIMA (bonus).

## Results (test period Jul–Dec 2017)
| Model | MAE | RMSE | MAPE (%) |
|---|---|---|---|
| Naive | 158,843 | 189,129 | 18.98 |
| Moving Average | 114,714 | 151,184 | 12.29 |
| ARIMA | 75,126 | 91,220 | 8.61 |
| Holt-Winters | 18,042 | 20,732 | 2.13 |
| SARIMA (bonus) | 8,197 | 9,225 | 0.93 |

- Sales show a clear upward trend and strong yearly seasonality (peak in July, low in Jan/Feb).
- The series is not stationary; it becomes stationary after first and seasonal differencing.
- Best of the four required models: Holt-Winters. Best overall: SARIMA.
- Forecast for Jan–Jun 2018: about 5.34M units (+5% vs the same months of 2017).

## Limitations
Only 60 months of data and a 6-month test window; no external factors (promotions, holidays, price) are modelled.
