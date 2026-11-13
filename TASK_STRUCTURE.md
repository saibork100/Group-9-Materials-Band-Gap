# MBG Case Study – Task Structure

EMS740U/P Machine Learning and AI for Engineering — Materials Band Gap (MBG) Predictions
Group I

## Problem

Build an ML model that predicts the electronic bandgap of inorganic oxides from chemical composition alone (no crystal structure, no DFT), using data derived from the Materials Project.

## Task 1. Data Collection and Processing

- Query Materials Project API for ~2000 oxide compositions (notebook: `mbg_data_extraction.ipynb`)
- Filters applied:
  - Contains oxygen
  - 2–4 elements (binary–quaternary oxides)
  - Excludes halogens, oxyanion-forming elements (P, C, S, N), high-Z elements (Z ≥ 84)
  - Only elements supported by Magpie featurizers
  - Minimum bandgap 0.5 eV (`MINGAP`)
  - Consistent DFT level (GGA+U, or GGA if unavailable)
  - Lowest-energy polymorph per composition only
- Feature extraction with matminer (5 featurizers):
  - ElementProperty (Magpie) — 21 features
  - Stoichiometry — *dropped (n-norm columns removed) in the version run so far*
  - ValenceOrbital — 8 features
  - IonProperty — 2 features
  - BandCenter — 1 feature
- Output: `features_gX.csv` (ID columns, target `band_gap`, numeric features)

**Status:** ✅ Done. `features_gI.csv` generated with `GROUP_LETTER = "I"`: 2000 rows, 35 columns
(material_id, formula_pretty, band_gap + 32 features), band_gap range 0.50–7.12 eV.
(An instructor-provided example under group letter "B" was used earlier as a format
reference and has since been removed from the repo — never part of this group's
submission.)

## Task 2. Dimensionality Reduction (PCA)

- Split data 70% train / 20% validation / 10% test
- Standardize features (zero mean, unit variance) before PCA
- Fit PCA on the **training set only**
- Choose number of components (K) — justify the choice:
  - Standard criterion (from W3.3 slides): smallest K where cumulative explained variance ratio > threshold T (e.g. 0.9)
  - Song et al. (2010) method cited in the brief — only referenced, not detailed in the slides; would need the original paper
- Interpret components via loadings (which original features dominate each PC)
- Plot selected principal components
- Discuss information loss from the reduction
- Output: `train_reduced_gI.csv`, `validation_reduced_gI.csv`, `test_reduced_gI.csv`

**Status:** In progress — mechanical pipeline (load/split/scale/fit) scaffolded in
`PCA_gI.ipynb`; choice of K and interpretation still to be done by the group. See
`TASK2_PCA_PIPELINE.md`.

## Task 3. Regression Models

All models use the same train/validation/test split, standardized features; hyperparameters tuned on validation only; merge train+validation for final model after tuning; evaluate on test set with RMSE, MAE, R².

**Linear Regression (LR)**
- Consider L2 (ridge) regularisation
- Test polynomial basis function, decide and justify max order

**Neural Network (NN)**
- Choose hidden layer sizes (start small, scale up)
- ReLU hidden activations, softplus output activation (non-negative bandgap)
- Backpropagation training
- L2 regularisation + early stopping

**Hybrid LR + Random Forest**
- LR as baseline prediction
- Random Forest trained on residuals (true − LR prediction)
- Final prediction = LR + RF residual
- Compare residuals of LR vs hybrid to assess benefit

**Status:** Not started.

## Task 4. Model Comparison and Conclusions

- Compare LR, NN, Hybrid on: prediction accuracy, generalisation capability, model transparency
- Ground conclusions in three provided papers:
  - Butler et al., 2018 — ML for molecular and materials science
  - Davies et al., 2019 — Data-driven discovery of photoactive quaternary oxides
  - Horton et al., 2025 — Materials Project as a data platform
- Draw conclusions + suggest further steps for ML in materials science

**Status:** Not started.

## Deliverables Checklist (10 files, ≤50MB total, via QM+)

- [x] `features_gI.csv`
- [ ] `PCA_gI.ipynb` *(scaffolded, K not yet chosen)*
- [ ] `train_reduced_gI.csv`
- [ ] `validation_reduced_gI.csv`
- [ ] `test_reduced_gI.csv`
- [ ] `LR_gI.ipynb`
- [ ] `NN_gI.ipynb`
- [ ] `Hybrid_gI.ipynb`
- [ ] `report_gI.pdf` (max 10 pages, 11pt font, 2cm margins)
- [ ] `presentation_gI.mp4` (max 5 min, 5–10 slides)

## Assessment Weighting (applies to both report and presentation)

| Section | Weight |
|---|---|
| Introduction | 5% |
| Data Preparation (dataset + PCA) | 30% |
| LR / NN / Hybrid modelling | 35% |
| Comparison | 20% |
| Conclusions | 10% |

Report = 25% of module grade · Presentation = 15% of module grade

## Deadline

Due before 24:00 on the Wednesday of Week 13 — confirmed on QM+.

## AI Use Policy (AMBER)

Permitted: brainstorming, organizing, explaining syntax/terminology, debugging, grammar/clarity editing.
Not permitted: making PCA/feature-selection decisions, deciding model structures/hyperparameters, generating full model implementations, doing statistical/performance analysis, doing the model comparison, generating conclusions.
Must declare AI use + tool + purpose on report's front page.
