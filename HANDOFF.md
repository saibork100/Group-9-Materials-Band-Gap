# Handoff — MBG Group I

## Goal

Started as: make Task 1 reproduce `features_gI.csv`, then build Task 2's PCA pipeline
as far as possible without making the group's own methodological decisions. Has since
grown into a broader merge: pulling in teammates' Task 3 work (Linear Regression,
Neural Network) from separately-uploaded notebooks, splitting a combined notebook back
into per-task deliverable files, and fixing cross-notebook consistency bugs as they
surface. The user is the group's Task 2 (PCA) lead; scope is Task 1 (dependency),
Task 2, and light integration/debugging help across Task 3 notebooks — not making
Task 3's modeling decisions, which belong to the teammates who own LR/NN/Hybrid.

## Current state

- **Task 1 — done.** `features_gI.csv`: 2000 rows, 35 columns (material_id,
  formula_pretty, band_gap + 32 features), band_gap range 0.50–7.12 eV.
- `features_gB.csv` (instructor example) — removed, was reference-only.
- **Task 2 (`PCA_gI.ipynb`) — in flux, needs re-running.** This file has gone through
  two different implementations:
  1. An earlier self-built pipeline (load → split → scale → full PCA → scree plot →
     project onto `K=16` components → save `train/validation/test_reduced_gI.csv`
     with `material_id, band_gap, PC1...PC16`). The user ran this themselves and it's
     what actually produced the `*_reduced_gI.csv` files **currently on disk**.
  2. Just replaced (per explicit user instruction) with Part III extracted verbatim
     from a teammate's `BandGapMLProject (3).ipynb`: fixed `K=7`, selects the top 24
     raw Magpie features by summed PC-loading score (not a PC-space projection), and
     its `train_reduced`/`validation_reduced`/`test_reduced` **do not include
     `material_id` at all**.
  **Net effect: the CSVs on disk right now (PC1...PC16 format) do not match what the
  current `PCA_gI.ipynb` code would produce if run.** Nobody has re-run the new
  version yet. See Next steps.
- **Task 3 — Linear Regression (`LR_gI.ipynb`), new.** Extracted verbatim from the
  teammate's `BandGapMLProject (3).ipynb` Part IV (baseline LR → Ridge/L2 alpha sweep
  → polynomial degree 2/3 → final Ridge model → test-set RMSE/MAE/R²). Only change: a
  loader cell added at the top reading `train/validation/test_reduced_gI.csv` from
  disk, instead of relying on in-memory variables from a preceding PCA section.
  **Worth a look:** one cell (`alphas_poly3` / `rmse_poly3`) assigns the RMSE values
  as a literal hardcoded list rather than computing them from the model — not changed
  during extraction, just flagging it as something to check with whoever wrote it.
- **Task 3 — Neural Network (`Neural Network Code.ipynb`).** Added by teammates
  (`NN_gI.ipynb` → deleted → replaced with `Neural Network Code.ipynb`). Had two bugs,
  both fixed:
  1. Referenced `train_reduced_gI_1.csv` etc. (wrong filename, `_1` suffix) — teammate
     fixed this themselves before the next issue surfaced.
  2. `X_train = train.drop(columns="band_gap").values` left `material_id` (a string
     column) in the feature matrix, crashing `StandardScaler.fit` with
     `ValueError: could not convert string to float: 'mp-676167'`. Fixed by dropping
     `material_id` too — made it conditional
     (`[c for c in ["material_id","band_gap"] if c in train.columns]`) so it works
     regardless of which PCA method's output format it's pointed at.
- **Original combined notebook situation, now messy — needs the user's attention:**
  - The very first monolithic notebook (`BandGapMLProject (1).ipynb` → renamed
    `BandGapMLProject.ipynb`, Parts I–III only) was deleted per user request
    (`git rm`, staged).
  - A teammate's `BandGapMLProject (3).ipynb` (Parts I–IV, including the PCA and LR
    sections that just got extracted above) appears to have been renamed to
    `BandGapMLProject.ipynb` as well (same file size, 972325 bytes) — likely just from
    opening/saving it in the IDE, not intentional data loss, but it means there's again
    a file at that path and it hasn't been explicitly addressed whether it should stay,
    be deleted now that its content lives in `PCA_gI.ipynb`/`LR_gI.ipynb`, or be kept
    as the canonical combined record.
