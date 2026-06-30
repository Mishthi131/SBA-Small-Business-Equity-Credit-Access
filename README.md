# SBA Small Business Equity & Credit Access Dashboard

BUS 410**

## Overview

An end-to-end data pipeline and interactive dashboard analyzing 2.1M+ SBA loan records to identify "credit desert" counties in California (areas with disproportionately low small-business lending) and predict loan default risk before it happens. The project combines automated ETL, geospatial analysis, rigorous statistical testing, and machine learning, all surfaced through a polished multi-tab Streamlit application built for a non-technical board audience.

## Architecture

**1. Data ingestion & cleaning (DuckDB + Python)**
- Six raw CSV extracts (SBA loan-level records) loaded and unioned into a single table via DuckDB, with automatic schema inference across files.
- Automated fix for inconsistent loan status labeling (e.g., "CHGOFF," "CHARGED OFF," "CHARGED-OFF" all normalized into a single `default_flag`).
- NAICS industry code normalization across versions, mapped to ~19 human-readable sectors.
- Inflation adjustment of loan amounts to 2023 dollars using CPI-based multipliers by approval year.

**2. Geocoding**
- Census Bureau geocoding API used to convert borrower addresses to lat/lon and census tract, with a documented ~88% hit rate on a California test sample and fallback handling for unmatched addresses (PO boxes, outdated street names, malformed zips).

**3. Statistical analysis**
- Chi-squared tests on categorical predictors (industry sector, collateral, fixed-rate status) and t-tests on continuous variables (loan term, loan amount) to validate which features significantly predict default before modeling.

**4. Machine learning**
- Six models trained and compared (XGBoost, Random Forest, Neural Network/MLP, Logistic Regression, Gradient Boosting, Decision Tree baseline), addressing a 5.5:1 class imbalance via SMOTE and class weighting.
- Best model: tuned XGBoost, ROC-AUC 0.960.
- Segmented modeling to test whether default predictors differ between credit-desert/underserved counties vs. well-served counties.
- Logistic regression used in parallel for interpretability: directionality of each feature's effect on default risk.

**5. Dashboard (Streamlit + Plotly)**
Four-tab interactive app:
- **Credit Desert Map:** county-level choropleth clustering CA counties into Credit Desert / Underserved / Served based on loans-per-100-businesses, with a sortable table of the 11 identified credit desert counties.
- **Loan Default Insights:** visual breakdowns of default rate by industry, loan term, loan amount, and collateral status.
- **Lender Analysis:** bank-level comparison of actual default rates against Moody's-implied benchmarks, highlighting lenders performing better/worse than expected.
- **Methodology:** full model comparison table/charts and class imbalance handling, transparent about modeling choices for a technical audience.

## Tech stack
Python, DuckDB (SQL-based ETL), Pandas, XGBoost, scikit-learn, SciPy (stats), Streamlit, Plotly.

## Why this demonstrates automation
The entire pipeline, from six raw CSVs to a cleaned, geocoded, statistically validated, model-scored dataset feeding a live dashboard, runs without manual data wrangling. Loan status normalization, industry mapping, inflation adjustment, and geocoding are all rule-based and reproducible across any future SBA data extract.