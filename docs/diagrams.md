# System Diagrams

This document describes the currently documented FitnessML workflow and its persisted artifacts. It intentionally distinguishes implemented/persisted project elements from conceptual application interactions that depend on the interface version.

## 1. User Use Case

The diagram represents the user-facing capabilities described by the project: exploring saved activity data and predictions. It does not imply that every use case is available in every application version.

```mermaid
flowchart LR
    User([User])
    subgraph FitnessML["FitnessML"]
        UC1([Browse activity history])
        UC2([Select user and date])
        UC3([Inspect saved prediction])
        UC4([Compare actual and predicted Calories])
        UC5([Review activity metrics])
        UC6([Inspect model information])
    end

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
```

## 2. High-Level Component Architecture

The architecture below focuses on the verified research artifacts and inference boundary. The serialized estimator is loaded for prediction; this diagram does not include an unverified deployment topology.

```mermaid
flowchart TB
    subgraph Input["Input Data"]
        Fitbit["Fitbit daily activity data"]
    end

    subgraph Preparation["Data Preparation"]
        Cleaning["Preprocessing"]
        Engineering["Feature engineering"]
        Alignment["Next-calendar-day target alignment"]
    end

    subgraph Model["Modeling"]
        Training["Model development and evaluation"]
        RF["Saved Random Forest Regressor"]
        Metadata["Model metadata"]
    end

    subgraph Results["Persisted Results"]
        Features[("fitbit_modeling_features.csv")]
        Predictions[("prediction_results.csv")]
        Estimator[("random_forest_final.pkl")]
    end

    subgraph Exploration["Interactive Exploration"]
        UI["Documented Voilà / Jupyter Widgets interface"]
    end

    Fitbit --> Cleaning --> Engineering --> Alignment
    Alignment --> Training
    Engineering --> Features
    Training --> RF
    RF --> Estimator
    Training --> Metadata
    RF --> Predictions
    Features --> UI
    Predictions --> UI
    Metadata --> UI
    Estimator -. "inference artifact" .-> UI
```

## 3. Data and Feature Engineering Pipeline

The target is the Calories value on the next calendar day. Lag and rolling features are calculated from preceding observations in each user's sequence. These are not necessarily equivalent to calendar-day offsets.

```mermaid
flowchart TD
    A["Fitbit daily observations"] --> B["Group observations by user"]
    B --> C["Sort each user's observations by date"]
    C --> D["Select 13 base measurements"]
    D --> E["Generate lag features"]
    E --> F["Generate rolling statistics"]
    F --> G["Align target to next calendar day"]
    G --> H["Remove rows without a valid next-day target"]
    H --> I["Assemble 65 model features"]
    I --> J[("Modeling feature table")]
```

### Feature groups

| Feature group | Description |
|---|---|
| Base measurements | 13 daily activity and energy-expenditure measurements |
| Lag features | Selected metrics at observation lags 1, 2, 3, and 7 |
| Rolling statistics | Means and standard deviations over 3- and 7-observation windows |
| Target | `target_calories_next_day` |

The rolling calculations use preceding observations (the source workflow shifts the series before calculating rolling statistics). Preserve the original feature names and column order when preparing data for the saved estimator.

## 4. Prediction Sequence

This sequence describes inference with the saved model and already prepared feature row. It is not a claim that a particular web application endpoint or upload workflow is currently deployed.

```mermaid
sequenceDiagram
    actor User
    participant UI as Interactive interface
    participant Data as Prepared feature data
    participant Model as Saved Random Forest

    User->>UI: Select user and date
    UI->>Data: Retrieve matching feature row
    Data-->>UI: Return 65 model features
    UI->>Model: Predict next-day Calories
    Model-->>UI: Predicted Calories
    UI-->>User: Show prediction and available comparison data
```

## 5. Model Artifact Relationships

```mermaid
flowchart LR
    Model["random_forest_final.pkl"]
    Metadata["model_metadata.json"]
    FeatureData["fitbit_modeling_features.csv"]
    PredictionData["prediction_results.csv"]
    Config["ui_config.json"]

    Metadata -. "describes model and metrics" .-> Model
    Metadata -. "references modeling data" .-> FeatureData
    Metadata -. "references saved predictions" .-> PredictionData
    Config -. "supports interface configuration" .-> Model
    Config -. "supports interface configuration" .-> PredictionData
```

## 6. Evaluation Snapshot

The committed model metadata records the following holdout evaluation:

| Metric | Value |
|---|---:|
| MAE | 481.73 Calories |
| RMSE | 740.43 Calories |
| R² | 0.2504 |
| Training observations | 555 |
| Test observations | 125 |
| Features | 65 |
| Training users | 32 |
| Test users | 27 |

These values describe the recorded evaluation split. They should not be interpreted as a guarantee of accuracy for new users or future observations.

## Scope and implementation notes

- The diagrams describe the documented research workflow and persisted artifacts.
- The legacy interface is documented as Voilà / Jupyter Widgets.
- A newer Streamlit interface and upload-based forecasting workflow are not represented as implemented here until their source and dependencies are verified in the repository.
- The project is an exploratory activity-data modeling project, not a medical or diagnostic system.
