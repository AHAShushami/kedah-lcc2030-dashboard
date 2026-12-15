# JKN Kedah Low Carbon City (LCC 2030) — 10-Clinic Audit & Analysis Report

**Data Source:** Published Google Sheet (`Borang LCC 2030` / *Sistem Laporan Karbon KKM*)  
**Audit Date:** 15 December 2026  
**Scope:** 15 raw submissions deduplicated to **10 unique *Klinik Kesihatan* facilities** across 10 districts in Kedah.

---

## 1. Executive Summary & State-Level Rollup

On the surface, the published Borang LCC 2030 sheet shows every Kedah clinic reducing emissions by **-6.9% to -76.2%** in 2026 (statewide raw drop of **-22.0%**, from **1,548.90 tCO₂e** to **1,207.61 tCO₂e**). However, a line-by-line audit reveals that **this apparent reduction is an artifact of partial-year reporting and calculation errors**:

1. **Partial-Year Reporting Distortion:** All 10 clinics entered **12 months** for their baseline year, but only **6 to 11 months** for 2026 (leaving the remaining months as `0`). When compared strictly on **matched calendar months**, **6 of 10 clinics actually increased electricity consumption** (`+5.6%` to `+19.6%`). Across the 9 clinics without unit-entry errors (excluding KK Teloi Timur), matched-month electricity rose **+8.6%**, from **1,361,322.1 kWh** to **1,478,565.9 kWh**.
2. **1,000× Greenery Sequestration Bug in the Form:** The form sums Scope 1–3 emissions in **kilograms (`kgCO₂e`)** but subtracts greenery sequestration in **tonnes (`tCO₂e`)**, under-crediting tree and forest sinks by a factor of **1,000×**. Across the 6 clinics reporting greenery, true 2026 sequestration is **-51.46 tCO₂e**, versus **-0.05 tCO₂e** credited by the form.
3. **Critical Clinic-Level Errors:** **KK Teloi Timur** entered 2026 electricity **100× too low** (`434.2 kWh` over 11 months vs. `42,953 kWh` in 2024), while **KK Alor Janggus** (Row 9) has **129 columns instead of 128**, shifting its final totals one column to the right.

### Executive Synthesis Visual

**Figure 6**

*Executive Summary Infographic: JKN Kedah LCC 2030 Carbon Audit, Missing Data Profile, and Remediation Roadmap*

![Figure 6](./figures/fig6_executive_infographic.png)

*Note.* Data extracted from 15 `Borang LCC 2030` Google Sheet submissions deduplicated to 10 unique Kedah *Klinik Kesihatan* facilities as of 15 December 2026. Clean matched-month electricity growth (`+8.6%`) excludes KK Teloi Timur due to a 100-fold unit-entry error in 2026 kilowatt-hour records.

### Statewide Scope Breakdown (10 Deduplicated Clinics)

**Table 1**

*Statewide Greenhouse Gas Emissions by Scope Across 10 Deduplicated Kedah Health Clinics*

| Emission Scope | Baseline (kgCO₂e) | Baseline Share | 2026 Partial (kgCO₂e) | 2026 Share | Audit Notes |
|---|---:|---:|---:|---:|---|
| **Electricity** (`0.694 / kWh`) | 1,390,344.8 | 89.8% | 1,124,976.1 | 93.2% | Dominant driver; 6–11m reported in 2026 |
| **Vehicle Mobility** (`1.92 P / 2.74 D`) | 117,691.8 | 7.6% | 57,228.6 | 4.7% | Incomplete/zero in 2026 for Ayer Hangat & Alor Janggus |
| **Water Supply** (`0.419 / m³`) | 23,427.3 | 1.5% | 23,266.9 | 1.9% | Missing in Pendang, Alor Janggus, Ayer Hangat (2025) |
| **Genset Diesel** (`2.74 / L`) | 12,906.1 | 0.8% | 0.0 | 0.0% | Only Alor Janggus 2025 (`4,710.25 L`) |
| **Net Solid Waste** (`0.58656 / kg`) | 4,576.3 | 0.3% | 2,190.8 | 0.2% | Only Tunjang & Teloi Timur report waste; Naka recycling only |
| **Greenery — Form Buggy** (`tCO₂e`) | -50.4 | 0.0% | -51.5 | 0.0% | Subtracts `-0.04` per tree instead of `-40 kgCO₂e` |
| **Net Total (Form Reported)** | **1,548,895.9** | **100.0%** | **1,207,611.0** | **100.0%** | **-22.0% raw (partial year)** |
| **Greenery — Corrected (1,000×)** | **-50,381.0** | -3.25% | **-51,461.0** | -4.26% | `-14,280/ha` forest, `-2,620/ha` landscape, `-40/tree` |
| **Net Total (Greenery-Corrected)** | **1,498,565.3** | — | **1,156,201.4** | — | Recovers **51.41 tCO₂e** in 2026 carbon sinks |

