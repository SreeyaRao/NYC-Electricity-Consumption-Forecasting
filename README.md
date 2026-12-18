# NYC Electricity Consumption Forecasting using Time Series Analysis

Forecasting New York City's electricity consumption using Time Series Analysis, Facebook Prophet, and statistical forecasting techniques to identify consumption patterns and predict future electricity demand.

## Overview

This project develops a time series forecasting system to analyze and predict electricity consumption across New York City using the **NYC Open Data Electricity Consumption Dataset**.

The workflow includes data cleaning, preprocessing, time series aggregation, trend analysis, model experimentation, hyperparameter tuning, and forecast evaluation to understand historical electricity consumption patterns and estimate future demand.

**Facebook Prophet** is used to develop and compare multiple forecasting models across daily, monthly, and yearly time intervals. The project also performs borough-level forecasting to examine electricity consumption patterns across different NYC boroughs.

---

## Highlights

- Analyzed over **553,000 electricity consumption records**
- Performed data cleaning and time series preprocessing
- Aggregated electricity consumption across New York City
- Generated daily, monthly, and yearly time series datasets
- Implemented Facebook Prophet for time series forecasting
- Experimented with Linear, Logistic, and Flat growth models
- Compared multiple model configurations using MAE, MAPE, and R²
- Achieved **3.67% MAPE** for daily electricity consumption forecasting
- Performed borough-level forecasting across NYC regions
- Generated future electricity consumption predictions with confidence intervals

---

## Project Features

- Data cleaning and preprocessing
- Time series aggregation
- Daily, monthly, and yearly forecasting
- Trend and seasonality analysis
- Facebook Prophet forecasting
- Hyperparameter experimentation
- Model performance comparison
- Borough-level electricity forecasting
- Future consumption prediction
- Confidence interval visualization
- Forecast evaluation using MAE, MAPE, and R²

---

## Dataset

The project uses the **NYC Open Data Electricity Consumption Dataset**, containing electricity billing and consumption records associated with New York City developments and boroughs.

**Dataset Source:** [NYC Open Data – Electricity Consumption and Cost](https://data.cityofnewyork.us/api/views/jr24-e7cr/rows.csv?accessType=DOWNLOAD)

### Dataset Information

- **Total Records:** 553,666
- **Total Features:** 27
- **Time Period:** January 2010 – September 2025
- **Target Variable:** Electricity Consumption (KWH)

### Features

- **Location Information:** Development Name, Borough, Account Name, Location
- **Meter Information:** Meter Number, Meter AMR, Meter Scope
- **Billing Information:** Revenue Month, Service Start Date, Service End Date, Current Charges
- **Consumption Information:** Consumption (KWH), Consumption (KW), KWH Charges, KW Charges
- **Additional Attributes:** Vendor Name, Funding Source, Rate Class, Bill Analyzed

---

## Project Workflow

### 1. Data Preprocessing

- Loaded the NYC electricity consumption dataset
- Examined dataset dimensions, structure, and data types
- Standardized column names
- Identified date, electricity consumption, and borough columns
- Converted revenue month into datetime format
- Converted electricity consumption into numerical values
- Removed invalid and missing date or consumption records
- Removed negative consumption values

### 2. Time Series Aggregation

Aggregated electricity consumption across NYC using the revenue month.

Created three time series datasets:

- **Daily Time Series:** Generated daily consumption values through time-based interpolation of the original monthly observations.
- **Monthly Time Series:** Aggregated daily values into monthly averages.
- **Yearly Time Series:** Aggregated daily values into yearly averages.

### 3. Exploratory Time Series Analysis

- Visualized historical daily electricity consumption.
- Analyzed monthly electricity consumption trends.
- Examined yearly electricity consumption patterns.
- Identified variations in electricity demand over time.
- Used time series plots to understand historical consumption behavior.

### 4. Model Development

Implemented **Facebook Prophet** to forecast electricity consumption across different time intervals.

Experimented with four model configurations:

- Linear Growth Model
- Linear Growth with Increased Changepoints
- Logistic Growth Model
- Flat Growth Model

Applied different forecasting parameters, including:

- Number of changepoints
- Changepoint prior scale
- Seasonality period
- Fourier order

### 5. Model Evaluation

Evaluated forecasting performance using:

- **Mean Absolute Error (MAE)**
- **Mean Absolute Percentage Error (MAPE)**
- **R² Score**

Compared model performance and selected the best-performing configuration based on the lowest MAPE.

### 6. Future Forecasting

Generated future electricity consumption forecasts at different time horizons:

- **Daily:** 100, 200, and 365 days ahead
- **Monthly:** 1, 6, and 9 months ahead
- **Yearly:** 1, 10, and 20 years ahead

Visualized predicted consumption alongside historical observations with confidence intervals.

### 7. Borough-Level Forecasting

Performed separate electricity consumption forecasting for:

- Bronx
- Brooklyn
- Manhattan
- Queens
- Staten Island

Also evaluated additional categories available in the dataset, including Non Development Facility and FHA.

---

## Results

The forecasting experiments identified the best Prophet configuration for each time series based on the lowest MAPE.

### Best Model Performance

| Forecasting Interval | MAE | MAPE | R² |
|---|---:|---:|---:|
| Daily | 3,525,094.31 | **3.67%** | 0.91 |
| Monthly | 4,498,649.85 | **4.88%** | 0.89 |
| Yearly | 8,259,777.67 | **8.92%** | -19.51 |

### Key Findings

- **Daily Forecasting:** Achieved the best performance with 3.67% MAPE and an R² score of 0.91.
- **Monthly Forecasting:** Achieved 4.88% MAPE with an R² score of 0.89.
- **Yearly Forecasting:** Achieved 8.92% MAPE, although the negative R² indicates limited predictive fit.
- **Borough-Level Analysis:** Revealed variations in forecasting performance across different NYC boroughs.

The daily and monthly models demonstrated stronger forecasting performance compared to the yearly model.

---

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Facebook Prophet
- Scikit-learn
- Statsmodels

---

## Machine Learning & Time Series Techniques

- Time Series Analysis
- Time Series Aggregation
- Data Cleaning and Preprocessing
- Time-Based Interpolation
- Facebook Prophet Forecasting
- Linear, Logistic, and Flat Growth Models
- Changepoint Tuning
- Seasonality Modeling
- Fourier Series
- Train-Test Split
- MAE, MAPE, and R² Evaluation
- Confidence Interval Analysis
