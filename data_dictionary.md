# Data Dictionary

## Dataset Information

- Region: Dhaka Division, Bangladesh
- Period: January 2022 to December 2024
- Original records: 1096
- Cleaned monthly records: 36
- Number of columns: 5
- Source: Mendeley Data
- URL: https://data.mendeley.com/datasets/z5mvwrfgsz/1

## Column Description

| Column | Data Type | Unit | Description |
|---|---|---|---|
| Date | Date | YYYY-MM-DD | First day of each month |
| Temperature | Float | Celsius | Monthly average temperature |
| Rainfall | Float | mm | Total monthly rainfall |
| Humidity | Float | Percentage | Monthly average humidity |
| Dengue_Cases | Integer | Cases | Total monthly dengue cases |

## Data Preprocessing

- Selected relevant columns.
- Removed missing values and duplicate records.
- Converted dates into standard format.
- Aggregated daily records into monthly records.
- Verified completeness of monthly records.

## Data Splitting

- Training: 2022-2023 (24 records)
- Testing: 2024 (12 records)