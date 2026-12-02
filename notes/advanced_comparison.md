# Step 7: training-only cross-validation comparison

## Experiment design

The original `data/raw/student-mat.csv` was read with `sep=";"`. The approved
29-feature selection, target `G3`, and `train_test_split(test_size=0.20,
random_state=42, shuffle=True)` were reused unchanged:

- Training rows: **316**
- Test rows: **79**
- Train/test index overlap: **0**
- Original test indices preserved, in original split order.

Both pipelines use the same `ColumnTransformer`: categorical columns receive
`SimpleImputer(strategy="most_frequent")` followed by
`OneHotEncoder(handle_unknown="ignore")`; numerical columns receive
`SimpleImputer(strategy="median")`.

The compared estimators use default parameters except for the required
`DecisionTreeRegressor(random_state=42)`:

- Decision Tree regression
- Linear Regression

Five-fold cross-validation used `scoring="neg_mean_absolute_error"` on
`X_train` and `y_train` only. Scores below are converted back to positive MAE
in G3 grade points. Standard deviations are population standard deviations
(`ddof=0`). No test observations were passed to cross-validation.

## Cross-validation results

### Decision Tree

- Fold MAEs: **[5.265625, 4.523809523809524, 4.4603174603174605,
  4.698412698412699, 4.190476190476191]**
- Mean CV MAE: **4.627728174603175 G3 grade points**
- CV MAE standard deviation: **0.35830807767086054 G3 grade points**

### Linear Regression

- Fold MAEs: **[3.59521484375, 3.1910652281746033, 3.847687251984127,
  3.6686507936507935, 3.417782738095238]**
- Mean CV MAE: **3.5440801711309518 G3 grade points**
- CV MAE standard deviation: **0.2240001990288889 G3 grade points**

Linear Regression had the lower mean cross-validation MAE and was selected.
This model choice was made using training folds only, before evaluating the
held-out test set. The CV scores are training-only estimates, not test scores.
No hyperparameter tuning was performed.

## One final evaluation on the unchanged test set

The selected Linear Regression pipeline was fitted on all 316 training
observations and evaluated once on the same 79 approved test observations.
All final predictions correspond to the original approved test indices.

- Selected Linear Regression test MAE: **3.342625098892405 G3 grade points**
- Fixed Step 4 baseline test MAE: **3.64585002403461 G3 grade points**
- Original Step 5 Decision Tree test MAE: **4.632911392405063 G3 grade points**
- Difference from baseline (selected model minus baseline):
  **-0.303224925142205 G3 grade points**; the selected model's test MAE is
  lower.
- Difference from original Decision Tree (selected model minus Step 5 tree):
  **-1.290286293512658 G3 grade points**.

The baseline and Step 5 Decision Tree values are preserved as previously
recorded. The test score was not used for model selection.

## Ten largest absolute prediction errors

Listed in descending absolute-error order. Predictions and errors are shown to
six decimal places as displayed by the notebook.

| Original test row index | Actual G3 | Predicted G3 | Absolute error |
|---:|---:|---:|---:|
| 140 | 0 | 10.799316 | 10.799316 |
| 316 | 0 | 10.710449 | 10.710449 |
| 157 | 10 | 0.111816 | 9.888184 |
| 334 | 0 | 9.563965 | 9.563965 |
| 168 | 0 | 9.312988 | 9.312988 |
| 78 | 10 | 2.350098 | 7.649902 |
| 182 | 17 | 9.417725 | 7.582275 |
| 82 | 6 | 12.740723 | 6.740723 |
| 137 | 0 | 5.920410 | 5.920410 |
| 177 | 6 | 11.899902 | 5.899902 |

## Mapped input-column ranking

The selected model was Linear Regression. The notebook ranks source input
columns by the sum of absolute coefficients across that source column's
encoded features. These are **absolute coefficient magnitudes, not causal
importance**.

| Rank | Source feature | Aggregated absolute coefficient magnitude (displayed) |
|---:|---|---:|
| 1 | `sex` | 5.673628e+13 |
| 2 | `reason` | 3.665066e+13 |
| 3 | `address` | 3.661075e+13 |
| 4 | `Pstatus` | 3.356352e+13 |
| 5 | `Fjob` | 2.484650e+13 |
| 6 | `schoolsup` | 2.337056e+13 |
| 7 | `famsize` | 2.201522e+13 |
| 8 | `higher` | 2.093331e+13 |
| 9 | `nursery` | 1.546135e+13 |
| 10 | `guardian` | 1.517435e+13 |

The large magnitudes should be interpreted cautiously: full one-hot encoding
with a fitted intercept introduces redundant columns, so individual
least-squares coefficients can be numerically unstable. They are reported
only as requested descriptive coefficient magnitudes and do not imply
causation or reliable feature effects.

## Validation and integrity

The final clean-kernel reproduction used Python 3.11.18, pandas 2.2.2,
NumPy 1.26.4, SciPy 1.13.1, and scikit-learn 1.4.2 in the project-local
`.venv`. Using newer unpinned numerical packages initially caused small
Linear Regression CV and test-score differences; restoring the versions from
the earlier verified experiment reproduced the approved values exactly.
Those four numerical dependencies are pinned in `requirements.txt`.

- Cross-validation call received `X_train`/`y_train` only; no test rows were
  included in folds.
- The model was chosen by training-only mean CV MAE.
- Only the selected pipeline was fitted on the complete training partition
  for the final test evaluation.
- Final prediction count: **79**; indices match the approved test split.
- The fixed baseline and original Step 5 Decision Tree test results are
  asserted unchanged in the notebook.
- Original raw CSV SHA-256 remains
  `E47F9EE225E1EE6E69B7564E6DAC7123E80B8486677FE111F351964CEF5DEC80`.
- No hyperparameter tuning or additional model was used.
