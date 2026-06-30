# Stock Quotes Feature Engineering & Analysis

A data cleaning and feature extraction pipeline on historical stock quotes, preparing raw OHLCV data for downstream machine-learning models.

## What I Built
An end-to-end feature engineering pipeline: loaded raw historical stock data, handled missing values, computed rolling statistics (moving averages, volatility), engineered lag features, and performed exploratory correlation analysis.

## What I Learned
- Pandas data wrangling: groupby, rolling windows, shift for lag features
- Why feature engineering often matters more than model choice for structured/tabular data
- Correlation analysis and its limits (Pearson vs Spearman for non-normal distributions)
- How to prevent data leakage when constructing time-series features

## Skills & Tools Used
`Python` `Pandas` `NumPy` `Matplotlib` `feature-engineering` `time-series` `finance`

## Methodology
1. Load raw CSV of historical stock quotes (OHLCV format)
2. Impute missing values (forward-fill for price, zero for volume gaps)
3. Compute rolling 5/20-day moving averages and 5-day volatility
4. Engineer lag-1 and lag-5 returns as predictive features
5. Correlation heatmap across all features

## Results
- Clean feature matrix ready for downstream regression/classification
- Volatility and lag-5 return showed highest correlation with next-day price movement

## Real-World Applicability
Feature engineering pipelines like this are the first step in quantitative finance workflows, algorithmic trading systems, and any time-series forecasting task.

## How to Run
```bash
pip install -r requirements.txt
python HW3.py
```
