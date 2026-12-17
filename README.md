<<<<<<< HEAD
# Oasis Infobyte (OIBSIP) — Data Analytics · Level 1 · Task 1 EDA on Retail Sales Data

## Intern & Submission Details
 Intern Name : Shahin Begum M
 Track Data Analytics
 Task Level 1 — Task 1 EDA on Retail Sales Data
 Repository Path :`OIBSIPDataAnalytics-L1-RetailSalesEDA`

## Objective
Perform a thorough Exploratory Data Analysis (EDA) on retail sales data to uncover time-series trends, top-performing departments, store-type patterns, variable correlations, and actionable business insights.

## Tech Stack
 Python (`pandas`, `matplotlib`, `seaborn`)
 Jupyter Notebook

## Folder Structure
```text
OIBSIPDataAnalytics-L1-RetailSalesEDA
├── Retail_Sales_EDA.ipynb   # Full EDA notebook with charts & observations
├── README.md                # Project documentation
└── (dataset CSV  screenshots if included)
=======
# Oasis Infobyte (OIBSIP) — Data Analytics · Level 1 · Task 3: Cleaning Data

## Intern & Submission Details
* Intern Name: Shahin Begum M
* Track: Data Analytics
* Task: Level 1 — Task 3: Cleaning Data
* Repository Path: OIBSIP/DataAnalytics-L1-DataCleaning/`

## Objective
Transform a raw, messy dataset (`train.csv`) into a clean, structured, and analysis-ready dataset (`cleaned_data.csv`) using reproducible Python data cleaning steps and documenting every decision.

## Tech Stack
* Python (`pandas`, `numpy`)
* Jupyter Notebook

## Folder Structure
```text
OIBSIP/DataAnalytics-L1-DataCleaning/
├── Data_Cleaning_Task3.ipynb   # Step-by-step cleaning notebook
├── train.csv                   # Original raw dataset
├── cleaned_data.csv            # Cleaned output dataset
└── README.md                   # Project documentation

Cleaning Steps & Decisions

1. Initial Data Quality Audit: Inspected dataset shape, column data types, missing values per column, duplicate rows, and basic value anomalies.
2. Duplicate Removal: Removed exact duplicate rows and logged the number of removed records.
3. Missing Value Handling: Filled missing numeric values using column medians and missing text/categorical values using column modes.
4.Standardisation & Data Types: Trimmed extra whitespace on text fields, standardised inconsistent category labels (such as gender formats where applicable), and parsed date fields into datetime format.
5. Outlier Detection & Treatment: Identified numeric outliers using the Interquartile Range (IQR) rule (Q1 - 1.5 * IQR to Q3 + 1.5 * IQR) and clipped extreme values to prevent distortion while preserving row count.

Before vs. After Cleaning Summary

Metric			Before Cleaning		After Cleaning

Total Rows		282451			282451		
Total Null Cells	954922			0
Duplicate Rows		0			0
>>>>>>> 8b0d2ed879443d1b9d5e418309b0fed5cf8274e6