*Note.* Baseline figures cover 12 calendar months per facility (2025 for eight clinics, 2024 for KK Teloi Timur, 2012 for KK Tunjang); 2026 figures cover 6–11 partial months.

**Figure 1**

*Reported Form Variance Versus Matched-Month Electricity Consumption Change Across 10 Kedah Health Clinics*

![Figure 1](./figures/fig1_partial_year_illusion.png)

*Note.* Reported variance compares unadjusted 12-month baseline totals against partial 6–11-month 2026 totals. Matched-month electricity change compares identical active calendar months in 2026 against the corresponding baseline months. ᵃKK Teloi Timur's `-99.0%` matched electricity change reflects a 100-fold decimal/unit entry error (`27.7–54.7 kWh/month` in 2026 vs. `3,060–4,529 kWh/month` in 2024).

**Figure 2**

*Facility Carbon Footprint by Emission Scope Comparing Baseline and 2026 Partial-Year Submissions*

![Figure 2](./figures/fig2_emissions_by_scope.png)

*Note.* Values show gross emissions before greenery sequestration deductions, ordered descending by baseline total (`tCO₂e`). Upper translucent bars represent 12-month baselines; lower solid bars represent partial 2026 submissions (`6–11` months).

---

## 2. Verified Borang LCC 2030 Emission Factors & Systemic Audit

Reconstructing every non-shifted row directly from monthly activity columns reproduces `final_base_total` and `final_curr_total` within **`±0.01 kgCO₂e`**, proving the exact emission factors implemented inside the embedded Google Apps Script form:

**Table 2**

*Verified Emission Factors Implemented in Borang LCC 2030*

| Category | Verified Form Factor | Unit | Audit Verification |
|---|---|---|---|
| **Electricity** | `0.694` | `kgCO₂e / kWh` | Standard Peninsular Malaysia grid EF (MGTC LCC2030C) |
| **Diesel (Genset & Vehicle)** | `2.74` | `kgCO₂e / L` | Verified on Alor Janggus, Serdang, Taman Intan, Tunjang, Teloi Timur, Kulim, Naka |
| **Petrol (Vehicle)** | `1.92` | `kgCO₂e / L` | **Flag:** Lower than standard RON95 IPCC/MGTC factor (`~2.31 kgCO₂e/L`); verify form formula |
| **Water Supply** | `0.419` | `kgCO₂e / m³` | Verified on Kulim, Tunjang, Kupang, Serdang, Naka, Taman Intan, Ayer Hangat |
| **Net Waste (`Sisa - Kitar`)** | `0.58656` | `kgCO₂e / kg` | Verified on Teloi Timur (`485 kg`, `43 kg`), Tunjang, and Naka (`197 kg` recycling = `-115.55 kgCO₂e`) |
| **Forest (`h_hutan`)** | `-14.28` *(bug)* / **`-14,280`** *(fix)* | `kgCO₂e / ha` | **1,000× unit mismatch** (derived from Tunjang `0.4 ha` & Naka `1.8 ha`) |
| **Landscape (`h_land`)** | `-2.62` *(bug)* / **`-2,620`** *(fix)* | `kgCO₂e / ha` | **1,000× unit mismatch** (derived from Tunjang `0.42 ha` & Naka `0.33 ha`) |
| **Trees (`h_pokok`)** | `-0.04` *(bug)* / **`-40`** *(fix)* | `kgCO₂e / tree` | **1,000× unit mismatch** (verified on Kulim `52`, Kupang `25→12`, Ayer Hangat `15`, Serdang `10`, Taman Intan `12→8`) |

