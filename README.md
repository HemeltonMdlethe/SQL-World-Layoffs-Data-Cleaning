# World Layoffs Data Cleaning | SQL Project

## Project Overview

This project focuses on cleaning and preparing the World
Layoffs dataset for exploratory data analysis (EDA).

Using MySQL, I applied SQL data-cleaning techniques to
identify duplicates, standardise inconsistent values,
handle missing information, and improve data quality.

This project was completed as part of my practical SQL
learning journey.

## Tools Used

- MySQL
- MySQL Workbench
- SQL

## Data Cleaning Process

### 1. Removing Duplicates
- Created staging tables to protect the original dataset.
- Used ROW_NUMBER() and PARTITION BY to identify duplicates.
- Removed duplicate records while retaining one occurrence.

### 2. Standardising Data
- Standardised inconsistent industry names.
- Removed unwanted characters using TRIM().
- Used UPDATE, SET, WHERE, and LIKE to correct values.

### 3. Handling Missing Values
- Identified NULL values and empty strings.
- Used self-joins to identify available information.
- Populated missing industry values where appropriate.

### 4. Date Formatting
- Used STR_TO_DATE() to convert text into dates.
- Used ALTER TABLE to modify the date column's data type.

## SQL Skills Demonstrated

- Data Cleaning
- Common Table Expressions (CTEs)
- Window Functions
- ROW_NUMBER()
- PARTITION BY
- Self-Joins
- UPDATE Statements
- Data Standardisation
- Handling NULL Values
- Data Type Conversion

## Project Outcome

The dataset was cleaned and prepared for further
exploratory data analysis.

This project helped me understand how SQL concepts
can be combined to solve practical data-quality problems.

## Acknowledgements

This project was completed by following Alex the Analyst's
SQL Data Cleaning tutorial.

The project provided practical experience in applying
SQL techniques to a real-world dataset.
