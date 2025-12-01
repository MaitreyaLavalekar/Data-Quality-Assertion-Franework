# Data Quality Assertion Framework

## Overview

The **Data Quality Assertion Framework** is a Python-based tool designed to help data engineers and analysts ensure the quality, accuracy, and integrity of datasets. It provides a flexible, modular way to define, run, and report on data quality checks across any dataset.

## Features

* **Row Count Validation:** Ensure datasets meet expected row count ranges.
* **Null Checks:** Detect missing or null values in critical columns.
* **Uniqueness Checks:** Validate that specific columns contain unique values.
* **Value Range Validation:** Verify that numeric columns fall within expected ranges.
* **Foreign Key Validation:** Ensure referential integrity between tables.
* **Pattern Matching:** Validate column values against regular expressions.
* **Duplicate Checks:** Detect duplicate rows or combinations of columns.
* **Custom Assertions:** Easily add user-defined checks with custom severity levels.
* **Detailed Reporting:** Generate comprehensive reports summarizing all assertions with pass/fail status, errors, and warnings.


## Use Case

Ideal for validating ETL pipelines, ensuring clean datasets for analytics or machine learning, and maintaining overall data reliability in production systems.

## Technologies

* Python
* Pandas
* Datetime
* Typing (for structured annotations)

