# DS3000-Project

DS3000 group course project, Fall 2026, Group 03.

## Problem

Predict whether a university student drops out, remains enrolled, or graduates, using information available by the end of the first year (OpenML 46960).

## Dataset and source

- **University Dropout and Academic Success**, OpenML data_id [46960](https://www.openml.org/d/46960).
- Three-class target: Dropout, Enrolled, Graduate.
- Fetched with `sklearn.datasets.fetch_openml(data_id=46960, as_frame=True)` and cached locally. The data is not committed; see [data/README.md](data/README.md).

## Setup

From the repository root:

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
```

## Run order

All executable work lives in one notebook: `DS3000_Project_Group03.ipynb`.

1. Open `DS3000_Project_Group03.ipynb` (Jupyter or VS Code) with the `.venv` kernel.
2. Restart the kernel, then **Run All**. No cell needs to be run by hand or out of order.

The notebook runs top to bottom in this order (the run-order table in Task S3-6 lists each section with its measured time):

| Stage | Sections |
|---|---|
| Top | Project summary, controlled protocol, rubric map |
| Stage 1 | Load, clean and audit; exploratory figures; frozen 60/20/20 split; preprocessing; baselines; Stage 1 test cell; Table 1 |
| Stage 2 | Tree models; MLP; random forest grid search (36 trials); Table 2; model selection (rule S6); checkpoint |
| Stage 3 | Decisions F1–F6; single Stage 3 test cell (Table 4); robustness and failure analysis; MLP on test and k-means; HPO evidence; final conclusions; reproducibility |
| Checks | Smoke tests for Stages 1, 2 and 3 (a few seconds) |

## Expected runtime

Measured in the notebook's run-order cell (Task S3-6): **151 s (2.5 min)** for the committed run. On a slower group member's laptop the same Run All took 476 s (7.9 min). The slow steps in the committed run are the 36-trial random forest grid search (50.3 s), the 1,000-resample test bootstrap (25.0 s), the six seed refits (7.1 s), MLP training (4.1 s) and the ablation refits (2.9 s). Add the one-time dataset download on the first run.

## Using the saved model

`finalist.joblib` is the whole fitted pipeline (preprocessing plus the tuned random forest), so it predicts directly from the 36 cleaned feature columns produced by `load_clean()` in the notebook:

```python
import joblib
model = joblib.load("artifacts/models/finalist.joblib")
predictions = model.predict(X)   # X: DataFrame with the 36 cleaned feature columns -> "Dropout" / "Enrolled" / "Graduate"
```

## Where the outputs live

All paths are relative to the repository root.

| Path | Contents | Written by |
|---|---|---|
| `artifacts/splits/` | Frozen split indices (`idx_train.npy`, `idx_val.npy`, `idx_test.npy`) and `split_meta.json` | Stage 1, Task 3 |
| `artifacts/results/stage1_*.csv` | Table 1 baseline results | Stage 1, Task 6 |
| `artifacts/results/stage2_*.csv` | Table 2 comparison, per-class metrics, the 36 grid-search trials | Stage 2 |
| `artifacts/results/stage3_test_predictions.csv` | Every model's prediction for each of the 885 test students, plus `y_true` | Stage 3 test cell (S3-1) |
| `artifacts/results/stage3_test_comparison.csv` | Table 4: all nine models on test, with bootstrap intervals | S3-1 |
| `artifacts/results/stage3_table5_knob_effects.csv`, `stage3_table6_robustness.csv`, `stage3_table7_slices.csv` | Tables 5, 6 and 7 | S3-4, S3-2 |
| `artifacts/models/finalist.joblib` | The finalist pipeline (about 3 MB), committed so it can be reloaded without re-running the search | Stage 2, Task S2-6 |
| `artifacts/models/finalist_config.json` | The finalist's settings, validation score, seed and library versions | Stage 2, Task S2-6 |

## Final commit hash

Stage 1 demo notebook commit: 538ff738909f5d7770add7d9f1a75315402fab3c

Stage 2 notebook commit: 142b35839bb060b112e49d5f85e60a25ebabf634

Stage 3 final notebook commit: 975fa8da4ef3a09b8e68c22f5b1ef24256c13ab9

## Team

Group 03

| Member |
|---|
| Marcellus Remani |
| Pavle |
| Stephen |
| Aryan |
