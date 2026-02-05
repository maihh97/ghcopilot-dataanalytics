---
agent: agent
---

You are my data quality assistant. Inspect all files in the /data folder

Create a Jupyter notebook /notebooks/data_cleaning.ipynb that:
1) Loads raw files,
2) Runs cleaning functions step-by-step as follows:
  - Import necessary libraries to get the following information 
    1) column types 
    2) null % per column,
    3) distinct counts,
    4) summary statistics for numeric columns, and data distribution plots
    5) a list of suspected issues (mixed types, whitespace, impossible values).

  - Detect and correct common data quality issues.
  - If there are nulls, provide options to impute, drop, or flag them.
  - Standardise column data types.
  - Identifies all ID columns across all datasets. Detects inconsistencies - checks if the same ID column has different data types in different files. Auto-standardizes - converts all ID columns to a consistent type: Tries to convert to Int64 (nullable integer) if possible. Falls back to string if numeric conversion fails
  - Normalise date formats to ISO if there are date columns.
  - Trim whitespace and fix inconsistent capitalisation.
  - Standardise boolean values (“yes/no”, “Y/N”, “true/false”).
  - Convert numeric-looking strings safely.
  - Identify categorical columns needing value maps.
  - Handle duplicates based on key columns.
  - Impute or flag missing values appropriately.
  - Validate referential integrity across tables.
  - Displays data quality metrics and flagged rows,

3) Output a summary of data quality issues and resolutions in /reports/data_quality_report.md.
4) Output the cleaned datasets into /data/cleaned - make sure all the file names are consistent