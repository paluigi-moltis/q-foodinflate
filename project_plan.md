# Q-FoodInflatE — Tentative Project Plan

**Project Title:** Q-FoodInflatE: Quantum Reservoir Computing for Food Inflation Forecasting in Italy
**Status:** Exploratory / Pre-implementation
**Date:** 2026-07-10

---

## 1. Project Summary

The project applies Quantum Reservoir Computing (QRC) to forecast Italian food inflation at the granular COICOP-5 level (ECOICOPv2), augmented by high-frequency climate and macro-commodity covariates. The core innovation is replacing the classical reservoir in the Decomposed Reservoir Computing (D-RC) framework of Domingo et al. (2023) with a quantum reservoir, benchmarking QRC against its classical counterpart on real economic time series.

**Inspiration paper:** Domingo, L., Grande, M., Borondo, F., & Borondo, J. (2023). *Anticipating food price crises by reservoir computing*. Chaos, Solitons & Fractals, 174, 113854.

**Key connection:** L. Domingo (first author of the inspiration paper) also authored *Optimal quantum reservoir computing for the NISQ era* (2022). The same research group possesses both the domain expertise (RC for food prices) and quantum methodology (QRC optimization).

---

## 2. Revised Scope (Post-Scoping Discussions)

### What was dropped
- **QAOA reconciliation** — dropped due to scalability limitations (Müller et al. 2025) and the existence of a provably optimal classical alternative (MinT, Wickramasuriya et al. 2018)
- **BMTI wholesale price data** — not available
- **Quantum hardware execution** — simulation only

### What was confirmed
- **COICOP-5 data exists:** Eurostat publishes monthly HICP at ECOICOPv2 level 4 (also called COICOP-5) via SDMX. **58 of 61** food codes have monthly data for Italy (Dec 2009 – Dec 2025, ~193 observations, index 2015=100). Three codes unavailable: CP01155, CP01162, CP01176.
- **Data access:** Use `sdmx1` Python library (NOT pandasdmx — unmaintained). Dataset: `prc_hicp_midx`, key format: `freq.unit.coicop.geo` (e.g., `M.I15.CP01111.IT`).
- **Climate data:** ERA5-Land for Italy + other relevant import partner countries. Crop-weighted spatial aggregation using CORINE Land Cover.
- **Reconciliation:** Classical MinT as fallback (standard post-processing, not a research contribution).
- **Benchmarks:** Full suite — AR(1)/random walk, DLinear, classical ESN (S-RC), classical D-RC (STL + ensemble ESN), SARIMA, LSTM.

---

## 3. Confirmed COICOP-5 Data Inventory

**Source:** Eurostat `prc_hicp_midx`, freq=M, unit=I15 (Index 2015=100), geo=IT
**Coverage:** Dec 2009 – Dec 2025 (~193 monthly observations per series)
**Total available:** 58 series across 10 COICOP-4 groups

| COICOP-4 Group | Series Count | Examples |
|----------------|-------------|----------|
| CP0111 (Bread & cereals) | 8 | Rice, Flours, Bread, Pasta, Pizza |
| CP0112 (Meat) | 8 | Beef, Pork, Poultry, Lamb, Offal, Smoked meat |
| CP0113 (Fish & seafood) | 6 | Fresh fish, Frozen fish, Seafood, Processed fish |
| CP0114 (Milk, cheese & eggs) | 7 | Whole milk, Low-fat milk, Yoghurt, Cheese, Eggs |
| CP0115 (Oils & fats) | 4 | Butter, Margarine, Olive oil, Other oils |
| CP0116 (Fruit) | 3 | Fresh fruit, Dried fruit, Preserved fruit |
| CP0117 (Vegetables) | 5 | Fresh veg, Frozen veg, Dried veg, Potatoes, Crisps |
| CP0118 (Sugar & confectionery) | 6 | Sugar, Jam, Chocolate, Confectionery, Ice cream |
| CP0119 (Other food) | 5 | Sauces, Spices, Baby food, Ready meals |
| CP0121 (Coffee, tea & cocoa) | 3 | Coffee, Tea, Cocoa |
| CP0122 (Non-alcoholic beverages) | 3 | Mineral water, Soft drinks, Juices |

