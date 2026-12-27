# DDIN-Overshoot Lab

Interactive companion site for the DDIN-Overshoot delayed-peak model in financial markets.

**Interactive simulator (GitHub Pages):** https://kazuoishii.github.io/ddin-overshoot/

## Associated manuscript

**Ishii, K., & Sugiyama, N.** *DDIN-Overshoot: Sign-Specific Co-Occurrence and Delayed Peaks in Equity and Energy Markets.* Manuscript.

Suggested citation while bibliographic publication details are pending:

> Ishii, K., & Sugiyama, N. (n.d.). *DDIN-Overshoot: Sign-Specific Co-Occurrence and Delayed Peaks in Equity and Energy Markets* [Manuscript]. Suwa University of Science.

The final journal, year, volume, pages, and DOI should replace this provisional citation when assigned. A versioned research-data DOI will be added after the complete empirical replication package has been assembled and deposited in Zenodo.

## What this repository currently contains

- `index.html` — English-language, finance-only interactive simulator (synthetic data).
- `data/synthetic-demo/` — an example CSV exported by the simulator during manual testing.
- `docs/METHODS_AND_SCOPE.md` — model scope, interpretation, and reproducibility notes.
- `supplementary/legacy-model-comparison/` — the 19 December 2026 reproducibility archive, retained as a *legacy/prior analysis* package.

## Important distinction: simulation vs. empirical analysis

The interactive simulator uses hypothetical network links, weights, and synthetic random shocks. Its output is **not** the empirical event-study dataset and does not reproduce the paper's empirical tables.

The included `DDIN_Overshoot_Reproducibility_2026-12-19.zip` contains six files for an earlier model-comparison analysis (`ddin_analysis.py`, `results.json`, `event_trajectories.csv`, `event_trajectories.png`, `source_manifest.json`, and `README.md`). It is not, by itself, the complete reproducibility package for the later manuscript version with signed DDIN matching, Brent–WTI common-calendar comparisons, 2,000 accepted pseudo-event cohorts, volatility-standardized analyses, Bayesian-network event atlas, and Appendix F forecast analyses.

Those final-manuscript empirical assets will be added only after the corresponding source files, code, and outputs have been checked against the manuscript. No placeholder data are presented as empirical results.

## Run locally

Open `index.html` in a modern browser. The simulator is client-side and uses synthetic data.

## GitHub Pages

The site is published from the `main` branch, root directory. Open:

https://kazuoishii.github.io/ddin-overshoot/

## Data and provenance

The demo CSV is an exported synthetic simulation sample. It is included to demonstrate the export format, not as evidence for the historical event study.

The legacy archive documents its upstream public series and hashes in `source_manifest.json`. Upstream source snapshots are fetched by the included script on first run; provider revisions may change rerun results. Respect each provider's terms when retrieving or redistributing source data.

## Empirical reproducibility inventory

The manuscript-linked Appendix A–F asset checklist and current release status are maintained in [`docs/empirical-release-inventory.md`](docs/empirical-release-inventory.md). This inventory distinguishes confirmed files from assets that still need to be recovered; it does not claim the final empirical replication package is complete.

## Current release status

The interactive simulator and repository structure are public. The complete empirical replication bundle for the later manuscript is still under assembly and should not be described as complete. The Zenodo DOI will be added after the complete, checked empirical package is deposited and a version is published.
