# Processed Data

This directory contains the cleaned, validated and integrated dataset prepared for the analysis of dental care access and availability across European countries.

## Dataset Description

The processed dataset combines information from two independent statistical sources:

- **Eurostat:** Percentage of people aged 16 and over reporting unmet dental care needs due to financial, geographical or waiting-time barriers.
- **OECD:** Number of practising dentists per 1,000 inhabitants.

## Data Preparation

The preparation process includes:

- Selecting the relevant indicators and categories.
- Filtering the datasets to the selected European countries and years.
- Standardizing country codes and time variables.
- Integrating the two sources using country and year.
- Checking missing values, duplicate records and data consistency.

## Output File

`dental_care_access.csv`

The processed dataset will be generated and saved here using the project's Jupyter Notebook.

## Purpose

This directory stores the final analytical dataset used for exploratory data analysis, statistical analysis and visualization.
