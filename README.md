⚡ Household Energy Consumption – EDA & Analysis
### Project Overview

This project focuses on exploratory data analysis (EDA) of household electricity consumption data. The goal is to understand consumption patterns, temporal behavior, and relationships between electrical variables such as active power, voltage, intensity, and submetering values.

The notebook is designed to be clean, reproducible, and interview-ready, following a realistic data science workflow:

Data loading and validation

Data cleaning and preprocessing

Feature engineering (time-based features)

Univariate and bivariate exploratory analysis

### Dataset Description

The dataset contains household-level electricity usage measured at regular intervals.

Key Columns

Date – Date of measurement

Time—Time of measurement

Global_active_power – Household active power (kW)

Global_reactive_power – Reactive power (kW)

Voltage – Voltage (V)

Global_intensity – Current intensity (A)

Sub_metering_1 – Kitchen appliances

Sub_metering_2 – Laundry appliances

Sub_metering_3 – Climate control and others

Engineered Features

datetime—Combined Date and Time column

hour—Hour of day (0–23)

weekday – Day of week (0=Monday)

### Project Structure
project_energy_eda/
├─ notebooks/
│  └─ EDA_Energy_Load.ipynb
├─ data/
│  └─ household_power.csv
├─ artifacts/
│  ├─ active_power_dist.png
│  ├─ hourly_load.png
│  ├─ weekday_load.png
│  ├─ power_vs_temp.png
│  └─ energy_cleaned_snapshot.csv
├─ src/
│  └─ utils.py
└─ README.md

### Data Cleaning Steps

Handled missing values represented as "?".

Parsed and validated datetime values

Converted numeric columns safely using coercion

Removed invalid datetime rows

Added time-based features for analysis

### Exploratory Data Analysis
Univariate Analysis

Distribution of global active power

### Summary statistics for voltage and intensity

Bivariate Analysis

Active Power vs Hour of Day – daily usage cycles

Active Power vs. Weekday—Weekday vs. Weekend Behavior

Voltage vs Intensity – physical relationship validation

Active Power vs Voltage – operational patterns

Sub-metering comparisons – appliance-level usage behavior

### Correlation Analysis

A correlation heatmap is used to understand linear relationships among electrical variables and sub-metering values.

### Tools & Libraries Used

Python 3.x

Pandas

NumPy

Matplotlib

Seaborn

### Clone the repository

Place the dataset in the data/ directory

Install dependencies

pip install pandas numpy matplotlib seaborn

Run the Jupyter notebook step by step

### Key Insights (Example)

Electricity consumption follows strong daily cycles

Voltage and current intensity show a consistent physical relationship

Sub-metering values reveal appliance-level usage patterns

### Next Possible Extensions

Time-series resampling (daily / weekly)

Feature engineering for forecasting

Anomaly detection in power usage

Integration with external data (e.g., weather)

### Author Notes

This project is intentionally structured to reflect real-world EDA practices and is suitable for showcasing in data science and machine learning interviews.