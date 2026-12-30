# Novartis Day 99

[Open the notebook](Novartis_Day99_Ranking.ipynb) · [Private Kaggle run](https://www.kaggle.com/code/oliveryang1/novartis-day-99-paired-survival-ranking?scriptVersionId=390531292) · [Competition](https://www.kaggle.com/competitions/novartis-breastcancer)

This notebook ranks the risk of breast cancer progression after day 99. It combines a ridge Cox model, a pairwise kernel ranker and two CatBoost models trained at six follow-up horizons with inverse probability of censoring weights. Higher scores indicate earlier expected progression. The scores have no absolute probability interpretation and are intended for competition research only.

## Registry validation

The [30 December 2026 run](https://www.kaggle.com/code/oliveryang1/novartis-day-99-paired-survival-ranking?scriptVersionId=390531292) used 1,146 registry patients with 606 observed progression events. The comparison used identical stratified five-fold splits for both models.

| Harrell’s C | Original blend | New ensemble | Difference |
|---|---:|---:|---:|
| Original three repeats | 0.62883 | 0.64989 | +0.02106 |
| Three additional repeats | 0.63735 | 0.65594 | +0.01859 |
| All six repeats | 0.63374 | 0.65312 | +0.01938 |

Each row averages held-out predictions per patient before calculating concordance. The primary paired 95% bootstrap interval for the difference was 0.01130 to 0.03150, conditional on the fitted predictions. The repeats reuse the same registry. Performance on the hidden trial population remains unknown.

## Reproduce the run

1. Import `Novartis_Day99_Ranking.ipynb` into a private Kaggle notebook with the [competition input](https://www.kaggle.com/competitions/novartis-breastcancer/data) attached.
2. Select CPU, turn Internet off and run all cells. The notebook records dependency versions, checks the day 99 cutoff and fits preprocessing within each training fold.
3. Review sections 6 and 7 for paired results and sensitivity checks. Section 8 validates `submission.csv` against the template. A normal run uses placeholder test rows. Kaggle runs the notebook separately for competition scoring.

## Data handling

This repository contains source code and aggregate results. Keep competition data, individual predictions and credentials outside Git. Clear cell outputs before committing a notebook that has been run. Follow the [competition rules](https://www.kaggle.com/competitions/novartis-breastcancer/rules). Method references and the tested software versions are recorded in the notebook.
