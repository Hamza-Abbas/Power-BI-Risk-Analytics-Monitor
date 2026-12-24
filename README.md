# Portfolio Risk & Mandate Monitor | Power BI

**Can a sleeve stay within its volatility limit and still breach its drawdown limit?** In this historical analysis (`4 January 2021 – 17 December 2026`), two of three illustrative fund sleeves breached their drawdown thresholds despite staying inside their volatility limits.

This two-page Power BI report evaluates sleeve-level risk and mandate thresholds against S&P 500 daily price history on **Page 1**, and pairs those results with CBOE VIX regimes, US Treasury yields, and monthly volatility seasonality on **Page 2**.

[Open Power BI Report](./Risk_Analytics_Dashboard.pbix) · [Source Data (`FRED_Data/`)](./FRED_Data/) · [Methodology](#how-the-model-works)

---

## 1. Risk & Mandate Overview

![Risk & Mandate Overview showing drawdown trajectory, sleeve weights, and mandate compliance](./Assets/Risk%20And%20Mandate%20Overview.png)

* **Full-window headline KPIs (`4 Jan 2021 – 17 Dec 2026`):** `13.16%` annualized volatility, `−19.92%` max drawdown, `−1.28%` daily 95% historical VaR, `1.40%` tracking error vs. benchmark, and `Within Limit` volatility status.
* **Divergent limit outcomes:** `Defensive Multi-Asset` had the smallest decline (`−12.71%`) yet the largest relative breach (`0.71` percentage points past its `−12%` limit); `Core Equity` breached `−25%` (`−25.43%`), while `Tactical Growth` (`−21.61%` vs. `−30%`) stayed within its drawdown limit.
* **Card vs. table scope:** The top volatility status card reflects volatility governance, whereas the table evaluates each sleeve's drawdown limit independently based on worst peak-to-trough decline in the selected window.

| Fund Sleeve | Annualized Volatility | Volatility Limit | Max Drawdown Proxy | Drawdown Limit | Drawdown Status |
|---|---:|---:|---:|---:|---|
| Core Equity | 16.80% | 20% | −25.43% | −25% | **Breach** |
| Defensive Multi-Asset | 8.40% | 12% | −12.71% | −12% | **Breach** |
| Tactical Growth | 14.28% | 24% | −21.61% | −30% | Within limit |

**Quick comparison to try:** Filter to **Core Equity Sleeve** vs. **Tactical Growth Sleeve** over the full date range. Both benchmark against 100% S&P 500 exposure: matching 100% yields `0.00%` tracking error, while an `85%` exposure gap on Tactical Growth yields `2.52%` annualized tracking error.

---

## 2. Macro & Volatility Regime Monitor

![Macro & Volatility Regime Monitor showing VIX, 2Y/10Y Treasury yields, and monthly annualized volatility](./Assets/Macro%20And%20Regime%20Monitor.png)

* **Market backdrop at window end:** VIX at **20.38** (inside the report's `15–25` elevated regime), with the 10Y Treasury yield (`4.99%`) vs. 2Y yield (`4.81%`) at an **18 bps (`0.18%`)** spread.
* **Calendar-month volatility:** Grouping daily returns by month across the window shows a peak in **April** (`19.25%`) and a trough in **July** (`9.85%`)—a sample observation rather than proof of a fixed seasonal rule.

---

## How the Model Works

Power Query standardizes four FRED CSV series into a daily market layer separated from sleeve weight and mandate threshold tables, with DAX measures dynamically responding to date and sleeve filters.

| Object | Role |
|---|---|
| `Fact_Market_Daily` | Daily observations by series and date, plus the S&P 500 series used for drawdown |
| `Fact_Fund_Allocations` | Sleeve exposure, benchmark exposure, and mandate limits by fund and series |
| `Dim_Date` | Calendar dates and month/period attributes |
| `Dim_Fund` | Fund sleeve, strategy, and mandate attributes |
| `Dim_Series_Asset` | Series metadata and descriptions |

### Sleeve Exposure & Aggregation
Each sleeve models an independent exposure scenario (% invested in the S&P 500 index; remaining balance earns `0%` in this simulation) rather than summing into a single portfolio:

* **Core Equity:** `100%` S&P 500 exposure vs. `100%` benchmark
* **Tactical Growth:** `85%` S&P 500 exposure vs. `100%` benchmark
* **Defensive Multi-Asset:** `50%` S&P 500 exposure vs. `60%` benchmark

With **All** selected, DAX averages exposures (`78.33%` portfolio vs. `86.67%` benchmark—equivalent to equal-weighting the three scenarios for daily returns) and compares volatility against the average selected limit; individual sleeve rows should be used for specific mandate checks. VIX and Treasury series provide macro context and do not generate sleeve returns.

### Risk Metric Definitions
* **Annualized Volatility:** Sample standard deviation of daily sleeve returns × √252
* **Tracking Error:** Sample standard deviation of `(daily sleeve return − benchmark return)` × √252
* **Historical VaR (95%, 1-day):** 5th percentile of valid daily sleeve returns (signed; `−1.28%` across All indicates tail losses can exceed this threshold)
* **CVaR (95%):** Mean of daily returns at or below the 95% VaR cutoff
* **Drawdown Proxy & Max Drawdown Proxy:** S&P 500 decline from running peak × sleeve exposure, and the worst resulting decline over the window

### Scope & Limitations
* **Illustrative mandates & simplified returns:** Sleeve names, weights, and mandate limits are illustrative; equity returns are price-based (excluding dividends), and bond holdings, fees, and trading costs are not modeled.
* **Drawdown approximation:** Scaling index drawdown approximates partially invested sleeves; a path-dependent multi-asset portfolio with dynamic weights or rebalancing would compound weighted daily returns before measuring peak-to-trough declines.
* **VIX regime bands:** `< 15` (Low), `15–25` (Elevated), `> 25` (Stress) are project configuration thresholds.

---

## Run Locally & Reproduce

1. Open [Risk_Analytics_Dashboard.pbix](./Risk_Analytics_Dashboard.pbix) in Power BI Desktop (the saved model includes the snapshot data).
2. To refresh from local files, go to **Transform data → Fact_Market_Daily → Advanced Editor**, update the four `File.Contents` paths to your local `FRED_Data/` folder, and keep the two-column CSV schema.
3. Click **Close & Apply** and **Refresh**, then select all sleeves and `4 Jan 2021 – 17 Dec 2026` to match the screenshots.

**Sanity check:** `1,497` S&P 500 prices produce `1,496` daily returns (`16.80%` full-exposure annualized volatility); a `15` percentage-point exposure difference on Tactical Growth (`100%` vs. `85%`) aligns with `2.52%` tracking error.

## Data Sources & Repository Structure

* **FRED Series:** [SP500](https://fred.stlouisfed.org/series/SP500) (S&P Dow Jones Indices), [VIXCLS](https://fred.stlouisfed.org/series/VIXCLS) (Cboe), [DGS2](https://fred.stlouisfed.org/series/DGS2) & [DGS10](https://fred.stlouisfed.org/series/DGS10) (Federal Reserve Board).
* **Files:** `Risk_Analytics_Dashboard.pbix`, `README.md`, `Assets/` (report screenshots), and `FRED_Data/` (source CSVs).

**[Hamza Abbas](https://github.com/Hamza-Abbas)** · Power BI · Power Query (M) · DAX · Financial Risk Analytics
