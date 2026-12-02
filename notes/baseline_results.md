# Step 4: training-mean baseline results

## Result

- Training target mean (`G3`, `y_train` only): **10.325949367088608 grade points**
- Baseline test MAE: **3.64585002403461 G3 grade points**
- Test sample count: **79**
- Metric: mean absolute error in G3 grade points; lower is better.

The mean is calculated exclusively from the 316 training targets. That single
value is repeated for each of the 79 test observations. The baseline
benchmark a later learned model must beat is a lower test MAE than
`3.64585002403461` on the same approved test observations.

## Reproducibility and validation

The original `data/raw/student-mat.csv` was read with `sep=";"`. The Step 3
feature selection was reused exactly: the 29 documented input features, with
`G1`, `G2`, and `absences` excluded, and `G3` kept separate as the target.
The split was recreated with `train_test_split(test_size=0.20,
random_state=42, shuffle=True)`.

Validation passed:

- Training/test row counts are **316 / 79**.
- Prediction count is **79**.
- All baseline predictions equal the training-target mean.
- Training and test indices have no overlap.
- The test target and test features both have the approved test indices in
  their original split order.
- The baseline prediction value is computed from `y_train` only; `y_test` is
  used only as the reference to `mean_absolute_error`.

At the end of Step 4, no Decision Tree or Linear Regression had been trained
and no parameters had been tuned. The Step 5 and Step 7 model results are
recorded separately in `model_results.md` and `advanced_comparison.md`. No raw
dataset file was modified.
