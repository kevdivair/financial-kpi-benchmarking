# Financial KPI Benchmarking: PT Perta Life Insurance vs. 19 Competitors

End-to-end financial KPI benchmarking of **20 Indonesian life insurance companies** for fiscal year 2022, built with **Python**, **DuckDB (star schema)**, and **Tableau**. All figures are sourced from publicly available financial statements as of December 31, 2022, and industry data from AAJI (Indonesian Life Insurance Association).

> **Disclaimer:** This is a self-initiated portfolio project built entirely from publicly available financial reports. It does not use any internal company data and does not represent the views of PT Perta Life Insurance or any company mentioned.

---

## Dashboard

**Live dashboard:** [Tableau Public](https://public.tableau.com/views/kpibenchmarkingdashboard/Dashboard1)
<img width="1299" height="1999" alt="kpi_dashboard_benchmarking" src="https://github.com/user-attachments/assets/ca1fcf6f-644e-4c72-9d93-31c329f8ff6e" />


The Tableau dashboard (`kpi_dashboard_benchmarking.twbx`) benchmarks **PT Perta Life Insurance** against 19 competitors across six core financial KPIs.

---

## Business Question

> *"How competitive are PT Perta Life Insurance's financial KPIs in the Indonesian life insurance market? Where are we leading or falling behind our peers, and which areas require immediate strategic focus?"*

---

## KPI Definitions

| KPI | Formula | Direction |
| :--- | :--- | :--- |
| **Expense Ratio** (`rasio_beban`) | `operating_expenses / premiums` | Lower is better |
| **Claims Ratio** (`rasio_klaim`) | `claims / premiums` | Lower is better |
| **Solvency Ratio / RBC** (`rbc`) | Reported Risk-Based Capital ratio (OJK regulatory minimum: `100%` / `1.00`) | Higher is better |
| **Investment Return** (`imbal_investasi`) | `investment_income / total_investments` | Higher is better |
| **Premium Growth** (`pertumbuhan_premi`) | `(premiums - premiums_2021) / premiums_2021` | Higher is better |
| **Market Share** (`pangsa_pasar`) | `premiums / total_industry_premiums_2022` | Higher is better |

---

## Project Workflow

```text
table_benchmark_2022.xlsx
        │
        ▼
01_python_etl.ipynb          ──► validation.py, test_validation.py, kpi.py, test_kpi.py
        │                    ──► Star schema Parquet exports (dim_*.parquet, fact_financials.parquet)
        ▼
02_sql_warehouse.ipynb       ──► life_insurance_dw.duckdb (DuckDB star schema & SQL views)
        │                    ──► Window function & CTE benchmarking queries
        ▼
kpi_perta_life.xlsx          ──► kpi_dashboard_benchmarking.twbx (Tableau Public)
```

1. **Python ETL, Validation & EDA (`01_python_etl.ipynb`)**:
   - Standardizes Indonesian column headers into English and profiles 20 life insurance companies (14 fields in IDR millions and ratios).
   - Generates `validation.py` and runs 9 `pytest` unit tests (`test_validation.py`) checking schema completeness, nulls, duplicates, numeric data types, positive constraints, industry premium consistency, and anomalies (`claims > premiums`).
   - Computes all 6 KPIs, ranks PT Perta Life Insurance against the 19-peer median, and verifies formulas with 6 `pytest` unit tests (`kpi.py` & `test_kpi.py`).
   - Evaluates correlation between `premium_growth` and `claims_ratio` (`0.2344`) as well as `premium_growth` and `rbc_ratio` both with (`-0.2776`) and without (`-0.0568`) the extreme RBC outlier (*PT MSIG Life Insurance Indonesia*, `2,527.75%`), using IQR-based outlier annotations.
   - Segments companies into **Small** (`≤ 1T IDR`, 8 companies), **Medium** (`1T–4T IDR`, 7 companies), and **Large** (`> 4T IDR`, 5 companies) peer groups by 2022 gross premiums.
   - Normalizes the dataset into dimensional tables and exports them to `.parquet` files.

2. **DuckDB Star Schema & SQL Analytics (`02_sql_warehouse.ipynb`)**:
   - Loads the Parquet tables into a persistent DuckDB warehouse (`life_insurance_dw.duckdb`) with primary and foreign key constraints.
   - Creates `v_data_2022` (using DuckDB `PIVOT`) and `v_kpi` to compute all six KPIs directly in SQL.
   - Ranks PT Perta Life Insurance against all 20 companies using SQL **Window Functions** (`MIN`, `MAX`, `MEAN`, `MEDIAN`, `DENSE_RANK`) and **CTEs**.
   - Exports the final KPI table to `kpi_perta_life.xlsx` for Tableau ingestion.

3. **Visualization (`kpi_dashboard_benchmarking.twbx`)**:
   - Interactive Tableau dashboard comparing PT Perta Life Insurance against its 19 peers across all six KPIs.

---

## Star Schema Architecture

| Table | Type | Key Columns |
| :--- | :--- | :--- |
| `fact_financials` | Fact | `fact_id` (PK), `company_id` (FK), `period_id` (FK), `metric_id` (FK), `amount` |
| `dim_company` | Dimension | `company_id` (PK), `company`, `audit_status` |
| `dim_period` | Dimension | `period_id` (PK), `period` (`31 Des 2022`), `basis` (`Konvensional` / `Konsolidasi`) |
| `dim_metric` | Dimension | `metric_id` (PK), `metric_name`, `unit` (`IDR` / `%`) |

**SQL Views in `life_insurance_dw.duckdb`:**
- `v_data_2022`: Pivoted wide view joining `fact_financials` with all three dimension tables.
- `v_kpi`: Calculates the six benchmark KPIs per company.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `01_python_etl.ipynb` | Data cleaning, `pytest` validation & KPI test suites, EDA, correlation analysis, peer grouping, and Parquet export |
| `02_sql_warehouse.ipynb` | DuckDB star schema creation, SQL `PIVOT` & KPI views, window-function ranking queries, and Excel export |
| `table_benchmark_2022.xlsx` | Raw input dataset covering 20 Indonesian life insurers (FY2022, 2021 premiums, and AAJI industry total) |
| `kpi_perta_life.xlsx` | Exported SQL KPI table used as the data source for Tableau |
| `kpi_dashboard_benchmarking.twbx` | Packaged Tableau workbook |

---

## How to Run

1. Install the required Python libraries:
   ```bash
   pip install pandas matplotlib pytest duckdb openpyxl pyarrow
   ```
2. Ensure `table_benchmark_2022.xlsx` is in the same working directory.
3. Run `01_python_etl.ipynb` from top to bottom to generate the validation/KPI modules (`validation.py`, `test_validation.py`, `kpi.py`, `test_kpi.py`) and export the `.parquet` star schema tables.
4. Run `02_sql_warehouse.ipynb` to build `life_insurance_dw.duckdb`, execute the SQL views and window-function queries, and output `kpi_perta_life.xlsx`.
5. Open `kpi_dashboard_benchmarking.twbx` in Tableau Desktop or Tableau Public to explore the interactive visuals.

---

## Key Findings (FY2022)

| KPI | PT Perta Life | All-20 Median | 19-Peer Median | Rank (of 20) | Takeaway |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Premium Growth** | **40.39%** | 3.11% | 1.80% | **#1** | Leads all 20 companies in top-line growth from a small base. |
| **Investment Return** | **5.34%** | 5.29% | 5.24% | **#10** | Performs right in line with the industry median. |
| **Expense Ratio** | **17.87%** | 16.80% | 16.49% | **#12** | Slightly above the peer median (cost efficiency is near typical). |
| **Market Share** | **0.36%** | 0.95% | 1.15% | **#15** | Small market footprint (`IDR 686.5B` vs. `IDR 192.08T` industry total), leaving substantial room to scale. |
| **Solvency (RBC)** | **276.92%** | 463.93% | 499.09% | **#17** | Comfortably above OJK's `100%` regulatory minimum, though lower than capital-heavy peers. |
| **Claims Ratio** | **74.96%** | 42.97% | 42.47% | **#18** | Primary operational gap—3rd highest claims burden among the 20 insurers, ~32 percentage points above median. |

### Strategic Takeaways
1. **Top-Line Momentum (#1 in Premium Growth):** PT Perta Life Insurance grew gross premiums by **40.39%** YoY (`IDR 489.0B` to `IDR 686.5B`), outpacing every competitor in the sample despite holding a **0.36%** market share.
2. **Claims Management Is the #1 Priority:** At **74.96%**, Perta Life's claims ratio ranks **#18 of 20** (behind only *PT Chubb Life* at `80.69%` and *PT Bhinneka Life* at `107.64%`), compressing underwriting margins even though operating expenses (**17.87%**) and investment yield (**5.34%**) are close to market medians.
3. **Capital Cushion & Outlier Dynamics:** Perta Life's RBC (**276.92%**) safely exceeds the **100%** OJK threshold, while the market-wide RBC average (`623.10%`) is heavily skewed upward by *PT MSIG Life Insurance Indonesia* (`2,527.75%`), *PT Panin Dai-ichi Life* (`1,454.00%`), and *PT Chubb Life* (`1,336.25%`).

---

## Notes & Limitations

- **Single-Year Cross-Section:** Covers FY2022 financial statements as of December 31, 2022, using FY2021 gross premiums solely to compute YoY premium growth.
- **Reporting Basis & Audit Status:** 18 companies use conventional standalone statements (`Konvensional`) and 2 (*PT Asuransi Jiwa Taspen* and *PT Equity Life Indonesia*) use consolidated statements (`Konsolidasi`). One company (*PT BNI Life Insurance*, Q4 2022) and the AAJI industry total (`IDR 192.08 trillion` across 58 life insurers) were unaudited at the time of data collection.
- **Median Definitions:** Notebook `01_python_etl.ipynb` computes both the 19-competitor median (excluding PT Perta Life) for direct peer comparison and the full 20-company median (matching the SQL window functions in `02_sql_warehouse.ipynb`).

---

## Tech Stack

Python · pandas · Matplotlib · pytest · DuckDB · SQL · Tableau Public

