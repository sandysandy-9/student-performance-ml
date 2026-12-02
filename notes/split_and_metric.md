# Train/test split and metric definition

## Prediction scenario and target

Estimate the student's final Mathematics grade (`G3`) from student information
available before the final examination. The source file is the original
`data/raw/student-mat.csv`, read with pandas using `sep=";"`. `G3` is retained
as the target vector `y`; it is not included in the input matrix `X`.

The CSV has 395 rows and 33 columns. It has no meaningful date, timestamp, or
other time variable, so a chronological split is not possible. The split uses
`train_test_split(test_size=0.20, random_state=42, shuffle=True)` on the
original row indices.

- Training rows: **316**
- Test rows: **79**
- Index overlap: **0**
- Reuse this same split for every later model. Do not resplit between models.

## Feature review and decisions

The 30 candidate student information fields other than `G1`, `G2`, and `G3`
were reviewed individually:

| Field | Decision | Rationale |
|---|---|---|
| `school` | Keep | Student's school; contextual information, not a grade. |
| `sex` | Keep | Student demographic information, not a grade. |
| `age` | Keep | Student age, not a grade. |
| `address` | Keep | Home address type, not a grade. |
| `famsize` | Keep | Family size, not a grade. |
| `Pstatus` | Keep | Parent cohabitation status, not a grade. |
| `Medu` | Keep | Mother's education, not a grade. |
| `Fedu` | Keep | Father's education, not a grade. |
| `Mjob` | Keep | Mother's job category, not a grade. |
| `Fjob` | Keep | Father's job category, not a grade. |
| `reason` | Keep | Reason for choosing the school, not a grade. |
| `guardian` | Keep | Student's guardian, not a grade. |
| `traveltime` | Keep | Home-to-school travel time, not a grade. |
| `studytime` | Keep | Reported weekly study time, not a grade. |
| `failures` | Keep | Number of past class failures; described as prior history, not the current final grade. |
| `schoolsup` | Keep | Extra educational support status, not a grade. |
| `famsup` | Keep | Family educational support status, not a grade. |
| `paid` | Keep | Extra paid classes status, not a grade. |
| `activities` | Keep | Extra-curricular activities status, not a grade. |
| `nursery` | Keep | Prior nursery attendance, not a grade. |
| `higher` | Keep | Stated intention to pursue higher education, not a grade. |
| `internet` | Keep | Internet access at home, not a grade. |
| `romantic` | Keep | Reported relationship status, not a grade. |
| `famrel` | Keep | Reported family relationship quality, not a grade. |
| `freetime` | Keep | Reported free time, not a grade. |
| `goout` | Keep | Reported frequency of going out, not a grade. |
| `Dalc` | Keep | Reported workday alcohol consumption, not a grade. |
| `Walc` | Keep | Reported weekend alcohol consumption, not a grade. |
| `health` | Keep | Reported health status, not a grade. |
| `absences` | Exclude | Accumulated absence count has no timestamp; the CSV cannot establish that its full value was available before the final-exam prediction cutoff. Excluded conservatively to avoid possible post-cutoff information. |

`G1` and `G2` are explicitly excluded from the input features as required:
they are earlier examination grades, and using them would make this
pre-final-exam scenario less meaningful and too directly dependent on grades.
`G3` is the target, never an input.

The dataset does not timestamp when questionnaire/status variables were
collected. Retaining those non-grade fields assumes they would be available
before the final examination; that availability cannot be proven from this
CSV alone. No other variable is directly the target or an examination grade.

## Final selected input features

```text
school, sex, age, address, famsize, Pstatus, Medu, Fedu, Mjob, Fjob, reason,
guardian, traveltime, studytime, failures, schoolsup, famsup, paid, activities,
nursery, higher, internet, romantic, famrel, freetime, goout, Dalc, Walc, health
```

There are **29** selected input features. The notebook asserts that the
selected features, explicit exclusions, and target account for the full input
CSV schema.

## Metric

**MAE (mean absolute error)** is the mean absolute difference between actual
and predicted `G3`; it is measured in G3 grade points, and lower is better.
This is appropriate for a numerical target on a 0–20 scale because errors are
expressed in directly interpretable grade-point units. Absolute values prevent
positive and negative errors from cancelling, and MAE is less dominated by a
few large errors than a squared-error metric.

Step 3 established the split and metric. The Step 4 training-mean benchmark is
documented in `baseline_results.md`; the Step 5 Decision Tree evaluation is
documented in `model_results.md`.
