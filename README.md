# Group I — Materials Band Gap (MBG) ML Project

EMS740U/P Machine Learning and AI for Engineering coursework: predicting the
electronic band gap of inorganic oxides from chemical composition alone (no crystal
structure, no DFT), using data derived from the
[Materials Project](https://materialsproject.org/). Full task breakdown and current
status: [`TASK_STRUCTURE.md`](TASK_STRUCTURE.md).

## Work done so far

### Task 1 — Data collection and feature extraction (done)

`BandGapMLProject (1).ipynb` (Parts I–II) queries the Materials Project API for oxide
compositions, applies the brief's filters (contains oxygen, 2–4 elements, excludes
halogens/oxyanion-formers/high-Z elements, minimum band gap 0.5 eV, consistent DFT
level, lowest-energy polymorph per composition), then extracts composition-based
features with `matminer` (Magpie element properties, valence orbital, ion property,
band-center descriptors).

Result: **`features_gI.csv`** — 2000 oxide compositions, 32 numeric features plus
`band_gap` (target), band gap range 0.50–7.12 eV, no missing values after imputation.
Sampled specifically for group letter `I` (`GROUP_LETTER = "I"`), so this dataset is
unique to this group.

`features_gB.csv` is an instructor-provided example (a different group letter) kept
only as a reference for the expected output shape — it is not part of this group's
data or submission.

### Task 2 — Dimensionality reduction with PCA (in progress)

`PCA_gI.ipynb` implements the pipeline in [`TASK2_PCA_PIPELINE.md`](TASK2_PCA_PIPELINE.md):
load `features_gI.csv`, split 70/20/10 into train/validation/test, standardize
(scaler fit on training data only), then fit PCA on the training set.

Explained variance found so far, from the 32 standardized input features (training
set, 1400 rows):

| Cumulative variance threshold | Smallest K reaching it |
|---|---|
| 80% | 5 |
| 90% | 7 |
| 95% | 10 |
| 99% | 15 |

**Still to do:** the group's own choice of K (with justification), interpreting the
retained components via their loadings, the information-loss discussion, and
regenerating `train_reduced_gI.csv` / `validation_reduced_gI.csv` /
`test_reduced_gI.csv` from the chosen K (the current versions of those three files
were built by an earlier, superseded method and will be overwritten).

### Tasks 3 & 4 — Regression models, comparison, conclusions (not started)

Linear Regression, Neural Network, and Hybrid LR+Random Forest models, their
comparison, and literature-grounded conclusions — owned by other teammates, not yet
started. See `TASK_STRUCTURE.md` for the full breakdown.

## Contents

- `BandGapMLProject (1).ipynb` — original monolithic notebook (Parts I–III: data
  extraction, feature engineering, an earlier PCA exploration).
- `features_gI.csv` — Task 1 output (this group's data).
- `features_gB.csv` — instructor example, reference only.
- `PCA_gI.ipynb` — Task 2 notebook (mechanical steps done, K pending).
- `train_reduced_gI.csv`, `validation_reduced_gI.csv`, `test_reduced_gI.csv` — Task 2
  output datasets (currently stale, to be regenerated — see above).
- `TASK_STRUCTURE.md` — full task/deliverables checklist and status.
- `TASK2_PCA_PIPELINE.md` — the PCA pipeline reference used to build `PCA_gI.ipynb`.
- `HANDOFF.md` — working notes on what's been changed and what's next.

## Setup

1. Create a free account at [materialsproject.org](https://materialsproject.org/) and
   generate your own API key.
2. Set it as an environment variable instead of hardcoding it in the notebook:

   ```bash
   export MP_API_KEY="your-key-here"
   ```

   and in the notebook read it with:

   ```python
   import os
   API_KEY = os.environ["MP_API_KEY"]
   ```

3. Install dependencies used by the notebook:

   ```bash
   pip install pymatgen mp-api matminer pandas matplotlib
   ```

## Security note

Never commit API keys directly in notebooks or code. This repo's `.gitignore` excludes
common secret/`.env` file patterns, but it cannot scrub a key that is already pasted
into a notebook cell — if you notice one, remove it and rotate (regenerate) that key on
the Materials Project site.
