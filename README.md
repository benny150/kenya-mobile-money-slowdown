# Kenya’s Mobile Money Slowdown
### Trend, seasonality and forecast using Central Bank of Kenya data

This project explores monthly mobile money activity in Kenya: how agent cash-in/cash-out value and volume changed over time, how they vary by month, and what a short-term forecast suggests.

**Data coverage:** January 2015–October 2026  
**Main source:** [Central Bank of Kenya (CBK) Mobile Payments statistics](https://centralbank.go.ke/statistics/mobile-payments/)

## Download the project

[Download the full project package](Kenya_Mobile_Money_Slowdown_Project_20261212.zip)

The ZIP contains the editable Power BI dashboard, a PDF preview, data files, SQL, Python scripts, analysis results and project notes.

## Questions explored

- How have agent cash-in/cash-out value and volume changed over time?
- Which months tend to be strongest and weakest?
- Did the monthly value measure differ between 2024 and 2025?
- How well did the tested forecasting methods predict the final 12 observed months?

## Selected findings

- In the seasonal profile for complete years through 2025, December was **12.5% above** the within-year monthly mean, while February was **8.3% below** it.
- Average monthly agent cash-in/cash-out value was **5.3% lower in 2025 than in 2024**, comparing the same calendar months. Paired tests found a difference between the two years; they do not explain its cause or prove a lasting structural break.
- In the live CBK agent series, December 2025 value was **4.1% lower** than December 2024, while volume was **1.4% higher** and active agents increased **24.2%**.
- SARIMA had the lowest RMSE among the three tested methods on the last 12 observed months: **KSh 21.68 billion RMSE** and **2.38% MAPE**. This is one holdout window, so it is an initial benchmark.

## Measures and definitions

The main monthly CBK series covers all listed mobile money providers, not only M-Pesa. It includes active agents, registered accounts, agent cash-in/cash-out volume and agent cash-in/cash-out value.

The CBK annual report also publishes a broader mobile financial services transaction series. It has different definitions and is kept separate from the live agent cash-in/cash-out series in this project. The measures should not be compared as if they were identical.

## Methods and tools

- Data cleaning and monthly date checks with Python and pandas
- SQLite tables and SQL queries for growth, monthly highs/lows and rolling summaries
- Trend and seasonal exploration, STL decomposition and stationarity checks
- Forecast comparison using a chronological 12-month holdout
- Power BI dashboard with trend, forecast, KPI and seasonality views

The forecast covers **November 2026–October 2027** with model-based 95% intervals. It extends historical patterns and does not account for future policy changes, competition or changes in data definitions.

## Reproducibility

Download and unzip the project package. From the project folder, install the packages listed in `requirements.txt`, then run:

```bash
python scripts/clean_data.py
python scripts/load_sqlite.py
python scripts/run_sql_queries.py
python scripts/eda.py
python scripts/model_series.py
```

See the project reports and dashboard build guide in the package for details.

## Limitations

These are descriptive and forecasting analyses of published monthly data. They cannot establish why a measure changed. Policy changes, competition and shifts in consumer behavior are possible explanations to investigate, not causal findings from this time series alone. The forecast is uncertain and should not be treated as a policy or business prediction.
