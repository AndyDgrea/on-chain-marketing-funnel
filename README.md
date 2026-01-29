# On-Chain Marketing Funnel Analytics

## Overview
This project demonstrates an end-to-end pipeline for extracting, transforming, and analyzing on-chain data. The goal is to derive actionable insights into wallet behavior, token flows, and marketing funnel metrics in a Web3 context.

## Architecture
1. **Ingestion:** Python scripts pulling blockchain transaction and event data.
2. **Warehouse:** BigQuery for raw data storage.
3. **Transformation:** dbt-style SQL models (staging → marts).
4. **Analysis:** Python notebooks performing wallet behavior, token flow, and marketing funnel analyses.
5. **Visualization:** Exploratory charts in notebooks to communicate insights.

## Notebooks
- `01_ingestion.ipynb` — Data extraction and cleaning
- `02_transformation.ipynb` — SQL transformations / dbt-style modeling
- `03_analysis.ipynb` — Statistical analysis and behavioral insights
- `04_visualization.ipynb` — Charts and dashboards

## Key Insights
- Identified high-value wallets and engagement patterns
- Mapped token flow trends for strategic decision-making
- Simulated marketing funnel metrics and experimental analysis

## Tools & Libraries
- Python (pandas, NumPy, scikit-learn)
- SQL / dbt-style models
- BigQuery
- Airflow concepts (DAG simulation in notebooks)
