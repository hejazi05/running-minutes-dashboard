# Streaming Content Runtime Prediction

A data science project that uses streaming-platform data to predict content running time (in minutes) and explores how machine learning can support content analytics.

## Project overview

- **Dataset:** iFlix data, with 542,157 play records before merging.
- **Target:** `running_minutes`.
- **Tools:** Python, pandas, scikit-learn and Streamlit.
- **Workflow:** data integration, exploratory analysis, feature engineering, regression modeling and model evaluation.

## Methodology

1. Integrate play records with user, asset, demographic and psychographic data.
2. Clean the data and encode categorical features such as platform, content type, genre, source language and country.
3. Compare regression models and evaluate held-out test performance.
4. Build a Streamlit interface for predictions.

## Reported model performance

| Model | Test R² | MAE (minutes) |
|---|---:|---:|
| Linear regression | 0.732 | 11.83 |
| SGD regression | 0.731 | — |
| Tuned random forest | 0.196 | — |

Linear regression performed best in the reported experiments. Results should be reproduced from the original data and preprocessing before interpreting them as deployment-ready performance. Features such as minutes viewed should also be checked for availability at prediction time to avoid leakage.

## Repository status

This repository currently documents the project. The original notebooks, application code, trained model artifacts and reproducibility instructions are not yet uploaded.

## Author

Mohamad Hejazi · Computer Science graduate