- The notebook(s) also previously had a real, hardcoded Materials Project API key —
  fixed (replaced with `os.environ["MP_API_KEY"]`) in both `BandGapMLProject.ipynb`
  (original) and `BandGapMLProject (3).ipynb` before either was deleted/renamed.
  Double-checked: the current `BandGapMLProject.ipynb` (post-rename) still reads from
  `os.environ["MP_API_KEY"]`, key not reintroduced.
- `Task 2 Dimensionality reduction using PCA.ipynb` (an earlier, now-superseded
  extraction attempt) was deleted several steps ago.

## Active files

- `features_gI.csv` — Task 1 deliverable, done.
- `PCA_gI.ipynb` — Task 2, just overwritten with the old K=7/M=24 method; **not yet
  re-run**, so repo's `*_reduced_gI.csv` don't match its current code.
- `LR_gI.ipynb` — Task 3 LR, new, self-contained, not yet re-verified end-to-end.
- `Neural Network Code.ipynb` — Task 3 NN, column-drop bug fixed, not yet re-verified.
- `train_reduced_gI.csv`, `validation_reduced_gI.csv`, `test_reduced_gI.csv` — on disk
  in the **K=16 PC-projection format** (stale relative to the new `PCA_gI.ipynb`).
- `BandGapMLProject.ipynb` — currently the renamed teammate's combined notebook
  (Parts I–IV); status/intent unclear, see above.
- `TASK_STRUCTURE.md`, `TASK2_PCA_PIPELINE.md`, `README.md` — reference docs; **not
  yet updated** for the Task 3 files or the PCA method swap-back (stale in places).
- `.gitignore` — in place.

## Changes made (this session)

- Removed original monolithic `BandGapMLProject.ipynb` (`git rm`, staged).
- Extracted Part III (PCA) and Part IV (Linear Regression) from teammate's
  `BandGapMLProject (3).ipynb` into standalone `PCA_gI.ipynb` (overwritten) and new
  `LR_gI.ipynb`, each with a disk-loading preamble cell added; underlying logic left
  verbatim per the user's explicit instruction not to change the computed output.
- Made `Neural Network Code.ipynb`'s feature-column dropping defensive to whether
  `material_id` is present.
- None of the above has been committed or pushed yet.

## Failed attempts / known friction (carried over, still relevant)

- This environment's Bash tool is broken (`fork: retry: Resource temporarily
  unavailable`) — use PowerShell for all shell commands.
- `git commit -m @'...'@` (PowerShell here-string) has intermittently mis-parsed
  messages containing certain punctuation, splitting them into bogus pathspec
  arguments. Workaround: write the message to a file and use `git commit -F <file>`.
- Materials Project API queries can hit `429 Too Many Requests` under load (seen
  during the original Task 1 extraction) — no retry/backoff logic has been added.

## Next steps

1. **Resolve the PCA/CSV mismatch** — either re-run the new `PCA_gI.ipynb` (K=7/M=24
   method) to regenerate `train/validation/test_reduced_gI.csv` so they match its code,
   or decide that method isn't actually what the group wants and revisit. This blocks
   `LR_gI.ipynb` and `Neural Network Code.ipynb` from being verified against real,
   consistent data.
2. Re-run `LR_gI.ipynb` and `Neural Network Code.ipynb` end-to-end once the CSVs are
   consistent; double check the hardcoded `rmse_poly3` list in `LR_gI.ipynb` with
   whoever wrote it.
3. Decide what happens to `BandGapMLProject.ipynb` (the renamed teammate combined
   notebook) now that its PCA/LR sections live elsewhere — keep, trim, or delete.
4. Update `README.md` / `TASK_STRUCTURE.md` / `TASK2_PCA_PIPELINE.md` to reflect the
   Task 3 files and the PCA method actually in use.
5. Commit and push once the above is sorted — nothing from this session is pushed yet.
6. Still open: rotating the Materials Project API key (now committed to history at
   least twice); Hybrid LR+RF notebook; Task 4 comparison/conclusions; report and
   presentation.
