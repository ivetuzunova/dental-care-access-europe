# Dental Care Access and Availability in Europe

## Project Overview

This project investigates the relationship between the availability of practising dentists and unmet dental care needs across European countries.

Access to dental care is an important aspect of public health. However, the availability of dental professionals does not necessarily guarantee that people can obtain the dental services they need.

The project combines data from two independent official statistical sources — Eurostat and the OECD — to explore patterns and differences in dental care access across European countries.

The topic was motivated by my professional experience in the dental clinic sector and my interest in understanding dental care access through data analysis.

## Research Question

**Is the availability of practising dentists associated with the percentage of people reporting unmet dental care needs due to cost, distance or waiting lists across European countries?**

## Data Sources

### 1. Eurostat

Data on the percentage of people aged 16 and over reporting unmet needs for dental examination due to cost, distance or waiting lists.

- Dataset: `hlth_silc_16`
- Source: Eurostat

### 2. OECD

Data on the number of practising dentists per 1,000 inhabitants.

- Dataset: `DSD_HEALTH_REAC_EMP@DF_DNST`
- Source: OECD

## Project Objectives

- Examine the availability of practising dentists across European countries.
- Explore the prevalence of unmet dental care needs.
- Compare patterns across countries and over time.
- Investigate the statistical relationship between the two indicators.
- Combine and validate data from two independent statistical sources.
- Communicate findings through statistical analysis and data visualizations.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Git and GitHub

## Repository Structure

```text
dental-care-access-europe/
├── data/
│   ├── raw/
│   │   ├── eurostat_dental_needs.json
│   │   └── oecd_dentists.csv
│   └── processed/
│       ├── dental_care_access.csv
│       └── dental_care_access_no_flags.csv
├── notebooks/
│   └── dental_care_access_analysis.ipynb
├── README.md
└── .gitignore
```

## Project Status

The project has been completed. It includes data collection, cleaning, integration, validation, statistical analysis and data visualizations.

The main analysis is documented in the Jupyter Notebook available in the `notebooks` directory.

## Limitations

The analysis explores statistical associations and does not aim to establish causal relationships.

Differences in national reporting practices and data comparability may affect the interpretation of results. Data coverage also varies across countries and years.

Some OECD observations may have reporting limitations or methodological differences. These factors are considered when interpreting the findings.

## Conclusion

This project provides a comparative overview of dental care access across European countries by examining the relationship between the availability of practising dentists and reported unmet dental care needs.

The results should be interpreted with consideration of data coverage, reporting differences and the limitations of cross-country comparisons.
