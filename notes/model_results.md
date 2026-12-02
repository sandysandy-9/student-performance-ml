# Step 5: Decision Tree evaluation

## Result

- Model: `DecisionTreeRegressor(random_state=42)` with all other estimator
  parameters left at their scikit-learn defaults.
- Training rows: **316**
- Test rows: **79**
- Decision Tree test MAE: **4.632911392405063 G3 grade points**
- Fixed baseline test MAE: **3.64585002403461 G3 grade points**
- MAE change (model MAE minus baseline MAE): **0.987061368370453 grade
  points**, a deterioration.
- Percentage improvement, `(baseline MAE - model MAE) / baseline MAE * 100`:
  **-27.07355930341151%**. The negative value indicates deterioration.
- Beat the baseline: **No**.

## Pipeline and evaluation procedure

The original `data/raw/student-mat.csv` was read with `sep=";"`. The Step 3
feature selection and Step 4 split were recreated exactly: `G3` remained the
target, the approved 29 features were used, `G1`, `G2`, and `absences` were
excluded, and `train_test_split(test_size=0.20, random_state=42, shuffle=True)`
produced the same 316/79 rows.

The pipeline uses a `ColumnTransformer` with:

- 17 categorical columns: most-frequent imputation followed by
  `OneHotEncoder(handle_unknown="ignore")`.
- 12 numerical columns: passed through unchanged. The verified source has no
  missing values.
- `DecisionTreeRegressor(random_state=42)`; no hyperparameter tuning.

The complete pipeline was fit with `X_train` and `y_train` only, then used to
predict `X_test`. `mean_absolute_error` evaluated those predictions against
`y_test` in the same fixed test-index order. No test observations were passed
to fitting or preprocessing, and the test result was not used to tune or select
the model.

## Validation

Assertions passed for the 316/79 split, target exclusion, zero train/test
index overlap, 79 predictions, the 316-observation tree root training count,
the approved test indices, and the unchanged training mean
`10.325949367088608` and baseline MAE `3.64585002403461`.

The notebook's relevant cells were executed and the values above matched
their outputs. The raw CSV files were not modified. No Linear Regression was
trained.
