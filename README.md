# 2E-S-MC-LRP-EV: Two-Echelon Stochastic Location-Routing with Fleet Electrification

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Optimization](https://img.shields.io/badge/solver-Gurobi%2011%2B%20%2F%2013.0-orange.svg)](https://www.gurobi.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Journal: TR-D](https://img.shields.io/badge/Journal-Transportation%20Research%20Part%20D-green.svg)](https://www.sciencedirect.com/journal/transportation-research-part-d-transport-and-environment)

Official repository for the research paper:  
**"A Two-Echelon Stochastic Location-Routing Problem with Fleet Electrification for Sustainable and Equitable Waste Management"**  
*David Gabriel de Barros Franco*  
Submitted to *Transportation Research Part D: Transport and Environment* (Special Issue: *Electrifying heavy-duty trucks and buses*).

---

## 📌 Overview

This repository provides an end-to-end, data-driven Operations Research (OR) framework for solving the **Two-Echelon Stochastic Multi-Commodity Location-Routing Problem with Electric Vehicles and Synchronization (2E-S-MC-LRP-EV)** (formulated as a two-stage stochastic program, **Version 35.0**).

The framework redesigns municipal solid waste (MSW) reverse logistics networks by coupling:
- **First Echelon (E1):** Capillary collection across residential corridors using light-duty electric vehicles (EVs, `1.2 t` payload, `35 kWh` LFP battery).
- **Intermediate Decoupling Layer:** Dual-chamber semi-underground smart bins (`4.0 t` reference capacity) acting as physical and temporal consolidation buffers.
- **Second Echelon (E2):** Consolidated multi-sector arterial tours connecting smart bins to the municipal transfer station/landfill via heavy-duty electric compactor trucks (e-HDVs, `15.0 t` payload, `330 kWh` LFP battery).

The pipeline is benchmarked symmetrically against five ablation configurations across **37 real-world municipal street networks** in the State of Tocantins, Brazil.

---

## ✨ Key Methodological Features (V35.0)

1. **Spatial Data Mining & Dry-Recyclables Disaggregation:** Extracts directed urban road networks via OSMnx (`2.2.0`) and building footprints via Overture Maps (with OSM fallback), applying piecewise mass-preserving dasymetric disaggregation (`A_thr = 300 m²`, cap `3,000 m²`, exponent `0.85`), Moran's *I* spatial autocorrelation checks, and dry-only gravimetric sorting (`paper, plastic, glass, metal`).
2. **Dual-Risk Stochastic Demand:** Projects 10-year waste dynamics using a 10,000-path Geometric Brownian Motion (GBM) Monte Carlo simulation, pairing expected demand with the average inter-collection interval (`Nom`, `7/3` days, `π = 0.80`) and 95th-percentile demand with the 3-day weekend interval (`Peak`, `π = 0.20`).
3. **Topology-Aware Capacitated Arc-Districting:** Partitions the street-adjacency *line-graph* using a NumPy-accelerated best-first priority-queue region-growing algorithm (`φ = 0.95`, `ΔK_max = 100`) with *k*-d tree repair, preventing street bisection across macro-sectors.
4. **ALNS Warm-Start & Exact Branch-and-Cut (GSEC):** Seeds sector-level two-stage stochastic MILPs (retaining E1 trip multiplicity `Q^E1 = 1,200 kg`, unified service times, and smart-bin fixed costs) with a Peak-feasible Adaptive Large Neighborhood Search (ALNS) metaheuristic, solved via Gurobi with dynamically injected globally valid **Generalized Subtour Elimination Constraints (GSECs)**.
5. **Progressive Payload Physics, PTO & Charging Audit:** Recomputes arc-by-arc payload-dependent energy/fuel consumption across 1E, intra-sector E2, and consolidated multi-sector E2 gateway tours (including loaded landfill return legs and hydraulic compaction PTO), with symmetric urban friction (`ρ = 1.10`) and explicit state-of-charge (SoC, `80%` usable window) and 15-hour overnight charging feasibility checks (`7.4 kW AC` / `150 kW DC`).
6. **Cradle-to-Grave Life-Cycle GHG & Debt-Financed DCF:** Combines Well-to-Wheel (WTW) operational emissions with amortized embodied emissions (vehicle gliders, LFP batteries, smart bins, and chargers). Financial appraisals use cohort-level 10-year debt-financed installments (PMT; `6% p.a.` BNDES Fundo Clima vs. `12% p.a.` commercial), stop-and-go maintenance costs with diesel aging, MOVER tax credits (`15%`), IPVA exemptions, and an SBCE-inspired carbon market (`R$ 100 → 400/tCO₂e`, `8% p.a.` cap tightening, symmetric CBE credits).
7. **Exact EVPI/VSS & Automatic Pareto Knee Selection:** Computes exact deterministic Wait-and-See EVPI and VSS alongside a hybrid weighted (`β`) + adaptive `ε`-constraint Pareto frontier (`MIPGap = 1e-4`), automatically selecting the deployed solution as the minimum normalized Euclidean distance to the utopia point in `(Δ_max, Cost)` space.
8. **Symmetric 6-Scenario Ablation & Sensitivity Suite:** Evaluates `1E-Diesel`, `1E-EV`, `2E-Diesel`, `2E-EV NS/NR`, `2E-EV NS/R`, and `2E-EV Full`, complemented by S1 (grid CO₂ parity), S2 (recycling diversion rate), S3 (diesel vs. electricity heatmap), and S4 (one-way tornado diagram).
9. **High-Performance Implementation:** Uses batched C-level `scipy.sparse.csgraph.dijkstra` on CSR matrices, vectorized asymmetric Clarke–Wright savings, shallow-copy ALNS operators, a single reusable Gurobi environment with `model.dispose()`, subsampled KDE heatmaps, and `LineCollection` rendering.

---

## ⚙️ Requirements & Installation

### Prerequisites
- **Python:** `3.10+`
- **Optimization Solver:** [Gurobi Optimizer](https://www.gurobi.com/) (`11.0+`; manuscript results generated with `13.0`). A valid Academic, WLS, or Commercial license is required.

### 1. Clone the repository
```bash
git clone https://github.com/davidgbf/2E-EV.git
cd 2E-EV
```

### 2. Create a virtual environment
```bash
# Using conda (recommended for geospatial packages)
conda create -n lrp_ev python=3.12 -y
conda activate lrp_ev

# Or using venv
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows
```

### 3. Install dependencies
```bash
pip install --upgrade pip
pip install osmnx geopandas networkx overturemaps contextily gurobipy \
            numpy pandas scipy scikit-learn matplotlib openpyxl shapely pyproj
```
> **Note on Geospatial Dependencies:** On Windows, installing geospatial libraries via `conda install -c conda-forge osmnx contextily overturemaps` avoids native `GDAL`/`pyproj` compilation issues.

### 4. Configure Gurobi License (Environment Variables — No Hardcoded Secrets)
If using a Gurobi **WLS** license, set your own credentials as environment variables (the code automatically falls back to a standard local license if unset):
```bash
# Linux/macOS
export GRB_WLSACCESSID="your-access-id"
export GRB_WLSSECRET="your-secret"
export GRB_LICENSEID="your-license-id"

# Windows (PowerShell)
$env:GRB_WLSACCESSID="your-access-id"
$env:GRB_WLSSECRET="your-secret"
$env:GRB_LICENSEID="your-license-id"
```

---

## 🚀 Usage

### 1. Single-Municipality Execution
Open **`Open_LRP_New_35_Tocantins.ipynb`** (or export it to `.py`), set the target municipality listed in `municipios_data.txt`:
```python
MUNICIPIO_TO = "Divinópolis do Tocantins"
```
and run all cells. Key experimental toggles are located in the global control header (`RUN_EXACT_2E_DIESEL_MILP`, `CONSOLIDATE_E2_SECTORS`, `RUN_REAL_EVPI_AND_VSS`, `RUN_REAL_PARETO`, `AUTO_SELECT_PARETO_KNEE`, `RUN_SENSITIVITY`, `FINANCE_CAPEX_WITH_LOAN`, `ALLOW_CARBON_CREDIT_SALE`).

The pipeline automatically handles:
- Offline cache discovery (Unicode NFC/NFD safe, compatible with accented and ASCII filenames) and multi-mirror Overpass API fallback with exponential backoff.
- Export of a **21-sheet audit workbook** (`LRP_V35_Results_<Municipality>.xlsx`) containing executive summaries, itemized daily/NPV costs, Cap-and-Trade/CBE balances, cradle-to-grave LCA, 25-year DCF curves, annual cash flows, fleet procurement schedules, route audits, territorial districts, smart-bin deployments, full + unique Pareto tables, S1–S4 sensitivities, demand projections, and parameter provenance.
- Generation of **6 high-resolution (300 DPI) single-city panels**.

### 2. Multi-City Aggregation, Statistical Tests & LaTeX Tables
After running the 37 municipalities from `municipios_data.txt`, execute:
```bash
python aggregate_37_cities_V35.py
```
This script produces:
- **`trd_outputs/Aggregated_37_Cities_V35.xlsx`** — master statewide audit workbook.
- **`trd_outputs/tables/`** — ready-to-compile LaTeX tables (`tab_1` through `tab_5` and sorted `tab_D1_full_computational_results.tex`).
- **`trd_outputs/figures/`** — 7 statewide aggregated 300-DPI figures.

---

## 📊 Summary of Benchmark Results (37 Municipalities, V35.0)

### 2E-EV Full vs. 1E-Diesel Baseline (Per-Municipality Normalized Metrics)

| Metric | Mean Change | Median Change | Wilcoxon *p*-value |
| :--- | :---: | :---: | :---: |
| **Operational WTW GHG (t CO₂e / t MSW)** | **−96.7%** | **−96.9%** | `1.455 × 10⁻¹¹` *** |
| **Cradle-to-Grave LCA GHG (t CO₂e / t MSW)** | **−59.6%** | **−63.6%** | `1.455 × 10⁻¹¹` *** |
| **10-Year NPV TCO (R$ / t MSW)** | **−33.3%** | **−38.8%** | `4.802 × 10⁻¹⁰` *** |
| **Cumulative 10-Year Revenue (R$ / t MSW)** | **+30.3%** | **+30.3%** | `1.455 × 10⁻¹¹` *** |
| **Total Daily Travel Distance (km / (t/day))** | **−47.4%** | **−52.3%** | `1.455 × 10⁻¹¹` *** |
| **Heavy-Duty Compactor Fleet `F^E2`** | **−67.2%** *(−72.7% total)* | **−75.0%** | `2.477 × 10⁻⁷` *** |
| **Total Fleet Unit Count (`F^E1 + F^E2`)** | **+34.2%** | **+25.0%** | `1.680 × 10⁻⁷` *** |

*Significance: `***` p < 0.001 (N = 37). Mean total CPU time: **4.93 s/city** (Palmas: **76.05 s**, K = 214 sectors, 575 bins, mean MILP gap 0.014%). Overnight charging feasible in **37/37** fleets. Mean real Pareto knee cost penalty: **0.54%** (`G* = 0.414`, `Δ_max = 2.65 km`). Statewide exact **EVPI = R$ 4,175/day** (~R$ 1.30M/yr) and **VSS = R$ 5,601/day** (~R$ 1.75M/yr).*

### Statewide Six-Scenario Ablation (FX = 5.50 BRL/USD)

| Scenario | Total `F^E1` | Total `F^E2` | Smart Bins | NPV TCO (M R$) | NPV Profit (M R$) | NPV Profit (M USD) | NPV > 0 | 10-Yr WTW (t CO₂e) | 10-Yr LCA (t CO₂e) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1E-Diesel** | 0 | 653 | 0 | 854.24 | −143.50 | −26.09 | 10/37 | 63,131.8 | 94,822.8 |
| **1E-EV** | 0 | 653 | 0 | 885.50 | −166.61 | −30.29 | 8/37 | 4,784.9 | 54,157.6 |
| **2E-Diesel** | 612 | 178 | 1,625 | 554.22 | +377.73 | +68.68 | 33/37 | 31,444.8 | 49,061.1 |
| **2E-EV NS/NR** | 612 | 178 | 1,625 | 651.93 | +67.31 | +12.24 | 13/37 | 2,309.9 | 24,758.2 |
| **2E-EV NS/R** | 612 | 178 | 1,625 | 651.93 | +284.09 | +51.65 | 23/37 | 2,309.9 | 24,758.2 |
| **2E-EV Full** | 612 | 178 | 1,625 | **502.76** | **+433.27** | **+78.78** | **34/37** | **2,309.9** | **24,758.2** |

---

## 📈 Analytical Output Panels

### Single-Municipality Panels (300 DPI)
1. **`Panel_1_Analytics_V35.png`:** 10-year Monte Carlo GBM demand projections and cradle-to-grave GHG decomposition.
2. **`Panel_2_Geospatial_V35.png`:** Building-level macro-zoning, street-anchored arc-districting, and KDE demand heatmap.
3. **`Panel_3_Topologies_V35.png`:** 1E baseline routes vs. consolidated 2E-EV tours and smart-bin allocations (`LineCollection`).
4. **`Panel_4_Ablation_LCA_V35.png`:** 6-scenario NPV economics, daily TCO breakdown (incl. maintenance & CBE credits), and Cap-and-Trade exposure.
5. **`Panel_5_Pareto_Payback_V35.png`:** Real hybrid `(Δ_max, Profit)` Pareto frontier with automatic utopia knee selection, RD sensitivity, and 25-year debt-financed DCF curves.
6. **`Panel_6_Sensitivity_V35.png`:** Grid carbon intensity parity (S1), diesel vs. electricity TCO heatmap (S3), and tornado sensitivity diagram (S4).

### Statewide Aggregated Figures (`trd_outputs/figures/`)
- `Agg_Cost_Components_V35.png` · `Agg_Violin_TCO_Rev_GHG_V35.png` · `Agg_Trajectories_NPV_V35.png` · `Agg_Profit_Distribution_V35.png` · `Agg_Scale_Effects_Fleet_V35.png` · `Agg_Equity_Pareto_V35.png` · `Agg_Sensitivity_Suite_V35.png`

---

## 📂 Repository Structure

```text
2E-EV/
├── Open_LRP_New_35_Tocantins.ipynb     # Main V35.0 single-municipality optimization pipeline
├── aggregate_37_cities_V35.py          # Multi-city aggregator, Wilcoxon tests, LaTeX & figures
├── municipios_data.txt                 # Empirical input dataset (37 municipalities, Tocantins)
├── trd_outputs/
│   ├── Aggregated_37_Cities_V35.xlsx   # Master statewide audit workbook
│   ├── tables/                         # Generated LaTeX tables (tab_1..tab_5, tab_D1)
│   └── figures/                        # Generated 300-DPI aggregated panels
├── LICENSE
└── README.md
```

---

## 🤝 Acknowledgments

This research was supported by the **National Council for Scientific and Technological Development (CNPq)**, Brazil — Grant numbers: `409750/2024-7` and `200286/2026-9`.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
