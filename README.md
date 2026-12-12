# Heterogeneous-Trade-Effects-of-the-U.S.-China-Section-301-Tariffs
Heterogeneous Trade Effects of the U.S.–China Section 301 Tariffs: A Double/Debiased Machine Learning and Causal Forest Analysis, with a Diagnostic Note on Covariate Overlap
# Heterogeneous Trade Effects of the U.S.–China Section 301 Tariffs

Code for "When Tariff Assignment Eliminates Overlap: An Overlap Diagnostic for Double/Debiased Machine Learning and Causal Forests" (IYFS 2027).

The paper asks what double/debiased machine learning (DML) and causal forests return when a tariff rule assigns treatment deterministically, and which diagnostics warn the researcher. This repository holds the code for the Monte Carlo study, the Census application and the robustness checks.

## Files

| File | What it does |
|---|---|
| `Section301_Four_Hour_Target.ipynb` | Monte Carlo (5 support regimes, n = 300 and 600, 100 replications), Census download, balanced panel, cohort estimates and causal forest |
| `Paper72_Colab.ipynb` | Product-level bootstrap for the Census cohorts and a covariate ablation on the fixed synthetic panel |
| `tariff_cohorts.csv` | Section 301 lists 1, 2, 3 and 4A: columns `hts8`, `effective_date` (10,073 rows, 10,070 unique codes) |
| `synthetic_panel.csv` | Original 42,240-row synthetic panel (220 HS4 products, 16 partners, 12 half-years). Needed by the ablation |

## How to run

Both notebooks run in Google Colab and write to `MyDrive/Section301_integrated_v3`.

1. **Monte Carlo.** Run the first cells of `Section301_Four_Hour_Target.ipynb`. Results resume from checkpoints if a session stops. Output: Tables 4, 5 and Appendix A.
2. **Census data.** Get a free key at https://api.census.gov/data/key_signup.html and paste it when asked. The key is never saved. The notebook downloads monthly HS10 imports for China (country code 5700) and the world, 2016–2021, and aggregates them to HTS8.
3. **Tariff mapping.** Upload `tariff_cohorts.csv` when prompted. The notebook builds `balanced_panel.csv.gz` (3,878 products, 72 months).
4. **Cohort estimates.** Run the remaining cells. Output: Tables 6 and 7 and Appendix D.
5. **Robustness checks.** Run `Paper72_Colab.ipynb`. Cell 1 is the bootstrap (set `B = 20` for a pilot, then `B = 999`). Cell 2 is the ablation, which reproduces the paper's full specification (134 columns, +0.470) before reporting the other rows. Output: Tables 8 and 9.

## Notes

- The Census design measures initial-list assignment, not duties paid. Exclusions, amendments and HTS concordances are not audited.
- Census results depend on the Census API and on `tariff_cohorts.csv`. Raw downloads are not stored here.
- Random seeds are fixed in the code. Re-running Monte Carlo cells with a changed model or seed requires deleting the old checkpoint files.

## Contact

Mohsen Selseleh
