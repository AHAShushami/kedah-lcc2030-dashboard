# JKN Kedah LCC 2030 — 10-Clinic Carbon Infographic & Missing Data Audit

Interactive Low Carbon City (LCC 2030) carbon footprint dashboard, missing-data tracker, and technical audit for 10 deduplicated Kedah *Klinik Kesihatan* facilities submitted via KKM SKPPI `Borang LCC 2030`.

- **Live Infographic Dashboard (GitHub Pages):** https://ahashushami.github.io/kedah-lcc2030-dashboard/
- **Full Audit & Clinic-by-Clinic Report:** [LCC2030_Kedah_10_Clinics_Analysis_Report.md](./LCC2030_Kedah_10_Clinics_Analysis_Report.md)

## Key Highlights

- **3-Way Analytical Lens:** Switch between **Raw Reported** totals, **Matched-Month Normalized** trends (apples-to-apples calendar months + 12-month projections), and **Greenery-Corrected (1,000×)** sequestration sinks.
- **Partial-Year Illusion:** While raw totals show `-6.9%` to `-76.2%` reductions (because 12-month baselines are compared against 6–11 months of 2026 data), matched-month comparisons show **6 of 10 clinics actually increased electricity consumption** (`+5.6%` to `+19.6%`).
- **1,000× Greenery Sequestration Bug:** `Borang LCC 2030` subtracts forest (`-14.28`), landscape (`-2.62`), and trees (`-0.04`) in `tCO₂e` from a `kgCO₂e` sum—under-crediting `-51.46 tCO₂e` of 2026 carbon sinks as `-0.05 tCO₂e`.
- **Missing Data Tracker:** Highlights `10/10` missing LCC IDs & headcount, `8/10` missing 2026 solid waste, `5/10` missing PBT authority, `27/120` missing 2026 electricity months, and `3/10` missing full/baseline water records, with one-click CSV exports.
