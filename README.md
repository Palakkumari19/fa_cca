# Financial Analytics (FA_CCA) by Palak (1BY23CB038)

Market data cleaning, statistical return analysis, portfolio optimization,
financial risk assessment, anomaly detection, and visualizations built
using Snowflake SQL and Python.

## Instruments & Coverage

- **Equities:** `DIVISLAB`, `PIDILITIND`, `DLF`, `LT`, `POWERGRID`
- **Benchmark & Crypto:** `NSEI` (NIFTY 50), `SOL_USD` (Solana)
- **Date Range:** `2022-11-01` to `2025-10-31` (742 shared trading sessions;
  741 daily log-return observations per instrument)

## Repository Structure

```
FA_CCA/
├── FA_CCA_USN38.sql          # Snowflake DDL, tables, views, and analytical queries
├── FA_CCA_38.ipynb           # Python analysis and visualization notebook
├── all_prices.csv            # Raw OHLCV dataset across all 7 instruments (5,548 rows)
└── Outputs/
    ├── Graph/                # Correlation heatmap, base-100 performance,
    │                         # candlestick chart, portfolio simulation,
    │                         # and LT rolling volatility
    └── Tables/               # Exported CSV results from SQL views and queries
```

## Key Analyses Included

- **Data Cleaning & Audit:** Deduplication, forward-filling of missing
  closing prices (`CLEAN_PRICES`), common trading-date alignment
  (`COMMON_PRICES`), and daily log-return calculation (`COMMON_RETURNS`).

- **Descriptive & Relative Performance:** Summary statistics including
  mean, median, standard deviation, skewness, and excess kurtosis,
  Base-100 performance indexing, and `LT` October 2025 OHLC
  candlestick visualization.

- **Portfolio & Market Risk:** Correlation and covariance matrices,
  annualized returns and volatility, Sharpe ratios, CAPM betas against
  `NSEI`, and `LT` 30-session rolling volatility. Portfolio optimization
  using 50,000 simulated portfolios with a maximum individual stock
  allocation of 45% and a risk-free rate of 6.8%.

- **Risk & Anomaly Detection:** `LT` 1-day and 7-day Historical and
  Parametric Value at Risk (VaR) at a 99% confidence level for a
  ₹10,00,000 position, normal versus stressed credit expected loss,
  Z-score-based return anomaly detection (`|Z| > 3`), and `SOL_USD`
  volatility comparison against the selected equities.