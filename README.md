# Intelligent Health Analytics

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-scikit--learn-orange)
![Explainable AI](https://img.shields.io/badge/Explainability-SHAP-purple)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab%20%7C%20Jupyter-orange)

**FitnessML** is an applied machine learning research project focused on modeling daily energy expenditure from wearable activity-tracker data.

The project investigates how historical activity patterns and engineered time-dependent features can be used to estimate a person's energy expenditure on the next calendar day. It covers the workflow from data preparation and feature engineering to model evaluation, interpretation, and interactive exploration.

> This is a research and portfolio project, not a medical or diagnostic system.

## Documentation

- [System diagrams (Mermaid)](docs/diagrams.md) — use cases, high-level architecture, data pipeline, prediction sequence, and model artifact relationships.

## Architecture overview

The high-level flow separates the saved model artifacts from the application layer. The model and its metadata are loaded by the prediction workflow; the interface presents the resulting forecast and available historical comparisons.

```mermaid
flowchart LR
    subgraph Artifacts["Final ML Artifacts"]
        RF[("Random Forest Model<br/>random_forest_final.pkl")]
        META[("Model Metadata<br/>model_metadata.json")]
        DATA[("Prepared Features<br/>fitbit_modeling_features.csv")]
        PREDS[("Saved Predictions<br/>prediction_results.csv")]
    end

    subgraph Application["Prediction & Presentation"]
        ENGINE["Prediction Engine"]
        DASH["Voilà Dashboard"]
        UI(["User Interface"])
    end

    RF --> ENGINE
    META -. "configuration / metrics" .-> ENGINE
    DATA --> ENGINE
    ENGINE --> DASH
    PREDS --> DASH
    DASH --> UI
```

## Project scope

- Exploratory analysis and preprocessing of Fitbit activity data.
- Feature engineering using historical observations, lag variables, and rolling statistics.
- Regression model development, comparison, and evaluation.
- Time-aware evaluation, including walk-forward validation in the research workflow.
- Model interpretation with SHAP and feature-ablation analysis.
- Next-calendar-day energy expenditure forecasting.
- Interactive exploration of historical activity and saved predictions.

## Forecasting task

The model target is `target_calories_next_day`: the next calendar day's Calories value, predicted from information available for the current observation.

The final saved estimator is a **Random Forest Regressor** using 65 engineered features. The saved model is used for inference; the dashboard workflow does not require retraining it.

### Saved model evaluation

The repository's `model_metadata.json` records the following holdout results:

| Metric | Value |
|---|---:|
| MAE | 481.73 Calories |
| RMSE | 740.43 Calories |
| R² | 0.2504 |
| Training observations | 555 |
| Test observations | 125 |
| Features | 65 |

The metadata records 32 users in the training split and 27 in the test split. These are dataset-specific evaluation results, not a guarantee of performance for new users or future data.

## Model artifact and results

The final artifacts are stored in `results/009_final_results/`:

| File | Purpose |
|---|---|
| `random_forest_final.pkl` | Serialized final Random Forest estimator |
| `model_metadata.json` | Model configuration, evaluation metrics, and artifact references |
| `fitbit_modeling_features.csv` | Feature-engineered modeling dataset |
| `prediction_results.csv` | Saved holdout predictions and actual values |
| `ui_config.json` | UI artifact configuration |

The feature table contains 65 predictors, identifiers, dates, and the next-day target. The prediction-results file contains saved actual and predicted values with residual/error columns.

## Feature engineering

The final modeling table combines daily Fitbit measurements with historical features:

- 13 base activity and energy-expenditure measurements.
- Lag features for selected metrics at lags 1, 2, 3, and 7.
- Rolling means and standard deviations over 3- and 7-observation windows.
- A next-calendar-day target.

The target is aligned to the next calendar day. Historical lag and rolling features are based on preceding observations in each user's sequence. When reproducing the pipeline, preserve this distinction and the original feature-column order expected by the saved estimator.

## Interactive application

The repository documentation previously described a Voilà/Jupyter Widgets interface for browsing users, dates, saved predictions, activity history, and model explanations.

A newer Streamlit interface and an upload-based forecasting workflow have been under development separately. They should be treated as **not yet documented or verified in this repository snapshot** until their source files and dependencies are committed.

## Technology

- Python 3.12
- Pandas and NumPy
- scikit-learn
- SHAP
- Jupyter / Google Colab
- Matplotlib and Seaborn
- Voilà / ipywidgets (documented legacy interface)

## Limitations and responsible interpretation

- Fitbit data is observational and may contain missing, irregular, or zero-valued measurements.
- The recorded holdout R² is modest; predictions should be interpreted as estimates, not precise measurements.
- Performance on the original test split does not establish generalization to unseen populations, devices, or collection periods.
- The system estimates energy expenditure from tracker data. It does not provide medical advice, diagnose conditions, or replace clinical measurements.

## Repository status

The trained model, metadata, feature-engineered dataset, and saved prediction results are present in the repository. The README is intended to describe those persisted artifacts without implying that an uncommitted application version or an unverified setup procedure is already reproducible.

## Author

**Oles Nabok**  
Applied Machine Learning / Data Science
