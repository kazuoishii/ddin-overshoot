# Empirical reproducibility release inventory

**Status:** working inventory for the manuscript-linked empirical replication package. This is an audit document, not a claim that the empirical package is complete.

## Confirmed manuscript scope

The manuscript reports nine selected historical events and describes the following reproducibility assets:

- Source digests and derived signed candidate windows.
- Matching and peak-classification code, with per-date outcomes and sensitivity results.
- Event-network atlas and Bayesian-network model-class results, including prior/ESS sensitivity and event state indicators.
- Shared Brent–WTI control-date assignments, including the alternative shared three-energy-market specification.
- Volatility-standardized outcomes for 20- and 60-session lookbacks, both fixed-date and rematched specifications.
- Accepted local pseudo-anchor cohorts (2,000) and their corresponding matched control sets.
- Original and reassigned control dates, fixed-date comparisons, and event-omission results.
- Appendix F forecast CSVs and code for Tables F1–F2.

## Assets currently confirmed in the project workspace

| Asset | Confirmed contents | Role | Status |
|---|---|---|---|
| `DDIN_Overshoot_Symmetry_Manuscript.pdf` | Final manuscript text and empirical claims | Source of truth for reported methods/results | Available in project library |
| `DDIN_Overshoot_Symmetry_Manuscript.docx` | Editable manuscript | Cross-check and final URL insertion | Available in project library |
| `DDIN_Event_Networks.pdf` | 10-page event network atlas, event-level signed DDIN and Bayesian-network displays | Appendix A figures/tables | Available in project workspace |
| `DDIN_Overshoot_Reproducibility_2026-12-19.zip` | `ddin_analysis.py`, `source_manifest.json`, `results.json`, `event_trajectories.csv`, `event_trajectories.png`, `README.md` | Earlier model-comparison analysis | Available; legacy, not final empirical bundle |
| `DDIN-Overshoot-Lab-English-finance-v3.html` | English finance-only interactive synthetic simulator | Interactive companion, not empirical replication | Published as `index.html` |

## Appendix-by-appendix release checklist

| Appendix / component | Required assets for the final manuscript | Current evidence | Release status |
|---|---|---|---|
| A — Event network atlas | Event-level network figures, Bayesian-network state data, DAG/equivalence-class calculations, posterior edge probabilities, ESS sensitivity | 10-page `DDIN_Event_Networks.pdf`; manuscript describes 25 DAGs / 11 equivalence classes and ESS 1, 3, 9 | Figures available; machine-readable calculation inputs/outputs not yet confirmed |
| B — Data and event provenance | Raw/archived public series or lawful source snapshots, source manifest and hashes, event-date/first-aligned-date register, data dictionary | Manuscript identifies Nasdaq Composite, French factor definitions, EIA Brent/Henry Hub/WTI and event-source records; legacy manifest exists | Final-version source snapshots and manifest not yet confirmed |
| C — Signed DDIN and matching | Candidate signed windows, pre/post per-date outcomes, pair-specific matches, common-calendar/shared-date assignments and control sets | Manuscript specifies pair-specific matching and two shared-date designs | Final-version machine-readable data/code not yet confirmed |
| D — Threshold and anchor sensitivity | Full 5×5 cutoff grid, earlier/primary/later anchor results, event-level peak classifications and outcomes | Manuscript describes 25 cutoff combinations and joint ±1-session anchor shifts | Final-version outputs not yet confirmed |
| E — Pseudo-event and volatility robustness | All 2,000 accepted pseudo-anchor cohorts and controls; fixed-date and rematched 20/60-session volatility results; event-omission results | Manuscript describes the full design and headline estimates | Final-version machine-readable outputs not yet confirmed |
| F — Two-session forecast | Forecast input CSV, executable code, environment/version notes, generated Tables F1/F2 CSVs and validation output | Manuscript and earlier simulator text refer to `appendix_f_backtest/reproduce_tables.mjs` | Actual final-version directory/files not yet confirmed; legacy ZIP does not contain them |

## Legacy archive limitation

The 19 December 2026 archive is a six-file earlier model-comparison package. Its `results.json` contains specifications such as primary, q75, q85, next-session, 10-session, Nasdaq-100 substitution, nearby-event purge, and signed-initial variants. It must not be relabelled as the complete empirical supplement for the later signed DDIN manuscript.

## Release gate

The empirical Zenodo deposit should be created only after the final-version assets listed above are assembled and the reported headline values and appendix tables are reproduced from those assets. The synthetic simulator and its demo CSV remain explicitly separate from the empirical dataset.

## Next asset-recovery target

The highest-priority missing item is the final-version empirical supplement archive or its extracted directory tree, especially the files for Appendices B–F and `appendix_f_backtest/`. Once located, its contents can be mapped to this inventory and checked in one batch.
