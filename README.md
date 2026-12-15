# JKN Kedah LCC 2030 — 10-Clinic Carbon Infographic & Missing Data Audit

Interactive Low Carbon City (LCC 2030) carbon footprint dashboard, missing-data tracker, APA 7th edition presentation visuals, and technical audit for 10 deduplicated Kedah *Klinik Kesihatan* facilities submitted via KKM SKPPI `Borang LCC 2030`.

- **Live Infographic & APA 7th Gallery (GitHub Pages):** https://ahashushami.github.io/kedah-lcc2030-dashboard/
- **Full APA 7th Audit & Clinic-by-Clinic Report:** [LCC2030_Kedah_10_Clinics_Analysis_Report.md](./LCC2030_Kedah_10_Clinics_Analysis_Report.md)

![Executive Summary Infographic](./figures/fig6_executive_infographic.png)

## APA 7th Edition Presentation Figures (`./figures/`)

| Figure | Title | Formats |
|---|---|---|
| **Figure 1** | *Reported Form Variance Versus Matched-Month Electricity Consumption Change Across 10 Kedah Health Clinics* | [PNG](./figures/fig1_partial_year_illusion.png) · [SVG](./figures/fig1_partial_year_illusion.svg) |
| **Figure 2** | *Facility Carbon Footprint by Emission Scope Comparing Baseline and 2026 Partial-Year Submissions* | [PNG](./figures/fig2_emissions_by_scope.png) · [SVG](./figures/fig2_emissions_by_scope.svg) |
| **Figure 3** | *Effect of Correcting the 1,000-Fold Greenery Sequestration Unit Discrepancy on Net 2026 Emissions* | [PNG](./figures/fig3_greenery_unit_bug_impact.png) · [SVG](./figures/fig3_greenery_unit_bug_impact.svg) |
| **Figure 4** | *Monthly Electricity Consumption Profiles (January–December) Across All 10 Kedah Health Clinics* | [PNG](./figures/fig4_monthly_load_profiles.png) · [SVG](./figures/fig4_monthly_load_profiles.svg) |
| **Figure 5** | *Facility Data Completeness Scores and Month-by-Month 2026 Utility Reporting Gaps* | [PNG](./figures/fig5_missing_data_matrix.png) · [SVG](./figures/fig5_missing_data_matrix.svg) |
| **Figure 6** | *Executive Summary Infographic: JKN Kedah LCC 2030 Carbon Audit, Missing Data Profile, and Remediation Roadmap* | [PNG](./figures/fig6_executive_infographic.png) · [SVG](./figures/fig6_executive_infographic.svg) |

## Key Highlights

- **3-Way Analytical Lens:** Switch between **Raw Reported** totals, **Matched-Month Normalized** trends (apples-to-apples calendar months + 12-month projections), and **Greenery-Corrected (1,000×)** sequestration sinks.
- **Partial-Year Illusion:** While raw totals show `-6.9%` to `-76.2%` reductions (12-month baselines vs. 6–11 months of 2026 data), matched-month comparisons show **6 of 10 clinics actually increased electricity consumption** (`+5.6%` to `+19.6%`).
- **1,000× Greenery Sequestration Bug:** `Borang LCC 2030` subtracts forest (`-14.28`), landscape (`-2.62`), and trees (`-0.04`) in `tCO₂e` from a `kgCO₂e` sum—under-crediting `-51.46 tCO₂e` of 2026 carbon sinks as `-0.05 tCO₂e`.
- **Missing Data Tracker:** Highlights `10/10` missing LCC IDs & headcount, `8/10` missing 2026 solid waste, `5/10` missing PBT authority, `27/120` missing 2026 electricity months, and `44/120` missing 2026 water months, with one-click CSV exports.
