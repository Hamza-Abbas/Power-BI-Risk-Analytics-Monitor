# Multi-Asset Portfolio Risk & Mandate Monitor

An interactive two-page **Power BI** analytical report designed for **Investment Risk, Portfolio Analytics, and Mandate Governance**. It combines sleeve-level risk and limit monitoring with macro-volatility and yield-curve regime context across the analysis window (`1/4/2021` – `12/17/2026`).

## Dashboard Overview

### 1. Risk & Mandate Overview
Tracks portfolio- and sleeve-level risk metrics alongside mandate threshold compliance:
* **Key Risk KPIs:** Annualized Volatility (`13.16%`), Max Drawdown (`-19.92%`), Historical VaR 95% Daily (`-1.28%`), Tracking Error vs. Benchmark (`1.40%`), and Volatility Limit Status (`Within Limit`).
* **Drawdown & Allocation Context:** Underwater drawdown curve over the selected window paired with a Portfolio vs. Benchmark weight comparison across fund sleeves (*Core Equity Sleeve*, *Tactical Growth Sleeve*, *Defensive Multi-Asset*).
* **Mandate Compliance Table:** Sleeve-by-sleeve breakdown of weights, volatility and drawdown limits, status flags (`Within Limit` / `Breach`), tracking error, Historical VaR (`95%`), and CVaR (`95%`).

![Risk & Mandate Overview](Assets/Risk%20And%20Mandate%20Overview.png)

### 2. Macro & Volatility Regime Monitor
Provides market-wide regime context to interpret portfolio volatility and tail behavior:
* **Regime & Curve KPIs:** Latest CBOE VIX (`20.38`), VIX Regime classification (`Elevated (15-25)`), `2s10s` Treasury Yield Curve Spread (`0.18%`), and Annualized Volatility (`13.16%`).
* **Market & Rates Series:** Daily CBOE VIX trajectory and US 10Y vs. 2Y Treasury yield dynamics.
* **Monthly Volatility Seasonality:** Monthly annualized volatility profile highlighting seasonal peaks in spring (`April`, `19.25%`) and late autumn (`November`, `15.80%`) versus calmer summer months (`July`, `9.85%`).

![Macro & Volatility Regime Monitor](Assets/Macro%20And%20Regime%20Monitor.png)

## Architecture & Modeling Highlights
* **Data & Modeling:** Star-schema structure separating market/macro time series and sleeve/mandate attributes, with interactive **Fund Sleeve** and **Analysis Window** filtering.
* **Performance & DAX Practices:** Upstream precomputation / clean measure design for drawdown and return/volatility metrics, explicit percentage and custom formatting, and `ISINSCOPE()` / total-row handling so non-additive limits are not misleadingly aggregated.
* **Governance & Transparency:** Designed so mandate thresholds, sleeve weights, and risk rules can be parameterized and audited clearly.

> **Disclaimer:** Historical market series are sourced from FRED for the `1/4/2021`–`12/17/2026` window; sleeve weights and mandate limit configurations are illustrative setup parameters for portfolio risk and governance demonstration purposes.

## Repository Contents
* `Risk_Analytics_Dashboard.pbix` — Power BI report file
* `Assets/` — High-resolution dashboard screenshots
* `FRED_Data/` — Source market data series from FRED
* `README.md` — Project documentation and architecture summary

