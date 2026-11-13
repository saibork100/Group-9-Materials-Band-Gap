# Task 2 – Building `train_reduced_gI.csv`, `validation_reduced_gI.csv`, `test_reduced_gI.csv`

Mechanical pipeline to go from `features_gI.csv` to the three PCA-reduced datasets required for Task 2. The code below shows the *syntax and steps*; the actual choice of K (number of components) and its justification are your group's own decision — not something to outsource.

> ⚠️ Note: use `features_gI.csv` (regenerated with `GROUP_LETTER = "I"`) — not `features_gB.csv`, which is an instructor-provided example sampled under a different group letter and is not part of this group's submission.

## 1. Load and split the data (70/20/10)

```python
import pandas as pd
from sklearn.model_selection import train_test_split

df = pd.read_csv("features_gI.csv")

id_target = ["material_id", "formula_pretty", "band_gap"]
feature_cols = [c for c in df.columns if c not in id_target]

# First split off the test set (10%)
train_val, test = train_test_split(df, test_size=0.10, random_state=42)

# Then split train_val into train (70% of total) and validation (20% of total)
# 20% of total / 90% remaining = 0.2222...
train, val = train_test_split(train_val, test_size=0.2222, random_state=42)

print(len(train), len(val), len(test))  # should roughly be 1400 / 400 / 200
```

## 2. Standardize — fit the scaler on training data only

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_train = scaler.fit_transform(train[feature_cols])   # fit + transform
X_val   = scaler.transform(val[feature_cols])          # transform only
X_test  = scaler.transform(test[feature_cols])         # transform only
```

The scaler's mean/std must come only from the training data, then get *applied* (not re-fit) to validation/test — same data-leakage rule as PCA itself.

## 3. Fit PCA on the training set, inspect explained variance

```python
from sklearn.decomposition import PCA
import matplotlib.pyplot as plt
import numpy as np

pca_full = PCA()  # keep all components for now, just to inspect
pca_full.fit(X_train)

cumvar = np.cumsum(pca_full.explained_variance_ratio_)

plt.plot(range(1, len(cumvar)+1), cumvar, marker='o')
plt.axhline(0.90, color='red', linestyle='--')  # example threshold line
plt.xlabel("Number of components")
plt.ylabel("Cumulative explained variance")
plt.show()
```

This is where **you** look at the plot and decide K — e.g. "component 9 is where we cross 90% variance, so K=9" — and write the justification yourselves.

## 4. Refit PCA with your chosen K, transform all three sets

```python
K = ...  # <- your group's decision, from the scree plot above

pca = PCA(n_components=K)
pca.fit(X_train)

Xtr_reduced = pca.transform(X_train)
Xval_reduced = pca.transform(X_val)
Xtest_reduced = pca.transform(X_test)
```

## 5. Reassemble into dataframes with ID + target, and save

```python
pc_cols = [f"PC{i+1}" for i in range(K)]

def build_reduced_df(ids_target_df, reduced_array):
    reduced_df = pd.DataFrame(reduced_array, columns=pc_cols, index=ids_target_df.index)
    return pd.concat([ids_target_df[["material_id", "band_gap"]], reduced_df], axis=1)

train_reduced = build_reduced_df(train, Xtr_reduced)
val_reduced   = build_reduced_df(val, Xval_reduced)
test_reduced  = build_reduced_df(test, Xtest_reduced)

train_reduced.to_csv("train_reduced_gI.csv", index=False)
val_reduced.to_csv("validation_reduced_gI.csv", index=False)
test_reduced.to_csv("test_reduced_gI.csv", index=False)
```

## What's left for your group to actually decide

- The value of **K** (from the scree plot — pick a threshold, justify it)
- Whether to inspect **loadings** (`pca.components_`) to interpret what each PC represents physically, as the brief requests
- The **information-loss discussion** (how much variance is left out, and whether that matters)

All of this belongs in `PCA_gI.ipynb` — the notebook containing steps 1–5 above plus your group's own analysis, plots, and justification around steps 3–4.
