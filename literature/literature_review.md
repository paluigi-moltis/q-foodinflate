# Literature Review — Q-FoodInflatE

**Project:** Quantum Reservoir Computing for Food Inflation Forecasting in Italy
**Date:** 2026-07-10
**Sources:** OpenAlex API, 42 references across 7 thematic areas

---

## Table of Contents

1. [Quantum Reservoir Computing (QRC)](#1-quantum-reservoir-computing-qrc)
2. [Classical Reservoir Computing](#2-classical-reservoir-computing)
3. [Hierarchical Forecast Reconciliation](#3-hierarchical-forecast-reconciliation)
4. [Quantum Optimization & Quantum ML Theory](#4-quantum-optimization--quantum-ml-theory)
5. [Food Inflation & Climate-Price Nexus](#5-food-inflation--climate-price-nexus)
6. [Machine Learning for Inflation Forecasting](#6-machine-learning-for-inflation-forecasting)
7. [Climate Data & Drought in Italy](#7-climate-data--drought-in-italy)
8. [Synthesis & Key Gaps](#8-synthesis--key-gaps)

---

## 1. Quantum Reservoir Computing (QRC)

### Mujal et al. (2021) — Opportunities in QRC and Extreme Learning Machines
- **Citations:** 151 | **Journal:** Advanced Quantum Technologies
- **DOI:** 10.1002/qute.202100027
- **Key points:**
  - Comprehensive review of QRC and quantum extreme learning machines
  - Discusses the theoretical foundations: quantum systems as nonlinear feature extractors for temporal learning
  - Identifies memory, nonlinearity, and entanglement as the three pillars of QRC
  - Notes that most QRC work has focused on physics benchmarks (Lorenz, Mackey-Glass), not real-world applications
- **Relevance:** Foundational reference for the QRC architecture. Defines the design space the project operates in.

### Nakajima et al. (2019) — Spatial Multiplexing in QRC
- **Citations:** 139 | **Journal:** Physical Review Applied
- **DOI:** 10.1103/physrevapplied.11.034021
- **Key points:**
  - Demonstrates that spatial multiplexing (using different subsystems simultaneously) boosts QRC computational power
  - Enables parallel information processing within a single quantum system
  - Shows that a single reservoir can handle multiple input streams concurrently
- **Relevance:** If the project processes multiple climate covariates simultaneously, spatial multiplexing offers a mechanism for multivariate input without scaling qubit count linearly.

### Martínez-Peña & Giorgi et al. (2021) — Dynamical Phase Transitions in QRC
- **Citations:** 112 | **Journal:** Physical Review Letters
- **DOI:** 10.1103/physrevlett.127.100502
- **Key points:**
  - Links dynamical phase transitions (criticality) to enhanced QRC performance
  - Shows that operating near a phase transition boundary maximizes the reservoir's computational capability
  - Provides a principled criterion for selecting reservoir Hamiltonian parameters
- **Relevance:** Directly informs the Transverse-Field Ising Model parameter selection. The transverse field strength should be tuned near the critical point.

### Govia et al. (2021) — QRC with a Single Nonlinear Oscillator
- **Citations:** 111 | **Journal:** Physical Review Research
- **DOI:** 10.1103/physrevresearch.3.013077
- **Key points:**
  - Proves that a single nonlinear quantum oscillator suffices as a reservoir
  - Quantum nonlinearity at the single-node level is sufficient for RC tasks
  - Simplifies hardware requirements dramatically
- **Relevance:** Suggests the QRC does not need a large qubit count to be effective. Even n=4-8 qubits may suffice if nonlinearity is properly engineered.

### Govia et al. (2022) — Nonlinear Input Transformations Are Ubiquitous in QRC
- **Citations:** 26 | **Journal:** Neuromorphic Computing and Engineering
- **DOI:** 10.1088/2634-4386/ac4fcd
- **Key points:**
  - **Critical finding:** Nonlinear input transformations are inherent in QRC encoding schemes (angle encoding, etc.)
  - The observed nonlinearity may originate from the *encoding*, not the quantum *dynamics* themselves
  - This has implications for attributing computational power: is it the quantum entanglement or the classical encoding nonlinearity?
- **Relevance:** **Open question for the project.** Must disentangle whether QRC performance gains come from quantum dynamics or encoding. This is essential for honestly claiming quantum advantage.

### Domingo, Carlo & Borondo (2022) — Optimal QRC for the NISQ Era
- **Citations:** 0 (arXiv preprint) | **arXiv:** 2205.10107
- **Key points:**
  - Provides criteria to select optimal quantum reservoirs requiring few and simple gates
  - Optimized reservoirs outperform commonly used models with significantly fewer gates
  - **CRITICAL:** L. Domingo is the same first author as the classical RC food price paper (Domingo et al. 2023)
  - The same research group works on both classical RC for food prices AND QRC methodology
- **Relevance:** **This is the bridge paper.** The Domingo group already possesses both the domain expertise (food price forecasting via RC) and the quantum expertise (QRC optimization). The proposed project's innovation ("replace classical RC with QRC in the food price setting") is something this group is uniquely positioned to do themselves.

### Hamhoum et al. (2025) — Multivariate Time Series QRC on NISQ Hardware
- **Citations:** 0 (arXiv preprint) | **arXiv:** 2510.13634
- **Key points:**
  - Introduces MTS-QRC: gate-based QRC for multivariate time series
  - Uses "injection qubits" and "memory qubits" (separate memory register) with Trotterized nearest-neighbor TFIM evolution
  - Tested on Lorenz-63 (MSE=0.0087) and ENSO (MSE=0.0036)
  - **QRC matched classical RC on Lorenz-63, but NVAR and clustered ESN remained stronger** in some settings
  - On IBM Heron R2 hardware, device noise acted as implicit regularizer (improved ENSO results)
  - Singular value analysis confirms noise concentrates variance in useful feature directions
- **Relevance:** **Closest architectural precedent.** The proposed project's architecture (angle encoding → TFIM → measurement → Ridge) is nearly identical. Key differences needed: (1) economic time series instead of physics benchmarks, (2) climate covariates as exogenous inputs, (3) COICOP-5 hierarchical structure. The finding that classical ESN can outperform QRC is a critical benchmark warning.

### Čindrak et al. (2024) — Artificial Memory Restriction in QRC
- **Citations:** 17 | **Journal:** Physical Review Research
- **DOI:** 10.1103/physrevresearch.6.013051
- **Key points:**
  - **Addresses the fundamental memory problem:** Closed (unitary) quantum systems do not naturally exhibit fading memory
  - Information in a closed quantum system does not decay — contradicting the RC requirement for memory traces
  - Proposes artificial memory restriction: periodically resetting the reservoir state with partial retention
  - Also solves the time-complexity problem (exponential statevector growth)
- **Relevance:** **The memory mechanism must be explicitly designed.** The proposal's claim that memory "naturally arises" because the system "does not reset between daily steps" is incorrect for closed systems. This paper provides the solution.

### Settino et al. (2025) — Memory-Augmented Hybrid QRC
- **Citations:** 10 | **Journal:** Physical Review Applied
- **DOI:** 10.1103/wzwv-7rk2
- **Key points:**
  - Proposes adding explicit memory components (classical memory buffer + quantum reservoir)
  - Hybrid approach: classical memory stores recent inputs, quantum reservoir provides nonlinear transformation
  - Addresses the same memory limitation as Čindrak et al. but via augmentation rather than restriction
- **Relevance:** Alternative memory architecture to consider. The hybrid approach may be more practical for simulation-based implementation.

### Fry et al. (2023) — Quantum Noise-Induced RC for Chaotic Time Series
- **Citations:** 21 | **Journal:** Scientific Reports
- **DOI:** 10.1038/s41598-023-45015-4
- **Key points:**
  - Demonstrates that quantum noise can be harnessed as a resource for RC
  - Noise engineering may be more important than Hamiltonian choice for chaotic time series
  - Shows that tuning noise levels improves prediction of nonlinear/chaotic dynamics
- **Relevance:** For simulator-based QRC, noise must be explicitly added. This paper provides guidance on noise models and levels.

### Mujal et al. (2021) — Analytical Evidence of Nonlinearity in QRC
- **Citations:** 20 | **Journal:** Journal of Physics: Complexity
- **DOI:** 10.1088/2632-072x/ac340e
- **Key points:**
  - Provides analytical proof that quantum reservoirs exhibit genuine nonlinearity
  - Covers both qubit and continuous-variable implementations
  - Addresses the question: does quantum dynamics alone provide sufficient nonlinear feature expansion for a linear readout?
- **Relevance:** Theoretical justification that the TFIM reservoir can serve as a nonlinear feature extractor without relying solely on encoding nonlinearity.

### Li & Bayat (2026) — QRC for Realized Volatility Forecasting
- **Citations:** 1 | **Journal:** Physical Review Research
- **DOI:** 10.1103/rbj7-4wnq
- **Key points:**
  - **The only existing application of QRC to financial/economic time series**
  - Forecasts realized volatility (a financial time series) using QRC
  - Very recent (2026, 1 citation) — establishes precedent but the field is essentially virgin
- **Relevance:** The proposed project would be the **second ever** QRC application to economic/financial time series, and the **first** to food inflation. This is both an opportunity (novelty) and a risk (no established methodology to follow).

---

## 2. Classical Reservoir Computing

### Domingo et al. (2023) — Anticipating Food Price Crises by Reservoir Computing
- **Citations:** 13 | **Journal:** Chaos, Solitons & Fractals
- **DOI:** 10.1016/j.chaos.2023.113854
- **INSPIRATION PAPER**
- **Key points:**
  - Applies 5 RC variants to weekly prices of zucchini, aubergine, tomato (southeast Spain, 2013–2022)
  - **D-RC (Decomposed RC)** is the winning method: STL decomposition into trend/seasonality/residuals, each modeled by a separate ensemble of ESNs
  - Standard RC and NG-RC did NOT outperform benchmarks
  - D-RC outperforms LSTM and SARIMA, particularly in:
    - Predicting market falls (directional accuracy)
    - Capturing volatility regime changes
    - Robustness during COVID-19 pandemic
  - Key metric: Market Direction Accuracy (MDA) — measures if model predicts direction of price change, not just level
  - Overfitting is the central challenge with small training sets (~500 weekly obs for 3 products)
  - Hyperparameters tuned via Bayesian optimization
- **Relevance:** **Direct methodological template.** The project should adopt the D-RC framework and replace the classical ESN reservoir with QRC. The decomposition strategy (STL → separate reservoirs per component) may be essential for QRC to work, as standard RC failed without it.

### Gauthier et al. (2021) — Next Generation Reservoir Computing
- **Citations:** 548 | **Journal:** Nature Communications
- **DOI:** 10.1038/s41467-021-25801-2
- **Key points:**
  - NG-RC replaces random reservoir matrices with explicit linear and nonlinear functions of time-delayed observations
  - No random matrices needed — eliminates hyperparameter sensitivity
  - Dramatically reduces computational cost while matching/exceeding classical RC
- **Relevance:** NG-RC is a strong classical baseline. Domingo et al. (2023) tested it and it underperformed D-RC, but it should still be included in the benchmark suite.

### Jaurigue & Lüdge (2022) — Connecting RC with Statistical Forecasting
- **Citations:** 31 | **Journal:** Nature Communications
- **DOI:** 10.1038/s41467-021-27715-5
- **Key points:**
  - Demonstrates connections between RC and classical statistical forecasting (ARIMA, exponential smoothing)
  - Shows RC concepts can accelerate learning in traditional methods and vice versa
- **Relevance:** Provides theoretical grounding for comparing QRC against both ML (LSTM, DLinear) and statistical (SARIMA, AR) benchmarks.

### Shahi et al. (2022) — RC vs RNN/LSTM for Chaotic Time Series
- **Citations:** 88 | **Journal:** Machine Learning with Applications
- **DOI:** 10.1016/j.mlwa.2022.100300
- **Key points:**
  - Systematic comparison: RC (ESN) vs RNN vs LSTM on chaotic time series
  - RC is competitive with deep learning at much lower computational cost
  - RC particularly strong for short training sets (relevant for monthly economic data)
- **Relevance:** Justifies the choice of RC as the forecasting paradigm. The QRC should be benchmarked against classical ESN as the most direct comparison.

### Jaeger (2007) — Echo State Network
- **Citations:** 458 | **Journal:** Scholarpedia
- **DOI:** 10.4249/scholarpedia.2330
- **Key points:**
  - Foundational reference defining the ESN framework
  - Echo state property: internal states must "forget" initial conditions
  - Spectral radius ρ(W) < 1 is sufficient for echo states
  - Only the output layer W_out is trained (via ridge regression)
- **Relevance:** Defines the classical RC framework that QRC aims to replace. The echo state property is the classical analogue of the quantum memory requirement.

---

## 3. Hierarchical Forecast Reconciliation

### Wickramasuriya et al. (2018) — MinT: Trace Minimization Reconciliation
- **Citations:** 310 | **Journal:** JASA
- **DOI:** 10.1080/01621459.2018.1448825
- **Key points:**
  - Introduces MinT: the state-of-the-art hierarchical forecast reconciliation method
  - Closed-form O(n³) solution, provably optimal under Gaussian assumptions
  - Minimizes the trace of the covariance matrix of forecast errors
  - Works for any hierarchy structure (cross-sectional, temporal, grouped)
- **Relevance:** **The standard benchmark for reconciliation.** QAOA was originally proposed as a quantum alternative but has been dropped. MinT will be used as the classical fallback for the reconciliation step. The computational cost is negligible compared to QRC training, so there is no motivation for a quantum replacement.

### Athanasopoulos et al. (2017) — Forecasting with Temporal Hierarchies
- **Citations:** 265 | **Journal:** European Journal of Operational Research
- **DOI:** 10.1016/j.ejor.2017.02.046
- **Key points:**
  - Extends hierarchical reconciliation to temporal frequencies (monthly → quarterly → annual)
  - Enables coherent forecasts across different time aggregations
- **Relevance:** Relevant if the project reconciles daily QRC outputs with monthly HICP targets across temporal hierarchies.

### Di Fonzo & Girolimetto (2021) — Cross-Temporal Reconciliation
- **Citations:** 10 | **Journal:** International Journal of Forecasting
- **DOI:** 10.1016/j.ijforecast.2021.08.004
- **Key points:**
  - Combines cross-sectional and temporal reconciliation simultaneously
  - Provides optimal combination method and heuristic alternatives
- **Relevance:** Most general reconciliation framework for the COICOP hierarchy + monthly frequency structure. Authors are Italian (Di Fonzo, University of Padua).

### Panagiotelis et al. (2022) — Probabilistic Forecast Reconciliation
- **Citations:** 56 | **Journal:** European Journal of Operational Research
- **DOI:** 10.1016/j.ejor.2022.07.040
- **Key points:**
  - Extends reconciliation to probabilistic (distributional) forecasts
  - Defines coherence properties for forecast distributions
- **Relevance:** Relevant if the project produces probabilistic rather than point forecasts.

---

## 4. Quantum Optimization & Quantum ML Theory

### Cerezo et al. (2021) — Variational Quantum Algorithms
- **Citations:** 3012 | **Journal:** Nature Reviews Physics
- **DOI:** 10.1038/s42254-021-00348-9
- **Key points:**
  - Comprehensive review of VQAs including QAOA and VQE
  - Discusses barren plateaus, noise effects, and NISQ limitations
- **Relevance:** Background reference for the (now-dropped) QAOA component and for understanding QRC's relationship to broader VQA landscape.

### Bharti et al. (2022) — NISQ Algorithms
- **Citations:** 1674 | **Journal:** Reviews of Modern Physics
- **DOI:** 10.1103/revmodphys.94.015004
- **Key points:**
  - Comprehensive review covering QRC, QAOA, and other NISQ algorithms
  - Discusses hardware constraints and noise mitigation strategies
- **Relevance:** Context for the simulator-based QRC implementation. Notes that simulation differs fundamentally from hardware execution (no device noise unless explicitly modeled).

### McClean et al. (2018) — Barren Plateaus
- **Citations:** 2149 | **Journal:** Nature Communications
- **DOI:** 10.1038/s41467-018-07090-4
- **Key points:**
  - Identifies barren plateaus: variational quantum landscapes become exponentially flat as qubit count increases
  - Makes optimization intractable for large circuits
  - Fundamental obstacle for variational approaches (QAOA, VQE)
- **Relevance:** Justifies dropping QAOA (which is a variational algorithm subject to barren plateaus). QRC avoids this because it does not optimize circuit parameters — the reservoir is fixed.

### Hadfield et al. (2019) — QAOA to Quantum Alternating Operator Ansatz
- **Citations:** 761 | **Journal:** Algorithms
- **DOI:** 10.3390/a12020034
- **Relevance:** Background for the dropped QAOA component.

### Zhou et al. (2020) — QAOA Performance on Near-Term Devices
- **Citations:** 664 | **Journal:** Physical Review X
- **DOI:** 10.1103/physrevx.10.021067
- **Relevance:** Background for the dropped QAOA component.

### Müller et al. (2025) — Limitations of QAOA for Constraint-Satisfaction
- **Citations:** 3 | **Journal:** Physical Review Research
- **DOI:** 10.1103/physrevresearch.7.023165
- **Key points:**
  - Documents fundamental limitations of QAOA for constraint-satisfaction problems
  - Shows QAOA struggles with higher-order constraints
- **Relevance:** Directly justifies the decision to drop QAOA reconciliation and fall back to classical MinT.

### Schuld & Killoran (2022) — Is Quantum Advantage the Right Goal for QML?
- **Citations:** 202 | **Journal:** PRX Quantum
- **DOI:** 10.1103/prxquantum.3.030101
- **Key points:**
  - Questions whether quantum advantage should be the primary goal of QML
  - Argues quantum models may offer value through different inductive biases or interpretability rather than raw accuracy
  - Suggests focusing on what quantum models *do differently* rather than what they do *better*
- **Relevance:** **Critical framing reference.** The project should not solely pursue accuracy gains. If QRC matches but doesn't beat classical D-RC, the contribution may lie in the quantum representation of temporal dependencies or the entanglement structure capturing cross-series relationships.

### Huang et al. (2021) — Information-Theoretic Bounds on Quantum Advantage
- **Citations:** 263 | **Journal:** Physical Review Letters
- **DOI:** 10.1103/physrevlett.126.190505
- **Key points:**
  - Establishes theoretical bounds on when quantum advantage in ML is possible
  - Advantage depends on data structure and problem class
- **Relevance:** Provides theoretical guidance on whether QRC can offer advantage for the specific data structure of food inflation time series.

### Biamonte et al. (2017) — Quantum Machine Learning
- **Citations:** 4493 | **Journal:** Nature
- **DOI:** 10.1038/nature23474
- **Relevance:** Seminal QML review. Establishes the broader context for QRC within QML.

---

## 5. Food Inflation & Climate-Price Nexus

### Toledo & Duncan (2024) — Forecasting Food Price Inflation During Global Crises
- **Citations:** 7 | **Journal:** Journal of Forecasting
- **DOI:** 10.1002/for.3061
- **Key points:**
  - Forecasts food price inflation during COVID-19 and Russia-Ukraine war
  - Uses ML approaches (no quantum methods)
  - Closest contemporary work to the project's forecasting objective
- **Relevance:** Key benchmark study. The project should compare against their methodology and data sources.

### Algieri et al. (2025) — Changing Drivers of Food Inflation
- **Citations:** 9 | **Journal:** Structural Change and Economic Dynamics
- **DOI:** 10.1016/j.strueco.2025.10.006
- **Key points:**
  - Identifies climate change as a structural driver of food inflation alongside macroeconomics, speculation, and war
  - Provides theoretical motivation for climate-augmented food inflation forecasting
  - Argues the driver structure has changed post-2020
- **Relevance:** **Theoretical justification for the climate covariate track.** Supports the hypothesis that weather anomalies are increasingly relevant for food price forecasting.

### Brown & Kshirsagar (2015) — Weather and International Price Shocks on Food Prices
- **Citations:** 95 | **Journal:** Global Environmental Change
- **DOI:** 10.1016/j.gloenvcha.2015.08.003
- **Key points:**
  - Empirical study of weather shock transmission to domestic food prices
  - International price shocks amplify domestic weather effects
  - Developing countries are most vulnerable
- **Relevance:** Key reference for the climate-to-price transmission mechanism. Supports including import partner weather data.

### Letta et al. (2021) — Weather Shocks, Traders' Expectations, and Food Prices
- **Citations:** 60 | **Journal:** American Journal of Agricultural Economics
- **DOI:** 10.1111/ajae.12258
- **Key points:**
  - Examines how weather shocks affect food prices through traders' expectations
  - Behavioral transmission channel: expectations mediate the climate-price link
  - Mediterranean focus (relevant to Italy)
- **Relevance:** Provides the behavioral mechanism linking climate anomalies to price dynamics. The expectation channel suggests that climate signals may have nonlinear, lagged effects — exactly the kind of relationship QRC's nonlinear feature extraction could capture.

### Benedetti (2025) — Food Inflation Dynamics in Italy
- **Citations:** 2 | **Journal:** International Social Science Journal
- **DOI:** 10.1111/issj.12569
- **Key points:**
  - Analyzes Italian food inflation dynamics using open data
  - Sociological perspective on food affordability
  - No forecasting models
- **Relevance:** Country-specific context. Identifies Italian data sources and documents the distributional impact of food inflation in Italy.

### Andrle et al. (2013) — Food Inflation Forecasting in Kenya
- **Citations:** 24 | **Publisher:** IMF Working Paper
- **DOI:** 10.5089/9781475537444.001
- **Relevance:** Early example of disaggregated food inflation forecasting for monetary policy.

### Solomou & Wu (2004) — Weather Effects on European Agricultural Price Inflation 1870–1913
- **Citations:** 2 | **Journal:** Advances in Agricultural Economic History
- **DOI:** 10.1016/s1569-4933(03)02016-5
- **Key points:**
  - Historical analysis of weather effects on European agricultural prices
  - Long-run evidence for the climate-price relationship in Europe
- **Relevance:** Provides historical validation of the climate-food price nexus specifically in the European context.

---

## 6. Machine Learning for Inflation Forecasting

### Medeiros et al. (2019) — ML for Inflation in a Data-Rich Environment
- **Citations:** 366 | **Journal:** JBES
- **DOI:** 10.1080/07350015.2019.1637745
- **Key points:**
  - **Benchmark study** for ML inflation forecasting
  - ML methods (LASSO, random forests, neural networks) outperform traditional models in data-rich environments
  - Shows the value of many predictors over few
- **Relevance:** **Essential benchmark reference.** The project must include LASSO and random forest baselines alongside RC-based methods.

### Zeng et al. (2023) — Are Transformers Effective for Time Series?
- **Citations:** 2650 | **Proceedings:** AAAI
- **DOI:** 10.1609/aaai.v37i9.26317
- **Key points:**
  - A simple linear model (DLinear) outperforms transformers on many time-series benchmarks
  - **Critical cautionary tale:** do not assume complex models automatically outperform simple ones
  - The value of complex models may be in interpretability or specific data regimes, not general accuracy
- **Relevance:** **Mandatory baseline.** DLinear must be included. If QRC doesn't beat DLinear, the quantum contribution is null. The paper's lesson applies directly: the project must honestly report if simple models win.

### Favero et al. (2004) — Forecasting Italian Inflation with Large Datasets
- **Citations:** 3 | **Journal:** SSRN
- **DOI:** 10.2139/ssrn.604361
- **Key points:**
  - Only existing large-scale ML inflation forecasting study specific to Italy
  - Uses factor models and model averaging
  - Dated (2004) but provides Italian-specific baseline
- **Relevance:** Country-specific benchmark, though outdated. Highlights the gap in modern Italian inflation forecasting research.

### Soybilgen et al. (2023) — Nowcasting Turkish Food Inflation with Daily Online Prices
- **Citations:** 4 | **Journal:** Journal of Business Cycle Research
- **DOI:** 10.1007/s41549-023-00084-2
- **Key points:**
  - Uses MIDAS approach to align daily online prices with monthly food inflation
  - Closest methodological precedent for high-frequency-to-monthly aggregation
- **Relevance:** **Methodological reference for the daily-to-monthly frequency mismatch.** The QRC processes daily covariates but outputs monthly forecasts. MIDAS provides the classical framework for this alignment.

### Powell et al. (2017) — Web-Scraped Price Microdata for CPI Forecasting
- **Citations:** 16 | **Journal:** JRSS Series A
- **DOI:** 10.1111/rssa.12314
- **Key points:**
  - Pioneering work on daily price microdata for CPI forecasting
  - Establishes methodology for daily-to-monthly frequency alignment
- **Relevance:** Additional reference for the frequency mismatch problem.

---

## 7. Climate Data & Drought in Italy

### Xue et al. (2024) — Agricultural Drought in Northern Italy via Explainable ML
- **Citations:** 42 | **Journal:** Computers and Electronics in Agriculture
- **DOI:** 10.1016/j.compag.2024.109572
- **Key points:**
  - Applies explainable ML to the 2022 agricultural drought in Northern Italy
  - Demonstrates ERA5-Land data usage for Italian agricultural analysis
  - Uses CORINE Land Cover for spatial aggregation
- **Relevance:** **Direct methodological reference for ERA5-Land processing in Italy.** Provides precedent for CORINE-based crop-weighted spatial aggregation.

### Dotzek et al. (2008) — European Severe Weather Database (ESWD)
- **Citations:** 398 | **Journal:** Atmospheric Research
- **DOI:** 10.1016/j.atmosres.2008.10.020
- **Key points:**
  - Documents the ESWD database structure, event categories, and coverage
  - Maintained by ESSL (European Severe Storms Laboratory)
  - Covers hail, wind, tornado, heavy precipitation events
- **Relevance:** Reference for the ESWD catastrophic event data source proposed in the project.

---

## 8. Synthesis & Key Gaps

### What the Literature Establishes

1. **Classical RC works for food prices:** Domingo et al. (2023) proved D-RC outperforms LSTM and SARIMA for agri-commodity price forecasting. The key was decomposition (STL → separate reservoirs).

2. **QRC is architecturally mature but applicationally young:** The QRC framework is well-developed (encoding → fixed reservoir → measurement → linear readout) with clear design criteria (Mujal et al. 2021, Domingo et al. 2022). But the only financial application is Li & Bayat (2026, volatility) with 1 citation. No QRC work exists on inflation, food prices, or macroeconomics.

3. **Memory is a solved-but-open problem:** Multiple solutions exist (Čindrak et al. 2024, Settino et al. 2025, Hamhoum et al. 2025) but no consensus on the best approach. The choice materially affects the architecture.

4. **Classical ESN can beat QRC:** Hamhoum et al. (2025) showed NVAR and clustered ESN outperform QRC in some settings. The project must include these as strong classical baselines.

5. **Climate drives food prices:** The empirical literature (Brown & Kshirsagar 2015, Letta et al. 2021, Algieri et al. 2025) establishes climate as a structural driver of food inflation. ERA5-Land + CORINE is a validated data pipeline (Xue et al. 2024).

6. **Hierarchical reconciliation is a solved problem classically:** MinT (Wickramasuriya et al. 2018) is optimal and computationally cheap. No quantum advantage is needed or expected.

### Key Gaps the Project Addresses

| Gap | Evidence | Project's Contribution |
|-----|----------|----------------------|
| No QRC for inflation/food prices | Only Li & Bayat (2026) exists, for volatility | First QRC application to food inflation |
| No COICOP-5 forecasting with climate covariates | No paper combines this granularity + climate + ML | Climate-augmented COICOP-5 forecasting framework |
| No QRC vs D-RC comparison on real economic data | Hamhoum et al. (2025) tested only physics benchmarks | Head-to-head QRC vs classical D-RC on economic time series |
| No Italian food inflation ML forecasting since 2004 | Favero et al. (2004) is the only Italian-specific study | Modern Italian food inflation forecasting |

### Critical Risks Identified

1. **Domingo group overlap:** The same author (L. Domingo) wrote both the classical RC food price paper and the QRC NISQ optimization paper. The proposed innovation may be in progress by this group.

2. **QRC may not beat classical D-RC:** Hamhoum et al. (2025) showed classical methods can outperform QRC. If D-RC already works well for food prices, QRC must demonstrate a clear advantage (accuracy, interpretability, or cross-series dependency capture).

3. **Small sample size:** 193 monthly observations (Dec 2009 – Dec 2025) for 58 COICOP-5 series. Overfitting is the primary risk — Domingo et al. (2023) identified this as the central challenge even with ~500 weekly observations.

4. **Frequency mismatch:** Daily ERA5-Land covariates vs monthly HICP targets. No established QRC methodology exists for multi-frequency temporal learning.

5. **Memory mechanism design:** The proposal's assumption of "natural" fading memory is incorrect for closed quantum systems. Must choose from restriction (Čindrak), augmentation (Settino), or separate memory register (Hamhoum).