*Note.* Reconstructing every non-shifted CSV row from activity inputs reproduces `final_base_total` and `final_curr_total` within `±0.12 kgCO₂e` (`≤ 0.02 kgCO₂e` on 9 of 10 clinics). EF = emission factor; MGTC = Malaysian Green Technology and Climate Change Corporation.

### Mathematical Proof of the 1,000× Greenery Bug (KK Naka & KK Tunjang)
- **KK Naka** reported `1.8 ha` forest, `0.33 ha` landscape, and `300` trees.
  - Form calculation: `-(1.8 × 14.28 + 0.33 × 2.62 + 300 × 0.04) = -38.57 kgCO₂e` (neglected `-0.06%` of total).
  - Corrected (`kgCO₂e`): `-(1.8 × 14,280 + 0.33 × 2,620 + 300 × 40) = -38,568.6 kgCO₂e` (**-38.57 tCO₂e/yr**), cutting KK Naka's 2026 net footprint by **69.8%** (from `55,225.80` to `16,695.8 kgCO₂e`).
- **KK Tunjang** reported `0.4 ha` forest, `0.42 ha` landscape, and `11` trees (2012) → `55` trees (2026).
  - Form calculation: `-7.25 kgCO₂e` (2012) and `-9.01 kgCO₂e` (2026).
  - Corrected (`kgCO₂e`): **`-7,252.4 kgCO₂e`** (2012) and **`-9,012.4 kgCO₂e`** (2026).

**Figure 3**

*Effect of Correcting the 1,000-Fold Greenery Sequestration Unit Discrepancy on Net 2026 Emissions*

![Figure 3](./figures/fig3_greenery_unit_bug_impact.png)

*Note.* Panel A compares form-reported versus greenery-corrected 2026 net emissions across all seven clinics that reported trees or vegetated land. Panel B contrasts the `-0.05 tCO₂e` credited by the form against the `-51.46 tCO₂e` true sequestration using Malaysian Green Technology and Climate Change Corporation (MGTC) kilogram-scale factors.

### CSV Column Shift on Row 9 (KK Alor Janggus)
Row 9 (`25/11/2026 17:05:44`) contains **129 comma-separated fields** instead of the 128 header columns because an extra `0` precedes `final_base_total`:
- `col[125] (final_base_total)` reads `0` instead of **`71,792.68`**
- `col[126] (final_curr_total)` reads `71,792.68` instead of **`48,679.63`**
- `col[127] (final_variance)` reads `48,679.63` instead of **`-32.2% (Menurun)`**
- `col[128] (extra)` holds `-32.2% (Menurun)`

---

## 3. Individual Clinic Profiles (10 Deduplicated Facilities)

**Figure 4**

*Monthly Electricity Consumption Profiles (January–December) Across All 10 Kedah Health Clinics*

![Figure 4](./figures/fig4_monthly_load_profiles.png)

*Note.* Dashed gray lines represent the 12-month baseline year; solid blue lines show reported 2026 consumption; shaded red bands indicate unreported 2026 months (`0 kWh`). Panels are ordered descending by matched-month percentage change. ᵃKK Teloi Timur's 2026 series (`27.7–54.7` kWh/month) reflects a 100-fold unit/decimal error.

