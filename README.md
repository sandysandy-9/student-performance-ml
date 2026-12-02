# Student Performance Machine Learning Evaluation

Predicting final secondary-school Mathematics grades (`G3`) from pre-final-exam student, family, and school attributes using the official UCI Student Performance dataset.

## Project Overview & Objective

This project evaluates whether non-grade student information collected prior to the final examination can estimate a student's final Mathematics grade (`G3`, on a `0–20` scale) more accurately than a simple training-mean baseline. Using an explicit leakage-prevention design, all earlier examination grades are excluded and all preprocessing, model selection, and error evaluations follow a fixed train/test split.

## Dataset Source & Citation

- **Official UCI Page:** <https://archive.ics.uci.edu/dataset/320/student+performance>
- **Citation:** Cortez, P. (2008). Student Performance [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5TG7T>
- **Analyzed Data:** [`data/raw/student-mat.csv`](data/raw/student-mat.csv) (395 rows × 33 columns, semicolon-separated, 0 missing values, 0 duplicates; raw file preserved unmodified).
- **Retained Companion File:** [`data/raw/student-por.csv`](data/raw/student-por.csv) from the same official UCI archive is retained separately for reference as documented in [`notes/dataset_profile.md`](notes/dataset_profile.md), and was not loaded, combined, or analyzed.

## Target Variable & Feature Selection

- **Target (`y`):** `G3` — final Mathematics grade (`int64`, range `0–20`, full-dataset mean `10.42`, median `11`).
- **Selected Input Features (29 features):**
  `school`, `sex`, `age`, `address`, `famsize`, `Pstatus`, `Medu`, `Fedu`, `Mjob`, `Fjob`, `reason`, `guardian`, `traveltime`, `studytime`, `failures`, `schoolsup`, `famsup`, `paid`, `activities`, `nursery`, `higher`, `internet`, `romantic`, `famrel`, `freetime`, `goout`, `Dalc`, `Walc`, `health`.

### Excluded Features (`G1`, `G2`, and `absences`)

- **`G1` and `G2`:** Earlier period examination grades. They were excluded to preserve a realistic pre-final-exam prediction scenario without relying directly on prior exam scores.
- **`absences`:** Excluded conservatively because the cumulative absence count has no timestamp in the CSV, so it cannot be verified as fully available prior to the final-exam prediction cutoff.

See [`notes/split_and_metric.md`](notes/split_and_metric.md) for the field-by-field feature review.

## Methodology & Train/Test Split

- **Train/Test Split:** Fixed 80/20 split using `train_test_split(test_size=0.20, random_state=42, shuffle=True)` on the original row indices:
  - **Training set:** 316 rows
  - **Test set:** 79 rows
  - **Index overlap:** 0 (same split reused identically across every step)
- **Evaluation Metric:** Mean Absolute Error (**MAE**) in `G3` grade points (lower is better).
- **Preprocessing Pipeline:** `ColumnTransformer` applying `SimpleImputer(strategy="most_frequent")` + `OneHotEncoder(handle_unknown="ignore")` to categorical features and `SimpleImputer(strategy="median")` (or passthrough in the Step 5 tree) to numerical features, fit strictly on training folds/data.
- **Baseline & Model Comparison:**
  1. **Mean Baseline:** Predicts the training-set target mean (`10.325949367088608`) for every test record.
  2. **Decision Tree:** `DecisionTreeRegressor(random_state=42)` (default remaining parameters).
  3. **Linear Regression:** `LinearRegression()` compared against the Decision Tree using **5-fold training-only cross-validation** (`X_train`/`y_train` only; 0 test rows used during selection). Linear Regression achieved the lower mean CV MAE (`3.5440801711309518` vs. `4.627728174603175`) and was refit on all 316 training rows for a single held-out test evaluation.

## Results

| Model | Test MAE |
|---|---:|
| Mean baseline | 3.64585002403461 |
| Decision Tree | 4.632911392405063 |
| Linear Regression | 3.342625098892405 |

- **Linear Regression** improved on the mean baseline by approximately **8.32%** (reducing test MAE by `0.303224925142205` G3 grade points).
- **Decision Tree** did **not** beat the baseline (increasing test MAE by `0.987061368370453` G3 grade points, or `-27.07%` relative to the baseline).
- Training-only 5-fold cross-validation MAEs: Linear Regression mean `3.5440801711309518` (std `0.2240001990288889`), Decision Tree mean `4.627728174603175` (std `0.35830807767086054`). CV scores reflect training-fold performance only, not test performance, and no hyperparameter tuning was performed.

![Test MAE comparison: Mean baseline, Decision Tree, and Selected Linear Regression](outputs/baseline_vs_decision_tree_mae.png)

## Project Artifacts & Documentation

- **Analysis Notebook:** [`notebooks/student_performance_analysis.ipynb`](notebooks/student_performance_analysis.ipynb)
- **Final Report (Markdown):** [`reports/final_submission.md`](reports/final_submission.md)
- **Final Report (PDF):** [`reports/student_performance_analysis.pdf`](reports/student_performance_analysis.pdf)
- **Submission Checklist:** [`reports/submission_checklist.md`](reports/submission_checklist.md)
- **Comparison Chart:** [`outputs/baseline_vs_decision_tree_mae.png`](outputs/baseline_vs_decision_tree_mae.png)
- **Methodology & Results Notes:**
  - [`notes/dataset_profile.md`](notes/dataset_profile.md)
  - [`notes/split_and_metric.md`](notes/split_and_metric.md)
  - [`notes/baseline_results.md`](notes/baseline_results.md)
  - [`notes/model_results.md`](notes/model_results.md)
  - [`notes/advanced_comparison.md`](notes/advanced_comparison.md)

## Setup & Running the Notebook

Core numerical libraries (`pandas==2.2.2`, `numpy==1.26.4`, `scikit-learn==1.4.2`, `scipy==1.13.1`) are pinned in [`requirements.txt`](requirements.txt) to reproduce the exact validated metrics.

### 1. Create a virtual environment and install dependencies

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### 2. Open and run the notebook

```bash
jupyter notebook notebooks/student_performance_analysis.ipynb
```

Run all cells from top to bottom. Keep the `random_state=42` split, 29-feature selection, and held-out test indices unchanged to reproduce the reported results.

## Limitations & Responsible Use

- **Small, fixed sample:** Results are based on a single 316/79 train/test split of 395 students from two Portuguese secondary schools and do not prove causation or universal generalization to other cohorts or regions.
- **Undocumented questionnaire timing:** The dataset does not timestamp when student/family questionnaire variables were recorded; pre-exam availability of those inputs is an operational assumption rather than a timestamped guarantee.
- **Coefficient instability:** Full one-hot encoding alongside a fitted linear intercept introduces collinearity, making individual Linear Regression coefficient magnitudes numerically unstable; coefficient rankings in the notebook and notes are descriptive only and must not be interpreted as causal importance.
- **Responsible use:** This experiment is for educational and methodological evaluation only and should not be used to make high-stakes or automated academic decisions about individual students.
