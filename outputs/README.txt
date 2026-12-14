
DATA ANALYST INTERNSHIP
TASK 01: CLEAN TRANSACTION RECORDS

PROJECT DESCRIPTION:
This project focuses on cleaning fictional retail transaction
records using Python.

INPUT FILES:
1. retail-sales-raw.csv
2. data-dictionary.xlsx
3. validation-template.csv

TOOLS USED:
Python, Google Colab, Pandas and NumPy.

CLEANING OPERATIONS:
1. Inspected duplicate Order IDs.
2. Removed duplicate Order IDs, keeping the first occurrence.
3. Identified and removed invalid dates.
4. Identified and removed records with missing prices.
5. Checked for zero and negative prices.
6. Validated the cleaned dataset.

ASSUMPTIONS:
Exact repeated Order IDs were treated as duplicates.
The first occurrence was retained.
Missing prices were not replaced with guessed values.
Invalid dates were removed rather than corrected by guessing.

LIMITATIONS:
Missing transaction prices and invalid dates could not be
recovered from the supplied dataset.

OUTPUT FILES:
retail-sales-cleaned.csv
quality_log.csv
validation_evidence.csv
cleaning_summary.csv

CONCLUSION:
The supplied retail transaction dataset was inspected and
cleaned using Python. Data-quality issues were identified,
documented and handled. Validation evidence was generated
to check the final output.

This is a fictional practice project and does not use
real customer or business records.