### 3.1 KK Ayer Hangat (Langkawi) — #1 Largest Emitter
- **Latest Row:** R14 (`9/12/2026 17:52:05`, superseded R05 `25/11/2026`) | **Baseline:** 2025 → 2026 | **PBT:** Blank
- **Emissions (kgCO₂e):** Reported `290,800.78 → 249,507.42` (`-14.2%`) | Greenery-Corrected `290,201.4 → 248,908.0` (`-600.0` sink for 15 trees)
- **Matched-Month Analysis:** Electricity (9m, Jan–Sep) surged **+19.2%** (`298,242 → 355,389 kWh`), putting 2026 on a **473,852 kWh/yr** run-rate (`328.9 tCO₂e/yr` from electricity alone).
- **Revision & Anomalies:** R05 (`25/11`) had `1,282.69 L` in genset diesel with zero water/mobility/trees; R14 (`9/12`) removed genset diesel, added `5,411.09 L` 2025 petrol (leaving 2026 petrol `0`), and added `6,845 m³` 2026 water (leaving 2025 water `0`).
- **LCC 2030 Actions:** Prioritize solar PV / HVAC chiller audit (accounts for **18.8%** of total cohort baseline), submit 2025 SADA water bills and 2026 vehicle petrol logs, and remove duplicate R05.

### 3.2 KK Pendang (Pendang) — #2 Largest Emitter
- **Latest Row:** R08 (`25/11/2026 16:43:34`, 1 submission) | **Baseline:** 2025 → 2026 | **PBT:** Blank
- **Emissions (kgCO₂e):** Reported `264,138.88 → 235,333.14` (`-10.9%`) | Greenery `0`
- **Matched-Month Analysis:** Electricity (10m, Jan–Oct) rose **+8.6%** (`304,818 → 330,907 kWh`; annualized run-rate `397,088 kWh/yr`), driven by sharp spikes in Sep (`39,188 kWh`) and Oct (`37,638 kWh`).
- **Anomalies:** Water, waste, recycling, greenery, and PBT are **100% blank/zero**. 2026 petrol (`2,960.25 L`) is less than half of 2025 (`6,081.02 L`).
- **LCC 2030 Actions:** Audit Sep–Oct 2026 HVAC/equipment loads; obtain SADA water bills, waste records, tree inventory, and Majlis Daerah Pendang PBT entry.

### 3.3 KK Kulim (Kulim)
- **Latest Row:** R03 (`25/11/2026 15:27:48`, 1 submission) | **Baseline:** 2025 → 2026 | **PBT:** Majlis Perbandaran Kulim
- **Emissions (kgCO₂e):** Reported `258,505.58 → 222,268.52` (`-14.0%`) | Greenery-Corrected `256,427.7 → 220,190.6` (`-2,080.0` sink for 52 trees)
- **Matched-Month Analysis:** Electricity (10m) rose **+5.6%** (`289,206 → 305,545 kWh`; May peak `35,412 kWh`, Oct `20,310 kWh` appears partial). Water (11m) surged **+42.3%** (`11,214 → 15,959 m³`).
- **Anomalies:** Waste & recycling `0`; 2026 vehicle diesel `0` (vs. `951.24 L` in 2025).
- **LCC 2030 Actions:** Inspect plumbing/underground pipes for the `+42.3%` water jump; audit cooling schedules; complete Nov–Dec electricity, Dec water, 2026 diesel, and waste logs.

### 3.4 KK Serdang (Bandar Baharu)
- **Latest Row:** R12 (`9/12/2026 16:56:48`, superseded R01 `21/7` & R07 `25/11`) | **Baseline:** 2025 → 2026 | **PBT:** Blank on R12 (was *Majlis Daerah Bandar Baharu* on R01)
- **Emissions (kgCO₂e):** Reported `180,598.61 → 128,723.20` (`-28.7%`) | Greenery-Corrected `180,199.0 → 128,323.6` (`-400.0` sink for 10 trees)
- **Matched-Month Analysis:** Electricity (9m) increased **+9.7%** (`149,869 → 164,435 kWh`, Apr peak `21,663 kWh`). Water (10m) is flat at **-0.3%** (`1,212 → 1,208 m³`).
- **Revision & Anomalies:** Across 3 revisions, 2025 electricity jumped from `112,227` (R01) to `200,059 kWh` (R07/R12), and 2025 diesel shifted from `4,600.77 L` (genset/mobility) to `12,872.03 L` (mobility, R12) — `3.1×` higher than 2026 diesel (`4,135.63 L`). Waste is `0`.
- **LCC 2030 Actions:** Remove R01 & R07 duplicates, verify the 2025 diesel jump (`12,872 L`), restore PBT name, and complete Oct–Dec electricity & waste data.

