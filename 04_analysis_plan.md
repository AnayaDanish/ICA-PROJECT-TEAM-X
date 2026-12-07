# Analysis Plan

## Questions

1. How do male and female unemployment rates differ across the provinces of Pakistan?
2. How does the gender employment gap vary between rural, urban, and all areas?
3. Which provinces have the highest and lowest male and female unemployment rates?
4. How do male and female labour-force participation rates and employment-to-population ratios compare?
5. How do employment patterns differ between males and females across agriculture, industry, and services?

## Planned steps

1. Load the CSV file using pandas and inspect its shape, columns, and data types.
2. Check missing values, duplicate records, non-numeric entries, and unusual values.
3. Clean the numerical columns (`Total`, `Male`, and `Female`) and convert them into appropriate numeric data types.
4. Filter the dataset by relevant indicators, including `Unemployment Rate (%)`, `Employed`, `Unemployed`, `Refined Participation Rate (%)`, and `Employment to Population Ratio (%)`.
5. Compare male and female unemployment rates across provinces.
6. Group the results by `Area Type` to examine differences between rural, urban, and all areas.
7. Calculate and compare gender gaps using the male and female values for relevant indicators.
8. Examine employment patterns in agriculture, industry, and services.
9. Create suitable bar charts and other visualisations to compare gender-based employment patterns.
10. Explain the key findings and discuss the limitations of the dataset.

## Interpretation rules

- Use the actual Kaggle dataset and its recorded employment indicators when presenting results.
- Distinguish between population counts, percentages, rates, and average working hours.
- Do not treat the `Total` column as an average of the male and female values.
- Do not claim that gender or geographical area causes employment differences.
- Do not generalise beyond the provinces, districts, and areas represented in the dataset.
- Check unusual or surprising results against the original rows before interpreting them.
- Clearly explain any missing, non-numeric, or duplicate records and the decisions made during data cleaning.
- Base recommendations on the findings rather than unsupported assumptions.