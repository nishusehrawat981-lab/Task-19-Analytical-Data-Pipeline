# Task 19 — Analytical Data Pipeline Packaging

## Project Overview

This project implements a reusable and parameterised analytical data pipeline using Python and Pandas.

The pipeline processes Superstore sales data from a CSV file and performs data loading, validation, cleaning, transformation, analysis and output generation in an organised and repeatable workflow.

## Objectives

- Build a reusable end-to-end analytical pipeline.
- Validate real-world data before analysis.
- Separate the workflow into modular functions.
- Add logging and failure handling.
- Generate consistent analytical outputs.
- Make the pipeline re-runnable on fresh data.

## Technologies Used

- Python
- Pandas
- NumPy
- Google Colab
- CSV
- Python Logging

## Pipeline Workflow

1. Load Data
2. Validate Data
3. Clean and Transform Data
4. Analyse Data
5. Save Outputs
6. Log Pipeline Execution
7. Verify Generated Outputs

## Generated Outputs

- `cleaned_sales.csv`
- `sales_by_category.csv`
- `sales_by_region.csv`
- `monthly_sales.csv`
- `pipeline.log`

## Data Validation

The pipeline performs:

- Required-column validation
- Missing-value checks
- Duplicate-row checks
- Date conversion
- Numeric Sales conversion
- Error handling and logging

## Key Finding

Technology generated the highest total sales among the three major product categories in the processed Superstore dataset.

## Reproducibility

The pipeline is parameterised using an input CSV path and output directory.

The complete workflow can be executed using the `run_pipeline()` function, allowing the same process to be reused with fresh data.

## Project Files

- `Task 19.ipynb` — Complete Google Colab notebook
- `cleaned_sales.csv` — Cleaned dataset
- `sales_by_category.csv` — Category-level sales summary
- `sales_by_region.csv` — Region-level sales summary
- `monthly_sales.csv` — Monthly sales summary
- `pipeline.log` — Pipeline execution log
- `Task_19_Analytical_Data_Pipeline_Packaging_Report.pdf` — Final report

## Conclusion

Task 19 converts a notebook-style analysis into a structured, reusable analytical pipeline. The modular functions, validation checks, logging and parameterisation make the workflow reliable, reproducible and suitable for processing fresh data.