### 3.5 KK Kupang (Baling) — Highest Electricity & Water Growth
- **Latest Row:** R13 (`9/12/2026 17:38:40`, superseded R04 `25/11`) | **Baseline:** 2025 → 2026 | **PBT:** Blank
- **Emissions (kgCO₂e):** Reported `168,191.39 → 156,570.92` (`-6.9%`) | Greenery-Corrected `167,192.4 → 156,091.4` (`-1,000.0 → -480.0` sink as trees dropped `25 → 12`)
- **Matched-Month Analysis:** Highest electricity growth in the cohort at **+19.6%** (9m: `174,569.4 → 208,700 kWh`; May peaked at `28,563 kWh`, `+41.6%` YoY). Water (10m) jumped **+148.6%** (`3,740 → 9,297 m³`), with suspiciously identical **`1,496 m³`** readings in Feb, Mar, and Apr 2026.
- **Revision & Anomalies:** R04 (`25/11`) had `7,681.17 L` genset diesel; R13 (`9/12`) removed genset diesel and added water, ~`4,000 L` petrol, and trees. Waste is `0`.
- **LCC 2030 Actions:** Check Jan–Apr 2026 SADA bills (`~1,500 m³/mo` vs `~330 m³/mo` in 2025) for leaks or flat estimates; audit May–Sep electricity surge; remove R04 duplicate.

### 3.6 KK Tunjang (Kubang Pasu) — 2012 Baseline & Most Complete Scope Coverage
- **Latest Row:** R02 (`5/8/2026 15:20:08`, 1 submission) | **Baseline:** **2012** → 2026 | **PBT:** Majlis Bandaraya Kubang Pasu
- **Emissions (kgCO₂e):** Reported `181,408.29 → 82,599.42` (`54.50%`, missing minus sign) | Greenery-Corrected `174,163.1 → 73,596.0` (`-7,252.4 → -9,012.4` sink)
- **Matched-Month Analysis:** Genuine reduction across **6m (Jan–Jun)**: electricity **-11.1%** (`122,264.1 → 108,751.0 kWh`), water **-68.8%** (`7,595.5 → 2,370.4 m³`), and net waste **-14.0%** (`4,100 → 3,520 kg`).
- **Anomalies:** Uses a **2012 baseline** (14 years old); only 6 months reported for 2026; Apr–May 2026 water drops abruptly to `40 m³` before jumping to `1,347.4 m³` in Jun.
- **LCC 2030 Actions:** Confirm whether 2012 baseline is approved by JKN Kedah; update Jul–Dec 2026 utility and waste bills; verify Apr–Jun water meters.

### 3.7 KK Alor Janggus (Kota Setar) — Shifted CSV Row
- **Latest Row:** R09 (`25/11/2026 17:05:44`, 1 submission) | **Baseline:** 2025 → 2026 | **PBT:** Blank
- **Emissions (kgCO₂e):** Corrected alignment `71,792.68 → 48,679.63` (`-32.2%`) | Greenery `0`
- **Matched-Month Analysis:** Electricity (10m) is nearly flat at **-1.2%** (`70,996.0 → 70,143.6 kWh`).
- **Anomalies:** **129-column CSV shift** breaks automated totals; 2025 genset diesel is **`4,710.25 L`** (`12,906.1 kgCO₂e`, 18% of baseline) vs `0` in 2026 (likely vehicle diesel misclassified into genset); water, waste, mobility, greenery, and PBT are all `0`/blank.
- **LCC 2030 Actions:** Fix row 9 extra `0` column in the Google Sheet; reclassify `4,710.25 L` diesel if it was vehicle fuel and add 2026 fuel, water, waste, and Nov–Dec electricity.

