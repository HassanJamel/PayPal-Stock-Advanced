
<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/paypal-stock-advanced-eda-storytelling" target="_blank">
    <img src="2009.png" alt="PayPal" alt="PYPL" width="500">
  </a>
</p>
<br>
## 1) Project Overview

This project documents and packages a historical stock-price dataset for **PayPal Holdings, Inc. (ticker: PYPL)** in a Kaggle-friendly format. The dataset is a daily OHLCV time series (Open, High, Low, Close, Volume) intended for:

- Time-series forecasting
- Volatility and risk analysis
- Trading strategy backtesting
- Feature engineering and anomaly/event analysis

The file analyzed is `PYPL.csv`.

## 2) Dataset Snapshot

- **Dataset file:** `PYPL.csv`
- **Entity:** PayPal Holdings, Inc. (NASDAQ: PYPL)
- **Rows (observations):** 2,660
- **Columns (features):** 6
- **Date range:** 07/06/2015 to 01/30/2026
- **Frequency:** Trading days (weekdays only; no weekend rows)
- **Missing values:** 0 across all columns
- **Duplicate dates:** 0

## 3) Column Definitions and Details (Kaggle Dataset Metadata)

| Column | Type | Unit | Description | Example | Quality Notes |
|---|---|---|---|---|---|
| `Date` | Date | MM/DD/YYYY | Trading date for the record. | `7/6/2015` | Unique per row, continuous across trading calendar only. |
| `Open` | Float | USD/share | Opening price at market open for the date. | `37.91235756` | Must satisfy `Low <= Open <= High` under normal market logic. |
| `High` | Float | USD/share | Highest traded price during the session. | `39.6583214` | Generally greater than or equal to `Open`, `Close`, and `Low`. |
| `Low` | Float | USD/share | Lowest traded price during the session. | `35.91697032` | Generally less than or equal to `Open`, `Close`, and `High`. |
| `Close` | Float | USD/share | Closing price at end of the session. | `36.62533188` | Main target column for many forecasting tasks. |
| `Volume` | Integer | Shares | Number of shares traded during the session. | `5866600` | Non-negative, strongly event-sensitive (earnings/news spikes). |

### Column-level summary statistics

- **Open:** min `30.7489`, max `308.9458`, mean `96.6301`
- **High:** min `31.2079`, max `309.4446`, mean `97.9246`
- **Low:** min `29.9308`, max `304.5260`, mean `95.1758`
- **Close:** min `30.5594`, max `307.8184`, mean `96.5713`
- **Volume:** min `1,680,000`, max `136,264,000`, mean `10,846,983`

## 4) Top 5 Kaggle Tags (Project + Dataset)

1. `finance`
2. `stock-market`
3. `time-series`
4. `forecasting`
5. `algorithmic-trading`

## 5) SEO-Optimized Project Name and Description

- **SEO Project Name:**  
  **PYPL Stock Price History (2015-2026): Daily OHLCV Time-Series Dataset for Forecasting & Trading**

- **SEO Description:**  
  Historical daily OHLCV dataset for PayPal (PYPL) from 07/06/2015 to 01/30/2026, designed for Kaggle workflows in time-series forecasting, volatility modeling, event analysis, and algorithmic trading strategy backtesting.

## 6) Coverage

### Data coverage

- Covers **2,660 trading sessions** over approximately **10.6 years**.
- Includes all weekday market sessions represented in the source export.
- Weekend and exchange holiday gaps are expected for market data and are not missing-data errors.
- Suitable for:
  - Medium/long horizon forecasting
  - Regime shift analysis (bull/bear cycles)
  - Event-driven volume/price studies

### Quality coverage

- **Completeness:** 100% non-null across all columns.
- **Date integrity:** No duplicate dates found.
- **Schema consistency:** Stable 6-column OHLCV structure.

## 7) Temporal and Geospatial Scope

- **Start date (MM/DD/YYYY):** `07/06/2015`
- **End date (MM/DD/YYYY):** `01/30/2026`
- **Temporal granularity:** Daily (trading day)
- **Geospatial scope:** United States market context (NASDAQ listing)
- **Relevant country/city:** United States (primary exchange ecosystem; PayPal HQ historically in San Jose, California)

