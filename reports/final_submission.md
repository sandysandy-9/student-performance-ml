# 1. What I did

I evaluated whether student information available before the final examination can estimate the Mathematics final grade, `G3`. I used the official UCI Student Performance Mathematics file (`student-mat.csv`), retaining the raw source unchanged. The dataset describes Mathematics achievement and student, family, social, and school information from two Portuguese secondary schools. Citation: Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5TG7T>. Dataset: <https://archive.ics.uci.edu/dataset/320/student+performance>.

The 395 records were split into 316 training and 79 test records with `train_test_split(test_size=0.20, random_state=42)`. `G3` was the target. The 29 selected inputs were `school`, `sex`, `age`, `address`, `famsize`, `Pstatus`, `Medu`, `Fedu`, `Mjob`, `Fjob`, `reason`, `guardian`, `traveltime`, `studytime`, `failures`, `schoolsup`, `famsup`, `paid`, `activities`, `nursery`, `higher`, `internet`, `romantic`, `famrel`, `freetime`, `goout`, `Dalc`, `Walc`, and `health`. I excluded `G1` and `G2` as earlier exam grades and excluded `absences` because its cumulative value has no timestamp to establish availability at prediction time.

# 2. Steps

### Step 1 — Setup

Created the isolated experiment folder, requirements, README, and notebook.

### Step 2 — Dataset verification

Downloaded the official archive files, selected Mathematics only, and verified its CSV: 395 rows, 33 columns, numeric `G3` from 0 to 20, and no missing values or duplicate rows.

### Step 3 — Split and metric

Recorded the pre-exam scenario, feature decisions, fixed split, and MAE in G3 grade points; lower is better.

### Step 4 — Mean baseline

Used only training targets for the mean, `10.325949367088608`; its constant predictions gave test MAE `3.64585002403461`.

### Step 5 — Decision Tree

Fit `DecisionTreeRegressor(random_state=42)` on training data; its test MAE, `4.632911392405063`, was worse than baseline.

### Step 6 — Interpretation and chart

Charted both exact MAEs and showed lower is better ([chart](../outputs/baseline_vs_decision_tree_mae.png)).

### Step 7 — Cross-validation comparison

Used five-fold training-only CV to select by mean MAE, then evaluated the selected pipeline once on the held-out test set.

### Step 8 — Finalization

Reviewed the notebook and evidence, recorded limitations, and prepared this report and checklist.

# 3. Results

| Model/result | Mean 5-fold CV MAE (training only) | Held-out test MAE |
|---|---:|---:|
| Mean baseline | — | 3.64585002403461 |
| Original Decision Tree | 4.627728174603175 | 4.632911392405063 |
| Selected Linear Regression | 3.5440801711309518 | 3.342625098892405 |

Fold MAEs and standard deviations are in `notes/advanced_comparison.md`. CV estimates training-fold performance, not test performance. Linear Regression was selected before test evaluation because its mean CV MAE was lower than the Tree’s; its held-out test MAE was also lower than the baseline and original Tree.

# 4. Advanced · semester 5 and above only

Pipelines used most-frequent imputation and one-hot encoding for categorical columns, plus median imputation for numerical columns. Linear Regression was refit on all 316 training rows. The advanced note records its ten largest absolute test errors and mapped coefficient magnitudes. These are descriptive, not causal importance; full one-hot encoding with an intercept can make coefficient magnitudes numerically unstable.

# 5. What I learned and what I'd change

A baseline is essential: the first Decision Tree did not beat it, while training-only cross-validation favored Linear Regression. This result for these models and this fixed split proves neither causation nor performance for all students. Questionnaire collection and cumulative absences are not timestamped, limiting confidence that all inputs were available before the prediction cutoff. I would seek time-stamped, independent data and use a pre-specified validation design before making broader claims; I would keep the test set out of model selection.

### AI explanation — evidence-checked

- The task predicts the final Mathematics grade `G3` from the approved student-information features. [MATCHES]
- The mean baseline repeats the training-target mean as a simple reference for every test record. [MATCHES]
- The Decision Tree's test MAE exceeded the baseline on this split, but the experiment does not identify why. [MATCHES]
- Five-fold cross-validation on training records selected Linear Regression because it had the lower mean CV MAE. [MATCHES]
- CV results are training-fold estimates, whereas the selected pipeline's final MAE was measured separately on the held-out test set. [MATCHES]
- The final test MAE is evidence for this fixed test set only; it does not prove causation or generalization to all students. [MATCHES]
- The dataset is small, and questionnaire timing is undocumented, so the pre-exam availability of those fields remains an assumption. [PARTIALLY MATCHES]

# 6. AI-use note

The notebook includes a transparent, evidence-labeled explanation of the actual experiment; it is not attributed to an unknown AI source. Existing result-interpretation sentences were individually checked against the recorded evidence.

AI-use note: Copilot SDK in VS Code assisted with notebook scaffolding, analysis code, documentation, and report drafting; Python with pandas, scikit-learn, and Matplotlib produced the measured outputs. I independently checked the executed notebook outputs, split counts and indices, result values against the notes, chart file, and original dataset SHA-256.
