# Q-FoodInflatE

**Quantum Reservoir Computing for Food Inflation Forecasting in Italy**

A hierarchical quantum-classical approach augmenting COICOP-5 level HICP forecasts with multi-country climate and macro-commodity covariates.

## Overview

This project applies Quantum Reservoir Computing (QRC) via Qiskit to forecast Italian food inflation at the granular COICOP-5 level (ECOICOPv2). The model ingests high-frequency (daily) weather anomalies and catastrophic event data from Italy and its primary import partners, outputting stable monthly pricing indicators.

The core innovation is replacing the classical reservoir in the Decomposed Reservoir Computing (D-RC) framework of [Domingo et al. (2023)](https://doi.org/10.1016/j.chaos.2023.113854) with a quantum reservoir, benchmarking QRC against its classical counterpart on real economic time series.

## Repository Contents

| Path | Description |
|------|-------------|
| `references/references.bib` | BibTeX database (42 entries across 7 thematic areas) |
| `literature/literature_review.md` | Per-paper summaries with key findings and relevance notes |
| `literature/literature_review.tex` | Draft LaTeX literature review section (imports `.bib`) |
| `docs/project_plan.md` | Tentative project plan with implementation roadmap and open questions |

## Key Findings from Literature Review

- **QRC for economics is virgin territory:** Only 1 paper exists (Li & Bayat 2026, volatility forecasting). This project would be the first QRC application to food inflation.
- **The inspiration paper's authors also work on QRC:** L. Domingo authored both the classical RC food price paper (2023) and an optimal QRC paper (2022).
- **Memory is a solved-but-open problem:** Multiple solutions exist but no consensus. The choice materially affects the architecture.
- **Classical ESN can beat QRC:** Hamhoum et al. (2025) showed NVAR and clustered ESN outperform QRC in some settings.
- **COICOP-5 data is available:** 58 of 61 food series have monthly HICP data for Italy (Dec 2009 – Dec 2025) via Eurostat SDMX.

## Data Sources

- **HICP (target):** Eurostat `prc_hicp_midx` via `sdmx1` Python library (NOT pandasdmx)
- **Weather:** Copernicus ERA5-Land reanalysis (soil moisture, temperature, precipitation)
- **Land use:** CORINE Land Cover (crop-weighted spatial aggregation)
- **Disasters:** EM-DAT / ESWD
- **Commodities:** FAO Food Price Index, World Bank Pink Sheet

## License

MIT
