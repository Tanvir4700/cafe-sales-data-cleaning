# Cafe Sales Dataset Cleaning

A data-cleaning project focused on investigating, recovering, and validating messy transaction data using Python and Pandas.

## Project Overview

This project demonstrates a structured data-cleaning workflow applied to a cafe sales training dataset containing **10,000 records and 8 columns**.

The dataset included missing values, non-standard placeholders, and incomplete transaction details. The objective was to improve data quality while preserving the original records and avoiding unsupported assumptions.

Rather than blindly filling or deleting missing values, each issue was investigated and handled according to the evidence available in the dataset.

## Objectives

- Investigate the dataset's structure and data quality.
- Identify missing values and non-standard placeholders.
- Detect duplicate records and validate transaction identifiers.
- Examine numerical and categorical consistency.
- Recover missing values where reliable relationships existed.
- Preserve information that could not be confidently reconstructed.
- Validate and export the cleaned dataset.

## Dataset

**Name:** Cafe Sales — Dirty Data for Cleaning Training  
**Creator:** Ahmed Mohamed  
**Platform:** Kaggle  
**Original dataset:** [Download from Kaggle](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

**Dataset license:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

The original dataset contains 10,000 rows and the following 8 columns:

| Column | Description |
| :---- | :---- |
| Transaction ID | Unique transaction identifier |
| Item | Purchased product |
| Quantity | Number of units purchased |
| Price Per Unit | Price of one unit |
| Total Spent | Total transaction amount |
| Payment Method | Method used for payment |
| Location | Transaction location |
| Transaction Date | Date of transaction |

The original dataset is included in this repository with attribution to its creator.

### Dataset Attribution and License

The original dataset was created by **Ahmed Mohamed** and is distributed under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0).

This project includes an adapted, cleaned version of the original dataset.

The original and adapted dataset files are redistributed with attribution and under the applicable ShareAlike license conditions.

- **Creator:** Ahmed Mohamed
- **Source:** [Kaggle — Cafe Sales Dataset](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
- **License:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Changes:** Missing values were investigated, selected values were reconstructed using observed relationships, and the resulting dataset was validated. Original records were preserved.

The CC BY-SA 4.0 license applies to the original dataset and its adapted version. It does not automatically determine the licensing of the independently authored notebook and documentation.

## Tools and Technologies

- **Python** — Data processing and investigation
- **Pandas** — Data manipulation, missing-value handling, and validation
- **NumPy** — Numerical operations and consistency checks
- **Google Colab** — Development environment
- **GitHub** — Project presentation and version control

## Cleaning Process

### 1. Data Inspection

- Examined dataset dimensions, column names, data types, and missing-value distribution.
- Investigated the `UNKNOWN` and `ERROR` placeholders.
- Checked for exact duplicate rows and duplicate transaction IDs.

### 2. Data Validation

- Investigated numerical ranges and valid quantity values.
- Checked item and unit-price relationships.
- Verified transaction totals against quantity and unit price.
- Examined categorical consistency and transaction ID formats.
- Validated transaction dates.

### 3. Missing-Value Recovery

Numerical values were reconstructed using the relationship:

`Total Spent = Quantity × Price Per Unit`

Missing item values were also recovered where an observed unit price uniquely identified an item category.

Values without sufficient supporting evidence were left missing rather than guessed.

### 4. Final Quality Control

The cleaned dataset was checked for structural consistency, unresolved placeholders, duplicate records, invalid numerical values, arithmetic mismatches, identifier format issues, and invalid dates.

## Key Results

| Metric | Result |
| :---- | ----: |
| Original records | 10,000 |
| Original columns | 8 |
| Missing cells before recovery | 10,082 |
| Numeric values recovered | 1,398 |
| Item values recovered | 489 |
| **Total values recovered** | **1,887** |
| Remaining missing cells | 8,195 |
| Exact duplicate rows | 0 |
| Duplicate transaction IDs | 0 |
| Arithmetic mismatches | 0 |
| Records deleted | 0 |

**Important:** The remaining missing values were intentionally preserved where the available data did not support reliable reconstruction.

## Project Files

| File | Description |
| :---- | :---- |
| `.gitignore` | Git ignore configuration |
| `Cafe_Sales_Cleaning_01.ipynb` | Complete investigation, cleaning, and validation notebook |
| `Cafe_Sales_Cleaning_Report.md` | Detailed cleaning report and documented decisions |
| `README.md` | Project overview and documentation |
| Original dataset CSV | Source dataset from Kaggle |
| `cafe_sales_cleaned.csv` | Final cleaned dataset |

## How to Use

1. Clone or download this repository.
2. Open `Cafe_Sales_Cleaning_01.ipynb` in Google Colab or Jupyter Notebook.
3. Make sure the original dataset CSV is available at the file path specified in the notebook, or update the path to match its location.
4. Run the notebook cells in order to inspect the investigation, cleaning operations, and validation results.
5. The notebook generates `cafe_sales_cleaned.csv` as its final output.

Both the original and cleaned datasets are included in this repository.

## Cleaning Decisions and Limitations

This project prioritizes data integrity over artificially achieving zero missing values.

- No transaction records were deleted.
- Missing numerical values were recovered only when the other required values were available.
- Item recovery relied on observed item-to-price relationships and is subject to that assumption.
- Payment methods, locations, dates, and other unresolved values were not guessed.
- The temporary validation column was excluded from the final CSV.

For a real business dataset, uncertain recovery decisions should be confirmed with the data owner or authoritative source records.

## Final Outcome

The project produced a cleaned, validated CSV while preserving all 10,000 original records and all 8 original columns.

It demonstrates a practical approach to data cleaning: **investigate first, make evidence-based decisions, validate the results, and document what remains unresolved.**
