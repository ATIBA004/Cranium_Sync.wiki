### Description

This phase is responsible for collecting, structuring, and transforming raw market data into meaningful inputs for each machine learning model.

### DATA INGESTION

All historical price and volume data are sourced from Yahoo Finance. The goal is to obtain clean, reliable, and sufficiently granular data that reflects accurate historical market conditions. This includes handling missing values, ensuring consistent timestamps, and aligning all variables into a coherent time-series format.

### FEATURE ENGINEERING

After Ingestion, we shift the focus to feature engineering, which involves creating informative attributes that capture market behaviour and define the label for the data points. These attributes transform raw prices into signals that the model can learn from.
 ***[RESUME FORM HERE]*** 
Common examples include returns over different time horizons, rolling volatility, volume-based indicators, and price range metrics. Features may also incorporate lagged values to capture temporal dependencies, as well as regime indicators (e.g., high vs low volatility environments). The objective is to encode patterns, trends, and market dynamics in a way that enhances predictive power while remaining strictly based on past information to avoid data leakage.

A critical requirement in this phase is maintaining temporal integrity and causality. Every feature must be constructed using only information available at the time of prediction, ensuring that the model does not inadvertently access future data. This includes properly shifting variables, using rolling calculations with appropriate windows, and avoiding forward-looking bias. Additionally, features should be standardized, normalized, or otherwise scaled where necessary to improve model performance. Ultimately, this phase produces a structured dataset of features that serves as the foundation for all subsequent stages, directly influencing the effectiveness and robustness of the entire trading system.