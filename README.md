Data Cleaning with Pandas – Messy Dataset
📌 Project Overview

This project demonstrates data wrangling and cleaning using Python (Pandas).
I created a messy dataset that contains common real-world data quality issues such as:

Missing values

Duplicate rows

Inconsistent text formatting

Incorrect numerical values

Extra whitespace in strings

Spelling mistakes in categorical values

The goal is to apply Pandas cleaning operations and build reusable functions that can be applied to other datasets.

⚙️ Tools & Libraries

Python 3.x

Pandas

NumPy

Regex (for string cleaning)

🗂️ Dataset

Raw dataset: messy_data.csv

Cleaned dataset: cleaned_data.csv

The dataset includes columns such as:

Name – person’s name (with inconsistent casing/spaces)

Age – numeric column with some missing values

Gender – categorical with inconsistent spellings

Income – monthly income in KES

Country – some duplicates and formatting issues

🧽 Cleaning Steps

Handle missing values – Impute or drop missing data.

Remove duplicates – Ensure unique records.

Fix casing and whitespace – Normalize text columns.

Correct spelling errors – Replace common mistakes.

Convert numeric values – e.g., Income from KES → USD.

Create reusable cleaning functions – So that future datasets can be cleaned systematically.