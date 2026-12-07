# Data Quality Log

## File inspected
`GenderBasedEmploymentInPakistan(1).csv` — 4,730 rows and 8 columns.

## Checks and results

| Check | Method / rule | Example result | Decision |
|---|---|---|---|
| Row and column count | Inspect shape | 4,730 rows, 8 columns | Recorded |
| Missing values | Count nulls by column | 0 missing values in every column | No imputation needed |
| Duplicate records | Check duplicate rows | 24 duplicate rows identified | Flagged for review before removal |
| Duplicate IDs | Check for unique identifiers | No unique ID column is available | Not applicable |
| Data types | Inspect column data types | Five categorical columns and three numerical columns stored as text (`object`) | Numerical columns need conversion |
| Non-numeric values | Check `Total`, `Male`, and `Female` | Dashes (`-`) and two dots (`.`) found in the numerical columns | Investigate and handle before analysis |
| Plausible ranges | Check numerical values for negative entries | No negative values found among the successfully converted numerical entries | Accepted provisionally |
| Units | Check the meaning of each indicator | Values include population counts, rates, percentages, and average working hours | Interpret according to the indicator |

## Cleaning decisions

No records were removed at the initial inspection stage. The 24 duplicate rows were identified and flagged for further review before deciding whether to remove them.

The numerical columns (`Total`, `Male`, and `Female`) were found to contain non-numeric entries such as dashes and dots. These need to be handled before converting the columns into numerical data types.

No missing-value imputation was required because the dataset contained no blank or null values.

## Remaining concerns

The dataset contains aggregated employment and labour-force statistics rather than individual-level records. Some numerical values are recorded as dashes or dots, and duplicate rows require further investigation.

The dataset includes different indicators measured in different units, so counts, percentages, rates, and average working hours must not be interpreted in the same way. The analysis is limited to the information available in the dataset and should not be used to make unsupported claims about the causes of gender-based employment differences.
