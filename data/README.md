# Dataset Documentation

This folder documents the datasets used in the reproduction of the research paper:

**Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand (2025).**

## 1. Main Dataset

**Filename:** `pm2013_2023.csv`

- Contains historical PM2.5 observations from 2013 to 2023.
- Used for training and evaluating the forecasting model.
- Contains 3,013 observations and 5 columns.

**Source:** [Original authors' GitHub repository](https://github.com/kasikrit/PM2.5-analysis)

## 2. External Validation Dataset

**Filename:** `PM2.5(2023)-selected-app.csv`

- Contains PM2.5 observations from four monitoring stations.
- Stations used: 80T, 63T, 78T and 62T.
- Used for external model validation.

**Source:** [Original authors' GitHub repository](https://github.com/kasikrit/PM2.5-analysis)

## 3. Data Access

The reproduction notebook loads both datasets directly from the original authors' public GitHub repository using Pandas.

The datasets are not duplicated in this folder.

## 4. Preprocessing

The PM2.5 time-series values are normalized using MinMaxScaler before being passed to the forecasting model.

See the notebook in `notebooks/` for the complete data-loading and preprocessing implementation.