**Unavailable:** CP01155 (Other edible animal fats), CP01162 (Frozen fruit), CP01176 (Other tubers)

---

## 4. Implementation Roadmap

### Phase 1: Data Gathering, Alignment & CWAI Engineering (Months 1–2)

**Objectives:**
- Extract all 58 COICOP-5 HICP series for Italy via `sdmx1`
- Download and process ERA5-Land weather data for Italy + import partners
- Compute crop-weighted spatial aggregates using CORINE Land Cover
- Construct the Catastrophic Weather Anomaly Index (CWAI)
- Assemble macro-commodity trackers (FAO Food Price Index, World Bank Pink Sheet)

**Data sources:**

| Source | Variables | Access Method |
|--------|-----------|---------------|
| Eurostat HICP | Monthly indices, COICOP-5, 58 series | `sdmx1` → `prc_hicp_midx`, key=`M.I15.{coicop}.IT` |
| ERA5-Land | Soil moisture, temperature, precipitation (daily, 0.1°) | Copernicus CDS API (`cdsapi`) |
| CORINE Land Cover | Agricultural land use classes | Copernicus Land Monitoring Service |
| EM-DAT / ESWD | Catastrophic weather events | EM-DAT API / ESWD web interface |
| FAO Food Price Index | Global food commodity prices | FAOSTAT API |
| World Bank Pink Sheet | Fertilizer, crude oil, natural gas indices | World Bank Commodity Price Data |

**Import partner countries (to be finalized):**

| Partner | Key Food Imports to Italy | Rationale |
|---------|--------------------------|-----------|
| Spain | Fresh fruit, vegetables (tomatoes, citrus) | Largest fresh produce exporter to Italy |
| France | Dairy, wheat, wine | Major grain and dairy supplier |
| Netherlands | Potatoes, onions, dairy re-exports | Key trade hub |
| (Others TBD) | | |

**CWAI design (tentative):**
- Composite of standardized anomalies: soil moisture, surface temperature, precipitation
- 2.5σ threshold for "extreme event" flagging
- Weighting scheme: TBD (simple average vs. PCA-derived weights vs. copula-based joint exceedance)
- Cross-referenced with EM-DAT/ESWD events for validation

**Deliverables:**
- `data/raw/` — raw downloads (HICP, ERA5, EM-DAT, FAO, World Bank)
- `data/processed/` — aligned monthly panel with COICOP-5 targets + daily covariates aggregated to monthly
- `data/cwai/` — CWAI index values per country/region
- `docs/data_dictionary.md` — variable definitions, sources, units, time coverage

### Phase 2: QRC Construction & Benchmark Training (Months 3–4)

**Objectives:**
- Build the QRC feature mapping pipeline using Qiskit
- Design and implement the memory mechanism
- Train individual QRC models across all 58 COICOP-5 series
- Train all classical benchmark models
- Run entropy and validation diagnostics
- Establish the dominant Anchor Level (if hierarchical approach retained)

**QRC Architecture (tentative):**

```
[Daily Covariates + Monthly HICP]
            │
            ▼
┌───────────────────────────────┐
│  Feature Mapping Stage        │  Angle Encoding: Rx/Ry gates
│  (Qiskit State Preparation)   │  Normalize inputs → rotation angles
└───────────┬───────────────────┘
            │  |ψ(t)⟩
            ▼
┌───────────────────────────────┐
│  Quantum Reservoir System     │  Fixed Transverse-Field Ising Model
│  (qiskit.quantum_info)        │  Parameters tuned near critical point
│  Memory: TBD (see Open Q3)    │  (Martínez-Peña et al. 2021)
└───────────┬───────────────────┘
            │  Measurement
            ▼
┌───────────────────────────────┐
│  Classical Linear Readout     │  Ridge Regression → Forecast
│  (scikit-learn)               │
└───────────────────────────────┘
```

**D-RC variant (following Domingo et al. 2023):**
- STL decomposition of HICP series into trend, seasonality, residuals
- Separate QRC instance per component (3 QRCs per series)
- Ensemble of QRCs per component (to reduce initialization sensitivity)
- Final prediction = sum of component predictions

**Simulation backend:** Qiskit Aer statevector simulator (limit: ~25-30 qubits)

**Hyperparameter tuning:** Bayesian optimization (as in Domingo et al. 2023), minimizing MAE on validation set

