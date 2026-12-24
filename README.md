# Financial KPI Benchmarking: Company X vs. 19 Competitors

End-to-end financial benchmarking of 20 Indonesian life insurance companies for fiscal year 2022, built with **Python**, **SQL (star schema)**, and **Tableau**. All figures come from publicly available financial reports.

> **Disclaimer:** This is a self-initiated project built entirely from publicly available financial reports. It does not use any internal company data and does not represent the views of any company mentioned.

---

## Dashboard

**Live dashboard:** [Tableau Public](https://public.tableau.com/views/kpibenchmarkingdashboard/Dashboard1)

<img width="1299" height="1999" alt="kpi_dashboard_benchmarking" src="https://github.com/user-attachments/assets/5ee7f486-ee7a-4d97-ad82-1d52061f5e7d" />

The Tableau dashboard (`kpi_benchmarking_dashboard.twbx`) compares Company X against 19 competitors on six KPIs, with ranking and distance to the median shown on each KPI card.

## Business question

How does Company X perform against its peers on efficiency, claims, solvency, investment, growth, and market share?

## KPIs

| KPI | Formula | Better when |
|---|---|---|
| Expense ratio (Rasio Beban) | operating expenses / premium | lower |
| Claims ratio (Rasio Klaim) | claims paid / premium | lower |
| Solvency (RBC) | reported RBC ratio (regulatory minimum 100%) | higher |
| Investment return (Imbal Investasi) | investment income / investment balance | higher |
| Market share (Pangsa Pasar) | premium / total industry premium (AAJI) | higher |
| Premium growth (Pertumbuhan Premi) | (premium 2022 - premium 2021) / premium 2021 | higher |

## Workflow

```text
tabel_benchmark_2022.xlsx
        │
        ├──► 01_kpi_and_eda.ipynb      Python: KPIs, EDA, validation, pytest, peer grouping
        │
        └──► 02_sql_star_schema.ipynb  SQLite star schema → SQL views → KPI Excel export
                                              │
                                              ▼
                                  kpi_benchmarking_dashboard.twbx (Tableau)
```

1. **Python (`01_kpi_and_eda.ipynb`)**: calculates each KPI step by step, ranks the company against peers, and compares it with the median. Also includes:
   - descriptive statistics per KPI
   - correlation between premium growth and RBC, with and without an outlier
   - a data validation function (required columns, missing values, positive values, consistent industry total, anomaly warnings)
   - assert checks and `pytest` unit tests for the six KPI functions
   - peer grouping by premium size (Small, Medium, Large)
2. **SQL (`02_sql_star_schema.ipynb`)**: loads the data into a SQLite star schema, then calculates the KPIs with SQL views.
3. **Tableau (`kpi_benchmarking_dashboard.twbx`)**: the exported KPI table is the data source for the dashboard.

## Star schema

| Table | Type | Columns |
|---|---|---|
| `fact_laporan` | Fact | company, period, metric, value, source file |
| `dim_perusahaan` | Dimension | company ID, company name |
| `dim_periode` | Dimension | period ID, report date, year |
| `dim_metrik` | Dimension | metric ID, metric name, unit |

`fact_laporan` has a composite primary key (company, period, metric) and three foreign keys. Industry total premium is stored as one extra row in `dim_perusahaan` (AAJI), and 2021 premium is stored as a regular fact row with the 2021 period.

Views: `v_data_2022`, `v_data_semua`, `v_kpi`.

## Repository contents

| File | Description |
|---|---|
| `01_kpi_and_eda.ipynb` | KPI calculation, EDA, validation, tests, peer grouping |
| `02_sql_star_schema.ipynb` | Star schema, SQL views, KPI export |
| `tabel_benchmark_2022.xlsx` | Input data (20 companies, FY2022, with 2021 premium and industry total) |
| `kpi_benchmarking_dashboard.twbx` | Tableau packaged workbook |

## How to run

1. Open a notebook in Google Colab (or Jupyter).
2. Upload `tabel_benchmark_2022.xlsx` when the notebook asks for it.
3. Run all cells from top to bottom.

Notebook 01 writes `kpi.py` and `test_kpi.py`, then runs `pytest` on them.
Notebook 02 builds a fresh SQLite database each run and exports the KPI table to Excel.

Libraries: `pandas`, `sqlite3`, `matplotlib`, `adjustText`, `pytest`.

## Data sources

Company financial reports as of 31 December 2022, and total industry premium from AAJI (Indonesian Life Insurance Association). The full list of links is in `docs/data_sources.md`.

## Key Findings
• Company X leads all 20 peers in premium growth (40.39% vs. the 1.80% peer median), showing strong sales momentum despite holding a small 0.36% market share (#15 of 20). So what: Its current sales strategy is working well and has plenty of room to scale.

• Company X falls behind peers in claims ratio, spending 74.96% of its premiums on claims (#18 of 20 vs. the 42.47% peer median), which leaves little profit left over even though its expense ratio (17.87%, #12) and investment return (5.34%, #10) are close to the peer median. So what: Fixing high claim payouts is the #1 priority to improve profit margins.

• Company X's solvency ratio (276.92%, #17 of 20) sits safely above the 100% OJK minimum, but being well below the 499.09% peer median shows that fast growth without lowering claims puts pressure on its backup capital. So what: Company X must retain more profit to keep its safety cushion strong as it grows.

## Notes and limitations

- Single-year snapshot (FY2022), with 2021 used only for premium growth.
- Total industry premium (AAJI) and one company's report were **unaudited** at the time of collection.
- Dashboard medians are taken across all 20 companies, including Company X. In notebook 01, the median is taken across the 19 competitors only, so small differences between the two are expected.
- Premium growth and market share depend on the AAJI industry total, so they inherit its unaudited status.
- One company has an RBC far above the rest (over 2,500%), which stretches the scale of the RBC charts.

## Tools

Python · pandas · SQLite · pytest · Tableau Public · Google Colab