### 3.8 KK Naka (Padang Terap) — Largest Greenery Sink Victim
- **Latest Row:** R11 (`26/11/2026 13:13:28`, 1 submission) | **Baseline:** 2025 → 2026 | **PBT:** Majlis Daerah Padang Terap
- **Emissions (kgCO₂e):** Reported `63,815.42 → 55,225.80` (`-13.5%`) | **Greenery-Corrected `25,285.4 → 16,695.8`** (`-38,568.6` sink!)
- **Matched-Month Analysis:** Electricity (9m) increased **+9.0%** (`60,296.6 → 65,696.0 kWh`), while water (9m) dropped **-19.3%** (`1,299.2 → 1,048.2 m³`).
- **Anomalies:** Under-credited by **38.53 tCO₂e/yr** due to the form's 1,000× greenery bug (`1.8 ha` forest + `0.33 ha` landscape + `300` trees). Also logged `197 kg` recycling in Dec 2026 with `0 kg` solid waste, creating `-115.55 kgCO₂e` negative waste.
- **LCC 2030 Actions:** Escalate greenery bug to KKM SKPPI admin; enter monthly solid waste alongside recycling; complete Oct–Dec 2026 utility data.

### 3.9 KK Taman Intan (Kuala Muda)
- **Latest Row:** R15 (`9/12/2026 18:10:50`, superseded R06 `25/11`) | **Baseline:** 2025 → 2026 | **PBT:** Majlis Perbandaran Sungai Petani
- **Emissions (kgCO₂e):** Reported `27,844.79 → 18,751.42` (`-32.7%`) | Greenery-Corrected `27,365.3 → 18,431.7` (`-480.0 → -320.0` sink as trees dropped `12 → 8`)
- **Matched-Month Analysis:** Electricity (10m) is flat at **+0.1%** (`10,987.0 → 11,002.3 kWh`), though Aug 2026 drops 10× to `126.21 kWh`. Water (8m excluding missing Mar & Oct–Dec) rose **+8.7%** (`9,565 → 10,393 m³`).
- **Revision & Anomalies:** R06 (`25/11`) double-counted diesel (`5,218.65 L` & `4,722.88 L`) in **both** genset and vehicle mobility; R15 (`9/12`) fixed that bug and separated petrol/diesel. Electricity (~`1,100 kWh/mo`) is unusually low compared to water (`~1,200 m³/mo`)—verify if all TNB meters or kWh vs. RM were entered.
- **LCC 2030 Actions:** Verify Aug 2026 `126.21 kWh` and meter coverage; fill Mar and Oct–Dec 2026 water; add waste logs; remove duplicate R06.

### 3.10 KK Teloi Timur (Sik) — 100× Electricity Unit Error
- **Latest Row:** R10 (`25/11/2026 21:50:42`, 1 submission) | **Baseline:** **2024** → 2026 | **PBT:** Majlis Daerah Sik
- **Emissions (kgCO₂e):** Reported `41,799.47 → 9,951.51` (`-76.2%`) | Greenery `0`
- **Matched-Month Analysis:** Electricity (11m) falsely drops **-99.0%** (`42,953.0 → 434.2 kWh`) because 2026 monthly figures (`31.27` to `54.67`) are **100× smaller** than 2024 (`3,060–4,529 kWh/mo`). Water (11m) rose **+3.7%** (`8,106 → 8,409 m³`), and net waste fell **-7.0%** (`442 → 412 kg`).
- **Anomalies:** If 2026 electricity entries were accidentally divided by 100 (or mis-scaled), actual 11m consumption is ~`43,420 kWh` (**+1.1%** vs. 2024), making true 2026 emissions ~`39,783 kgCO₂e` (`-4.8%` partial-year, not `-76.2%`).
- **LCC 2030 Actions:** Immediately re-verify and re-enter Jan–Nov 2026 TNB kWh readings; add Dec 2024 & Dec 2026 waste and clinic tree/greenery counts.

---