**Benchmark suite:**

| Model | Reference | Justification |
|-------|-----------|---------------|
| AR(1) / Random Walk | — | Floor baseline |
| DLinear | Zeng et al. (2023) | Simple linear NN; beats transformers |
| SARIMA | — | Standard statistical benchmark |
| LSTM | — | Deep learning baseline (Domingo et al. 2023) |
| S-RC (Standard ESN) | Jaeger (2007) | Direct classical analogue of QRC |
| D-RC (Decomposed ESN) | Domingo et al. (2023) | **Most important benchmark** — the inspiration paper's best method |

**Evaluation metrics:**

| Metric | Purpose |
|--------|---------|
| MAE | Standard accuracy (Domingo et al. 2023) |
| MASE | Scale-independent, standard in forecasting literature |
| MDA (Market Direction Accuracy) | Direction prediction (Domingo et al. 2023) |
| RMSE | Comparison with ML literature |

**Deliverables:**
- `src/qrc/` — QRC implementation (encoding, reservoir, readout)
- `src/baselines/` — All benchmark model implementations
- `src/data/` — Data loaders, ERA5 processing, CWAI computation
- `results/` — Trained models, predictions, evaluation metrics
- `notebooks/` — Exploratory analysis, visualization

### Phase 3: Evaluation, Reconciliation & Comparison (Months 5–6)

**Objectives:**
- Apply classical MinT reconciliation to ensure cross-level coherence
- Comprehensive benchmark comparison
- Ablation studies (QRC vs S-RC; D-RC vs S-RC; with/without climate covariates)
- Performance evaluation and statistical significance testing
- Draft results section

**Reconciliation:** Classical MinT (Wickramasuriya et al. 2018) via the `scikit-hts` or `hierarchicalforecast` library. This is a standard post-processing step, not a research contribution.

**Ablation studies:**
1. QRC vs S-RC (same architecture, quantum vs classical reservoir) — isolates quantum contribution
2. D-QRC vs D-RC (decomposed variants) — tests if decomposition helps QRC as it helps classical RC
3. With/without climate covariates — quantifies value of ERA5-Land inputs
4. With/without CWAI — quantifies value of extreme event indicators
5. Varying qubit count (n=4, 8, 12, 16) — scaling analysis
6. Varying memory mechanism (restriction vs augmentation vs memory register) — architecture comparison

**Deliverables:**
- `results/benchmark_comparison/` — Full benchmark tables and figures
- `results/ablation/` — Ablation study results
- `results/reconciliation/` — Reconciled forecasts
- `docs/results.md` — Draft results writeup

---

## 5. Open Questions Requiring Resolution

These questions must be answered before or during implementation. They are prioritized by impact.

### Critical (blocks implementation)

**Q1. QRC vs D-QRC: Decomposition strategy**
The inspiration paper (Domingo et al. 2023) found that D-RC (STL decomposition + separate reservoirs per component) was essential — standard RC failed. Should the QRC replace the classical reservoir within the D-RC framework (3 QRCs per series × 58 series = 174 QRC instances), or should a standalone QRC without decomposition be tried first?
- **Reference:** Domingo et al. (2023) — D-RC outperformed S-RC, NG-RC
- **Impact:** Determines the number of QRC models to train and the overall complexity

**Q2. Memory mechanism**
Closed (unitary) quantum systems do not exhibit fading memory. Three options from the literature:
1. Artificial memory restriction (Čindrak et al. 2024) — periodic reset with partial retention
2. Memory-augmented hybrid (Settino et al. 2025) — classical memory buffer + quantum reservoir
3. Separate memory register (Hamhoum et al. 2025) — injection + memory qubits
- **Impact:** Determines the entire reservoir architecture

**Q3. Qubit count and feature dimensionality**
With n qubits: ~n single-qubit ⟨Z_i⟩ + ~n²/2 two-qubit ⟨Z_iZ_j⟩ correlations. For n=8, ~36 features; n=12, ~78. Is this sufficient for the inflation-climate relationship? What is the simulation backend (statevector vs MPS)?
- **Impact:** Determines computational feasibility and model capacity

