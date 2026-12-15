# Health Equity Kerala
### A Data-Driven Assessment of Healthcare Infrastructure and Service Distribution Across Kerala

## Project Overview

Health Equity Kerala is a data analytics and data science capstone project examining the distribution of healthcare infrastructure, selected healthcare resources and reported service utilisation across Kerala's 14 districts.

The project brings together public and private healthcare facility information, Health Management Information System (HMIS) indicators, population data and contextual health indicators to investigate geographical and temporal patterns in healthcare infrastructure and service distribution.

The objective is to identify potential regional imbalances, examine variations in healthcare indicators and develop an interactive analytical platform to communicate findings.

## Research Objectives

- Examine the geographical distribution of public and private healthcare facilities across Kerala.
- Analyse selected healthcare infrastructure and resource indicators.
- Evaluate reported healthcare service utilisation patterns.
- Compare district-level indicators across multiple financial years.
- Identify unusual patterns and potential disparities using statistical and machine learning techniques.
- Explore historical trends and forecast selected healthcare indicators.
- Develop an interactive geospatial dashboard for district-level exploration.

## Geographical Scope

The analysis covers all 14 districts of Kerala, India.

## Data Sources

The project incorporates information from multiple publicly available sources, including:

- Public healthcare facility listings.
- Private healthcare provider records.
- Health Management Information System (HMIS) annual and monthly datasets.
- Population and demographic datasets.
- Relevant health publications and government reports.

Original sources and attribution will be documented alongside the corresponding datasets.

## Technology Stack

**Programming and Data Analysis**
- Python
- Pandas
- NumPy
- SciPy

**Statistics and Machine Learning**
- Scikit-learn
- Statsmodels
- Statistical hypothesis testing
- Anomaly detection
- Clustering
- Time-series forecasting

**Visualization and Geospatial Analytics**
- Plotly
- Leaflet
- GeoJSON
- HTML, CSS and JavaScript

## Analytical Methodology

### 1. Data Preparation
- Data collection and integration.
- Data cleaning and standardisation.
- Missing-value and consistency assessment.
- District and financial-year harmonisation.
- Population-normalised indicator development.

### 2. Exploratory Data Analysis
- District-level healthcare distribution.
- Public and private facility comparisons.
- Historical and temporal trends.
- Infrastructure and service utilisation analysis.

### 3. Statistical Analysis
- Descriptive statistics.
- Wilcoxon signed-rank testing.
- Median Absolute Deviation (MAD).
- Robust Z-score analysis.

### 4. Machine Learning
- Isolation Forest for exploratory anomaly detection.
- K-Means clustering for identifying district-level patterns.
- Population-normalised analytical features.

### 5. Forecasting
- Seasonal Naive baseline.
- Exponential Smoothing (ETS).
- Seasonal ARIMA (SARIMA).
- Forecast evaluation and comparison.

### 6. Interactive Geospatial Visualization
- District-level mapping.
- Healthcare infrastructure distribution.
- Indicator exploration.
- Interactive charts and geographical comparisons.

## Analytical Dataset Structure

The project includes:
- 70 district–financial-year observations across 14 districts and five financial years.
- Eight population-normalised features for exploratory machine learning.
- 108 forecast records.

## Dashboard and Application

The project uses a web-based interactive visualization approach built with HTML, CSS, JavaScript, Plotly and Leaflet.

Precomputed analytical outputs are loaded through JSON files to support interactive exploration and visualization.

## Repository Structure

The repository will organise source code, notebooks, data documentation, analytical outputs, forecasting results, geospatial assets and dashboard files.

## Important Interpretation Limitations

Healthcare facility distribution and reported service utilisation are indicators of healthcare infrastructure and activity. They do not independently establish actual healthcare accessibility, quality of care or health equity.

Private provider records may not represent a complete census of all private healthcare facilities. Statistical anomalies and clustering results identify patterns requiring further investigation, rather than proving inequity.

Forecasts are conditional on historical data and modelling assumptions.

## Project Context

Postgraduate Capstone Project 2 – Data Analytics and Data Science.

## Project Status

Project documentation and implementation materials are being organised for portfolio publication.

## Disclaimer

This project is intended for educational, analytical and research purposes. Data sources, methodological assumptions, limitations and appropriate attribution should be considered when interpreting its findings.
