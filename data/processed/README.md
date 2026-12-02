# Processed Data

This directory contains the cleaned, integrated and validated datasets used in the dental care access analysis.

## Dataset Overview

The processed datasets combine information from two independent official statistical sources:

- **Eurostat:** Percentage of people aged 16 and over reporting unmet dental care needs due to financial, geographical or waiting-time barriers.
- **OECD:** Number of practising dentists per 1,000 inhabitants.

The datasets cover 32 matched European countries and the period 2008–2025. Country coverage varies by year due to data availability.

## Output Files

### 1. `dental_care_access.csv`

The complete integrated dataset.

- Records: 465
- Countries: 32
- Variables:
  - `country` – OECD country code
  - `year` – observation year
  - `unmet_dental_needs` – percentage of people reporting unmet dental care needs
  - `dentists_per_1000` – practising dentists per 1,000 inhabitants
  - `OBS_STATUS` – OECD observation status
  - `OBS_STATUS2` – additional observation status
  - `OBS_STATUS3` – additional observation status
  - `OBS_STATUS4` – additional observation status

The dataset preserves OECD quality flags to support transparency and assessment of data comparability.

### 2. `dental_care_access_no_flags.csv`

A supplementary dataset containing observations without any OECD status flags.

- Records: 372
- Countries: 26

This dataset is used for comparison and sensitivity analysis.

## Data Preparation and Validation

The preparation process included:

- Selecting relevant indicators and categories.
- Filtering the datasets to the selected countries and years.
- Standardising country codes and time variables.
- Integrating the two sources using country and year.
- Checking missing values and duplicate country-year records.
- Inspecting OECD observation status flags.
- Comparing the complete dataset with the subset containing no status flags.

Both datasets contain no missing values in the four analytical variables and no duplicate country-year records.

Empty status fields indicate that no additional status code was provided; they do not represent missing analytical observations.

## Purpose

These datasets provide the foundation for exploratory data analysis, statistical analysis, visualisation and the investigation of the relationship between practising dentist availability and unmet dental care needs across European countries.