**Q4. Daily-to-monthly frequency alignment**
ERA5-Land provides daily data; HICP is monthly (193 obs). How does the QRC process daily inputs and produce monthly outputs?
- Options: (a) run QRC daily, measure at month-end; (b) average daily QRC states; (c) MIDAS-style alignment
- **Reference:** Soybilgen et al. (2023) — MIDAS approach for daily-to-monthly
- **Impact:** Determines the temporal architecture and training data size

### Important (affects methodology)

**Q5. Forecast target: index levels or rates of change**
Available units are index levels (I15 = 2015=100). The series are non-stationary (trending). Should we:
- (a) Forecast index levels directly (requires D-RC decomposition for trend handling)
- (b) Compute MoM rates from indices and forecast rates (stationary, but lose level information)
- (c) Forecast YoY rates
- **Note:** User confirmed HICP MoM rates are never revised

**Q6. Import partner countries**
Which countries to include beyond Spain? Each adds ERA5 processing burden. Proposed: Italy + Spain + France (covers fresh produce + dairy + grains). Others (Netherlands, Germany, Morocco) as optional extensions.

**Q7. CORINE land use classes**
Which classes define "agricultural area" for crop-weighted aggregation?
- Option A: All agricultural classes (2.1.x, 2.2.x, 2.3.x, 2.4.x) — simple
- Option B: Crop-specific weighting (olive groves for olive oil, vineyards for wine) — more precise but complex
- **Reference:** Xue et al. (2024) used CORINE for Italian drought analysis

**Q8. CWAI formula specification**
The composite index needs explicit definition. Proposed:
$$\text{CWAI}_t = w_1 \cdot \max(0, -z_{\text{soil}}(t)) + w_2 \cdot \max(0, z_{\text{temp}}(t)) + w_3 \cdot \max(0, -z_{\text{precip}}(t))$$
- Weights: equal, PCA-derived, or optimized?
- Should interaction terms (simultaneous heat + drought) be included?
- Is the 2.5σ threshold empirically calibrated against EM-DAT/ESWD?

### Refinement (improves quality but non-blocking)

**Q9. Train/validation/test split**
With 193 monthly observations:
- Single holdout: ~140 train / 25 validation / 28 test
- Expanding window: multiple test windows for stability assessment
- **Reference:** Domingo et al. (2023) used 2013–2020 train / 2021–2022 test

**Q10. Series pre-screening**
Some COICOP-5 series may have insufficient signal (e.g., CP01193 Baby food). Should a pre-screening step (variance threshold, signal-to-noise ratio) filter series before modeling?

**Q11. Statistical significance testing**
How to test whether QRC significantly outperforms D-RC? Options: Diebold-Mariano test, Model Confidence Set (Hansen et al. 2011), or bootstrap confidence intervals on MASE differences.

**Q12. Quantum advantage framing**
If QRC matches but doesn't beat classical D-RC, what is the contribution?
- **Reference:** Schuld & Killoran (2022) — quantum advantage may not be the right goal
- Alternative contributions: entanglement-based cross-series dependency capture, quantum feature space analysis, interpretability via quantum state tomography

