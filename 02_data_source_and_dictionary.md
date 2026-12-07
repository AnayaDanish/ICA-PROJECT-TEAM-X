# Data Source and Data Dictionary

## Dataset provenance
- **File:** `GenderBasedEmploymentInPakistan(1).csv`
- **Collection period:** 2023
- **Source:** Kaggle
- **Source URL:** https://www.kaggle.com/datasets/mabdullahsajid/pakistan-employment-dataset-2023?resource=download
- **License/permission:** Database: allowed
- **Important:** This dataset is used to analyse gender-based employment patterns in Pakistan. Kaggle is the platform from which the dataset was obtained.

## Data dictionary

| Field | Meaning | Type | Unit / allowed values |
|---|---|---|---|
| `Province` | Province where the employment data was recorded | Categorical | Balochistan, KPK, Punjab, Sindh |
| `Division` | Division within the province | Categorical | Division names |
| `District` | District within the division | Categorical | District names |
| `Indicator` | Employment, unemployment, population, or labour-force measure being reported | Categorical | 20 different indicators |
| `Area Type` | Geographical area classification | Categorical | Rural, Urban, All Areas |
| `Total` | Total reported value for the selected indicator | Numeric | Counts or percentages, depending on indicator |
| `Male` | Reported value for males | Numeric | Counts or percentages, depending on indicator |
| `Female` | Reported value for females | Numeric | Counts or percentages, depending on indicator |

## Data handling

The dataset contains aggregated employment and labour-force statistics for different provinces, divisions, districts, and area types in Pakistan.

The analysis focuses on comparing male and female employment patterns using indicators such as employed population, unemployed population, unemployment rate, and labour-force participation rate.

The dataset is inspected and prepared using Python before analysis. Missing or unusual values, including entries represented by a dash (-), are checked during data preparation.

The numerical values are interpreted according to the selected indicator, as some represent population counts while others represent percentages. No unsupported conclusions about the causes of gender-based employment differences are made.