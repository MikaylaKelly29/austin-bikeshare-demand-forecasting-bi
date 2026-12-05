[austin_bikeshare_readme.md](https://github.com/user-attachments/files/35921699/austin_bikeshare_readme.md)
# Subscription Demand Forecasting, YoY Pacing & Rider Segmentation

An end-to-end time-series forecasting and Business Intelligence case study combining **star-schema BigQuery SQL**, **structural-break root-cause analysis**, **Power BI Time-Intelligence DAX**, and **12-month demand forecasting** (`16.16%` holdout MAPE) across **2,916,659 Austin Bikeshare trips** (`2013-12` to `2026-08`).

## Tech Stack
* **Cloud SQL & Data Modeling:** Google BigQuery (`bigquery-public-data.austin_bikeshare` — star-schema join between `bikeshare_trips` and `bikeshare_stations`, segment normalization, `LAG` & rolling window frames)
* **Forecasting & Statistical Testing:** Python (`pandas`, `numpy`, `scipy.stats`, `matplotlib`), Jupyter Notebook
* **Business Intelligence:** Power BI Desktop (`DimDate` star schema, Time-Intelligence Quick Measures, interactive YoY & forecast dashboard)

## Key Findings & Commercial Impact
* **Data Governance & 2026 Pipeline-Gap Catch:** Audited `2,916,659` raw trips, isolated `1,058` extreme outliers (`> 24 hr`), and caught an incomplete 2026 logging outage (**May 2026**: 24 days; **June–July 2026**: 0 logged days; **August 2026**: 21 days). Flagging `is_complete_month` prevented artificial downward forecast bias.
* **Rider Segmentation (`Mann-Whitney U = 3,872,008.5, p < 0.001`):** `Subscriber` rides (`2,250,957` trips, `77.2%` of volume) average `18.90 min` daily median with `26.9%` weekend share, while `Casual` rides (`653,168` trips) average `37.26 min` with `46.0%` weekend share. Converting **5% of Casual volume** represents **~32,658 incremental Subscriber trips**.
* **Power BI YoY Pacing:** Complete 2025 data shows a **+47.50% YoY rebound** (`372,387` valid trips vs. `252,460` in 2024) with dual seasonal peaks in **April** and **October**.
* **12-Month Demand Forecast (`16.16%` Holdout MAPE):** Trained on `64` complete post-2020 months (`2021-01` to `2026-04`), Log-Linear Seasonal Trend OLS outperformed Multiplicative Holt-Winters (`29.19%` MAPE), projecting **384,945 trips** (`2026-05` to `2027-04`) with a **3.3x seasonal swing** from **July (`15,646`)** to **October 2026 (`51,636`, 95% CI: 22,735–117,276)**.

## Data Dictionary & Metric Definitions

| Field / Metric | Grain / Type | Definition & Governance Rule |
| :--- | :--- | :--- |
| `trip_date` | Date | Calendar date of trip `start_time` (links `1:*` to `DimDate[Date]`). |
| `rider_segment` | String | Normalized tier (`Subscriber`, `Casual`, `Other`, `Unknown`) parsed from raw `subscriber_type` strings. |
| `valid_trips` | Integer | Trips with duration between `2` and `1,440` minutes (excludes false unlocks and unreturned bikes). |
| `extreme_outlier_trips` | Integer | Audit count of trips `> 1,440` minutes (`> 24 hr`), preserved for governance transparency. |
| `is_complete_month` | Binary (`0`/`1`) | `1` for full logging months; `0` for partial `2026-05` (24d) and `2026-08` (21d) outage periods. |
| `is_weekend` | Binary (`0`/`1`) | `0` = Weekday (Mon–Fri), `1` = Weekend (Sat–Sun). |
| `rolling_7d_avg_trips` | Float | 7-day trailing moving average of `valid_trips` partitioned by `rider_segment`. |
| `rolling_30d_avg_trips` | Float | 30-day trailing moving average of `valid_trips` partitioned by `rider_segment`. |
| `YoY Growth %` | DAX Measure | Year-over-year percentage change in `valid_trips` via `DimDate` Time Intelligence. |
| `forecast_trips` | Float | 12-month forward demand projection from Log-Linear Seasonal Trend OLS (`16.16%` MAPE). |
| `ci_low_95` / `ci_high_95` | Float | Lower and upper `95%` prediction interval bounds for capacity planning. |

## Repository Files
* [austin\_bikeshare\_demand\_etl.sql](https://www.google.com/search?q=austin_bikeshare_demand_etl.sql) — BigQuery star-schema & window-function SQL pipeline.
* [austin\_bikeshare\_forecast\_eda.ipynb](https://www.google.com/search?q=austin_bikeshare_forecast_eda.ipynb) — Python notebook for audit, Mann-Whitney testing, and 12-month forecasting.
* [austin\_bikeshare\_powerbi\_scored.csv](https://www.google.com/search?q=austin_bikeshare_powerbi_scored.csv) — Daily × segment scored dataset for Power BI.
* [austin\_bikeshare\_monthly\_forecast.csv](https://www.google.com/search?q=austin_bikeshare_monthly_forecast.csv) — Monthly historical + 12-month forecast table with 95% confidence intervals.
* [austin\_bikeshare\_demand\_case\_study.pdf](https://www.google.com/search?q=austin_bikeshare_demand_case_study.pdf) — 7-slide executive presentation deck.