**Q13. Domingo group overlap risk**
L. Domingo authored both the classical RC food price paper (2023) and the QRC NISQ optimization paper (2022). The proposed innovation may be in progress by this group. How to differentiate?
- Option: Focus on the COICOP-5 hierarchical structure + climate covariates (not present in Domingo's work)
- Option: Prioritize the climate-augmented forecasting contribution over the pure QRC vs RC comparison

**Q14. Anchoring and reconciliation scope**
With QAOA dropped, is hierarchical reconciliation still a research contribution, or just a post-processing step? If the latter, should the project forecast each COICOP-5 series independently and mention reconciliation only as a practical extension?

---

## 6. Key Literature References

### Core methodology
- **Domingo et al. (2023)** — Classical RC for food prices (inspiration paper) → `domingo2023food`
- **Domingo et al. (2022)** — Optimal QRC for NISQ → `domingo2022optimal`
- **Hamhoum et al. (2025)** — Gate-based QRC for multivariate TS on NISQ → `hamhoum2025mts`
- **Mujal et al. (2021)** — QRC review → `mujal2021qrc`

### Memory mechanism
- **Čindrak et al. (2024)** — Artificial memory restriction → `cindrak2024memory`
- **Settino et al. (2025)** — Memory-augmented hybrid QRC → `settino2025memory`

### QRC theory
- **Govia et al. (2022)** — Nonlinear input transformations → `govia2022nonlinear`
- **Martínez-Peña et al. (2021)** — Dynamical phase transitions → `martinezpena2021dynamical`
- **Fry et al. (2023)** — Noise-induced QRC for chaotic series → `fry2023noise`

### Classical RC baselines
- **Gauthier et al. (2021)** — Next Generation RC → `ngrc`
- **Jaeger (2007)** — Echo State Networks → `jaeger2007esn`

### Hierarchical reconciliation
- **Wickramasuriya et al. (2018)** — MinT → `mint`
- **Di Fonzo & Girolimetto (2021)** — Cross-temporal reconciliation → `difonzo2021crosstemporal`

### Food inflation & climate
- **Algieri et al. (2025)** — Changing drivers of food inflation → `algieri2025drivers`
- **Brown & Kshirsagar (2015)** — Weather shocks and food prices → `brown2015weather`
- **Letta et al. (2021)** — Weather shocks, expectations, food prices → `letta2021weather`

### ML benchmarks
- **Medeiros et al. (2019)** — ML for inflation → `medeiros2019inflation`
- **Zeng et al. (2023)** — Are Transformers Effective? (DLinear) → `zeng2023transformers`

### Climate data
- **Xue et al. (2024)** — Drought in Northern Italy via ML + ERA5 → `xue2024drought`
- **Dotzek et al. (2008)** — ESWD overview → `dotzek2008eswd`

### QML framing
- **Schuld & Killoran (2022)** — Is quantum advantage the right goal? → `schuld2022advantage`

---

## 7. Technical Stack

| Component | Tool | Version |
|-----------|------|---------|
| SDMX data retrieval | `sdmx1` | ≥2.26 |
| Quantum computing | `qiskit`, `qiskit-aer` | latest |
| Classical RC | `reservoirpy` or custom | — |
| ML baselines | `scikit-learn`, `neuralforecast` | latest |
| Hierarchical reconciliation | `hierarchicalforecast` or `scikit-hts` | latest |
| ERA5 data | `cdsapi` | latest |
| Data processing | `polars`, `numpy` | latest |
| Visualization | `matplotlib`, `plotly` | latest |
| Hyperparameter tuning | `optuna` (Bayesian optimization) | latest |

---

## 8. Project Structure (Tentative)

```
q-foodinflate/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── data_dictionary.md
│   └── results.md
├── literature/
│   ├── literature_review.md       ← per-paper summaries
│   └── literature_review.tex      ← draft LaTeX section
├── references/
│   └── references.bib             ← BibTeX database (42 entries)
├── project_plan.md                ← this file
├── config/
│   ├── base.yaml
│   └── data_sources.yaml
├── data/
│   ├── raw/                       (gitignored)
│   ├── processed/                 (gitignored)
│   └── cwai/                      (gitignored)
├── src/
│   ├── qrc/
│   │   ├── encoding.py            ← angle encoding
│   │   ├── reservoir.py           ← TFIM reservoir + memory
│   │   ├── readout.py             ← ridge regression
│   │   └── model.py               ← full QRC pipeline
│   ├── baselines/
│   │   ├── ar.py
│   │   ├── dlinear.py
│   │   ├── sarima.py
│   │   ├── lstm.py
│   │   ├── esn.py                 ← standard RC
│   │   └── drc.py                 ← decomposed RC (Domingo et al.)
│   ├── data/
│   │   ├── hicp_loader.py         ← sdmx1 Eurostat loader
│   │   ├── era5_processor.py      ← ERA5-Land + CORINE aggregation
│   │   ├── cwai.py                ← CWAI computation
│   │   ├── commodity_loader.py    ← FAO + World Bank
│   │   └── panel.py               ← panel assembly, alignment
│   ├── reconciliation/
│   │   └── mint.py                ← classical MinT
│   └── evaluation/
│       ├── metrics.py             ← MAE, MASE, MDA, RMSE
│       └── backtest.py            ← expanding window evaluation
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_qrc_prototype.ipynb
│   ├── 03_benchmark_comparison.ipynb
│   └── 04_ablation_studies.ipynb
└── results/                       (gitignored)
```
