# Dataset profile: Student Performance (Mathematics)

## Source and selected file

- Official UCI page: <https://archive.ics.uci.edu/dataset/320/student+performance>
- Citation: Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine
  Learning Repository. <https://doi.org/10.24432/C5TG7T>.
- Selected original: `data/raw/student-mat.csv` (Mathematics)
- Also downloaded from the same official archive: `data/raw/student-por.csv`.
  It is retained separately and was not loaded, combined, or analyzed.
- UCI describes student achievement in two Portuguese secondary schools.
- CSV parsed with pandas using the source's semicolon delimiter. No data was
  cleaned, transformed, or overwritten.
- Original Mathematics CSV size: 56,993 bytes.
- SHA-256: `E47F9EE225E1EE6E69B7564E6DAC7123E80B8486677FE111F351964CEF5DEC80`

## Structure and integrity checks

- Shape: **395 rows × 33 columns**
- Columns, in source order: `school`, `sex`, `age`, `address`, `famsize`,
  `Pstatus`, `Medu`, `Fedu`, `Mjob`, `Fjob`, `reason`, `guardian`,
  `traveltime`, `studytime`, `failures`, `schoolsup`, `famsup`, `paid`,
  `activities`, `nursery`, `higher`, `internet`, `romantic`, `famrel`,
  `freetime`, `goout`, `Dalc`, `Walc`, `health`, `absences`, `G1`, `G2`, `G3`
- `object` columns: `school`, `sex`, `address`, `famsize`, `Pstatus`, `Mjob`,
  `Fjob`, `reason`, `guardian`, `schoolsup`, `famsup`, `paid`, `activities`,
  `nursery`, `higher`, `internet`, `romantic`
- `int64` columns: `age`, `Medu`, `Fedu`, `traveltime`, `studytime`,
  `failures`, `famrel`, `freetime`, `goout`, `Dalc`, `Walc`, `health`,
  `absences`, `G1`, `G2`, `G3`
- Missing values: **0 in every column**
- Duplicate records: **0**

## Target verification: `G3`

- Present: yes
- Parsed type: `int64` (numeric)
- Non-missing: **395 / 395 (100%)**
- Missing: **0**
- Range: **0 to 20**
- Mean: **10.415189873417722**
- Median: **11**

### Observed value counts

| G3 | Count |
|---:|---:|
| 0 | 38 |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 1 |
| 5 | 7 |
| 6 | 15 |
| 7 | 9 |
| 8 | 32 |
| 9 | 28 |
| 10 | 56 |
| 11 | 47 |
| 12 | 31 |
| 13 | 31 |
| 14 | 27 |
| 15 | 33 |
| 16 | 16 |
| 17 | 6 |
| 18 | 12 |
| 19 | 5 |
| 20 | 1 |

These are descriptive verification results from Step 2. At that stage, no
cleaning, model fitting, predictions, baseline, train/test split, or test
scores had been calculated. Later steps and their results are documented
separately.