## 4. Missing Data Matrix & Clinic-by-Clinic Follow-Up Checklist

**Figure 5**

*Facility Data Completeness Scores and Month-by-Month 2026 Utility Reporting Gaps*

![Figure 5](./figures/fig5_missing_data_matrix.png)

*Note.* Panel A scores each facility across 55 required reporting items (12 months of 2026 electricity, 12 months of 2025 water, 12 months of 2026 water, 12 months of 2026 solid waste, two mobility periods, greenery, and four metadata fields: `pbt`, `no_lcc`, `pop_asas`, `pop_semasa`). Panel B displays monthly reporting completeness for 2026 electricity (`27/120` missing) and water (`44/120` missing). ᵃKK Teloi Timur's score (`87%`) counts populated entries before correcting its 100-fold 2026 electricity error.

### 4.1 Domain-Level Missing Data Summary (10 Clinics)

**Table 3**

*Summary of Missing Reporting Domains and Mandatory Metadata Across 10 Clinics*

| Reporting Domain / Field | Missing Rate | Exact Clinics Affected |
|---|---:|---|
| **`no_lcc` (LCC Registration No.)** | **10 / 10 (100%)** | All 10 clinics |
| **`pop_asas` & `pop_semasa` (Population)** | **10 / 10 (100%)** | All 10 clinics |
| **`pbt` (Local Authority)** | **5 / 10 (50%)** | KK Pendang, KK Alor Janggus, KK Serdang *(dropped in 9/12)*, KK Kupang, KK Ayer Hangat |
| **2026 Electricity (`currE`)** | **27 / 120 clinic-months (22.5%)** | Tunjang (`Jul–Dis`), Ayer Hangat/Kupang/Serdang/Naka (`Okt–Dis`), Kulim/Pendang/Alor Janggus/Taman Intan (`Nov–Dis`), Teloi Timur (`Dis` + 100× unit error) |
| **Water (`baseW`, `currW`)** | **3 / 10 missing full/baseline**; **44 / 120** 2026m missing | Both years `0`: KK Pendang, KK Alor Janggus; 2025 `0`: KK Ayer Hangat; 2026 partial gaps: Tunjang (`Jul–Dis`), Taman Intan (**mid-year `Mac`** + `Okt–Dis`), Naka (`Okt–Dis`), Serdang & Kupang (`Nov–Dis`), Kulim & Teloi Timur (`Dis`) |
| **Solid Waste & Recycling (`sisa`, `kitar`)** | **8 / 10 missing solid waste** | 7 clinics `0` both years (Kulim, Pendang, Alor Janggus, Serdang, Kupang, Ayer Hangat, Taman Intan); KK Naka (`0` waste, `197 kg` Dec 2026 recycling only); partial: Tunjang (`Jul–Dis`), Teloi Timur (`Dis` 2024 & 2026) |
| **Vehicle Mobility (`baseM`, `currM`)** | **2 / 10 missing 2026 mobility** | KK Alor Janggus (`0` both years; 2025 diesel in genset), KK Ayer Hangat (`2026 petrol=0` vs `5,411 L` in 2025); KK Kulim (`2026 diesel=0` vs `951 L` in 2025) |
| **Greenery (`h_hutan`, `h_land`, `h_pokok`)** | **3 / 10 report `0`** | KK Pendang, KK Alor Janggus, KK Teloi Timur |

*Note.* `no_lcc` = Low Carbon City registration identifier; `pop_asas` / `pop_semasa` = baseline and current facility population; `pbt` = *Pihak Berkuasa Tempatan* (local authority).

### 4.2 Clinic-by-Clinic Missing Data Follow-Up Table

**Table 4**

*Facility-Level Missing Data Follow-Up Checklist Ranked by Completeness Score*