## 8) Provenance and Transformations

### Provenance (source context)

The dataset represents **historical market prices for ticker PYPL** (PayPal Holdings, Inc.) in OHLCV format commonly distributed by financial market data providers.

### Transformations applied/assumed in this project

- Retained canonical OHLCV fields only.
- Column order in this file is: `Date, Close, High, Low, Open, Volume`.
- No null-imputation was needed (no empty values found).
- No row-level deduplication was needed (no duplicate dates found).
- Date values are interpreted in U.S. style `MM/DD/YYYY`.

If this dataset is further processed for modeling, recommended transformations are:

- Sort ascending by `Date` before feature generation.
- Create lag features and rolling indicators (e.g., returns, moving averages, ATR).
- Normalize/scaling as model-dependent.
- Split train/validation/test chronologically to avoid leakage.

## 9) Dataset Collection Methodology

1. Identify the target instrument ticker (`PYPL`) and exchange context.
2. Export historical daily bars (OHLCV) for the desired date interval from a trusted market-data source.
3. Store as CSV with one row per trading day.
4. Validate schema and data quality:
   - Field presence and types
   - Date parseability and uniqueness
   - Null checks
   - Basic numeric sanity constraints (`Low <= High`, non-negative volume)
5. Package with metadata/documentation for Kaggle publication.

## 10) Biggest Problems and Challenges Facing This Project

1. **Non-stationarity:** Financial time series drift across macro regimes, making past patterns unstable.
2. **Event shocks:** Earnings, regulation, and macro news can cause sudden structural breaks.
3. **Limited features:** OHLCV alone may underperform without macro, sentiment, and fundamentals.
4. **Data leakage risk:** Random splits can inflate accuracy in time-series tasks.
5. **Evaluation mismatch:** Good error metrics may not translate into profitable or robust trading outcomes.
6. **Survivorship/context bias:** Single-asset focus may not generalize across sectors or periods.

## 11) Dataset Source (Reference + Link)

- **Primary reference source (recommended):** Yahoo Finance historical data page for PYPL  
  https://finance.yahoo.com/quote/PYPL/history/

Note: Verify exported rows against the source at download time, since market data providers can revise adjusted values, historical corrections, and recent rows.

## 12) How the Problem Developed (Step-by-Step)

1. **Business question emerged:** Need to understand and forecast PYPL price behavior for research/trading decisions.
2. **Raw historical data gathered:** Daily OHLCV records were collected for PYPL over a multi-year horizon.
3. **Data quality validation performed:** Checked schema, nulls, duplicate dates, and temporal continuity on trading days.
4. **Problem reframed as time series:** Chosen target (`Close` or return) and predictor structure from historical lags/features.
5. **Baseline modeling started:** Simple benchmarks (naive persistence, moving average, linear/AR models) establish reference performance.
6. **Advanced modeling explored:** Tree/boosting, sequence models, or hybrid approaches tested with time-aware validation.
7. **Operational constraints recognized:** Regime shifts, event shocks, and leakage risk identified as core reliability barriers.
8. **Kaggle-ready packaging completed:** Metadata, coverage, provenance, scope, and tags documented for reproducible public use.

## 13) Short PRD (Product Requirements)

### Goal

Deliver a clean, well-documented Kaggle dataset and project brief for PYPL daily market data, enabling reproducible forecasting and trading research.

### Target users

- Data scientists
- Quant researchers
- Kaggle competitors
- Finance analysts and students

### Core requirements

- Accurate dataset documentation (schema + metadata)
- Clear provenance and temporal/geospatial scope
- Kaggle-optimized discoverability (tags + SEO title/description)
- Explicit risks/challenges and methodological guidance

### Success criteria

- Users can understand columns and data limitations in under 5 minutes.
- Dataset can be used immediately for time-series experiments without additional cleaning.
- Metadata aligns with Kaggle dataset publication expectations.