| Clinic (District) | Completeness (`55` items) | Priority | Missing 2026 Electricity | Missing Water (`2025` / `2026`) | Missing Scopes & Metadata |
|---|---:|---|---|---|---|
| **KK Alor Janggus** (Kota Setar) | **20%** (`11/55`) | **HIGH** | `Nov–Dis` (2m) | `25: All 12m` / `26: All 12m` | Waste, Mobility (2026), Greenery; `no_lcc`, `pop`, `pbt` + CSV Row Shift |
| **KK Pendang** (Pendang) | **22%** (`12/55`) | **HIGH** | `Nov–Dis` (2m) | `25: All 12m` / `26: All 12m` | Waste, Greenery; `no_lcc`, `pop`, `pbt` |
| **KK Ayer Hangat** (Langkawi) | **40%** (`22/55`) | **HIGH** | `Okt–Dis` (3m) | `25: All 12m` / `26: Dis` (1m) | Waste, 2026 Mobility Petrol; `no_lcc`, `pop`, `pbt` |
| **KK Tunjang** (Kubang Pasu) | **62%** (`34/55`) | **MEDIUM** | `Jul–Dis` (6m) | `25: None` / `26: Jul–Dis` (6m) | `Jul–Dis` 2026 Waste; `no_lcc`, `pop` (2012 base) |
| **KK Naka** (Padang Terap) | **62%** (`34/55`) | **MEDIUM** | `Okt–Dis` (3m) | `25: None` / `26: Okt–Dis` (3m) | Solid Waste (`0`, Dec recycle only); `no_lcc`, `pop` |
| **KK Serdang** (Bandar Baharu) | **62%** (`34/55`) | **MEDIUM** | `Okt–Dis` (3m) | `25: None` / `26: Nov–Dis` (2m) | Waste; `no_lcc`, `pop`, `pbt` |
| **KK Kupang** (Baling) | **62%** (`34/55`) | **MEDIUM** | `Okt–Dis` (3m) | `25: None` / `26: Nov–Dis` (2m) | Waste; `no_lcc`, `pop`, `pbt` |
| **KK Taman Intan** (Kuala Muda) | **62%** (`34/55`) | **MEDIUM** | `Nov–Dis` (2m) | `25: None` / `26: Mac, Okt–Dis` (4m) | Waste; `no_lcc`, `pop` |
| **KK Kulim** (Kulim) | **67%** (`37/55`) | **LOW** | `Nov–Dis` (2m) | `25: None` / `26: Dis` (1m) | Waste, 2026 Diesel; `no_lcc`, `pop` |
| **KK Teloi Timur** (Sik) | **87%** (`48/55`) | **HIGH** *(Error)* | `Dis` (1m) + **100× Err** | `25: None` / `26: Dis` (1m) | Greenery, `Dis` Waste (2024 & 2026); `no_lcc`, `pop` |

*Note.* Priority is rated **HIGH** for clinics with `< 50%` completeness or critical structural/unit errors (`KK Alor Janggus` 129-column CSV shift; `KK Teloi Timur` 100× electricity error).

---

## 5. Prioritized Pre-Submission Remediation Checklist

1. **Fix Form Calculation Bugs (SKPPI Admin):** Multiply `h_hutan`, `h_land`, and `h_pokok` sequestration factors by `1,000` inside Borang LCC 2030 (`-14,280`, `-2,620`, `-40 kgCO₂e`), confirm petrol EF (`1.92` vs. `2.31 kgCO₂e/L`), and block partial-year comparisons unless pro-rated to matched months.
2. **Clean the Google Sheet Database:** Delete/archive the 5 superseded rows (R01, R04, R05, R06, R07) and remove the extra `0` column in R09 (KK Alor Janggus).
3. **Correct Critical Clinic Entries:** Fix KK Teloi Timur's 100× 2026 electricity entries, verify KK Kupang's flat `1,496 m³` water readings & KK Taman Intan's `126.21 kWh` Aug dip, and confirm KK Serdang's `12,872 L` 2025 diesel.
4. **Close Data & Metadata Gaps:** Populate `no_lcc`, `pop_asas`, `pop_semasa`, missing `pbt` fields (5 clinics), missing water bills (Pendang, Alor Janggus, Ayer Hangat 2025), and solid waste logs (8 clinics).
