## 9. Training Pipeline and Data & Code Versioning

This document explains how the **end‑to‑end training pipeline** is structured and how **data and code versioning** are handled.

### 9.1 Training Pipeline Overview

The training pipeline orchestrates the main steps:

1. **Data ingestion** (from local/GCS).
2. **Data processing** (cleaning, feature engineering).
3. **Model training** (with MLflow tracking).
4. **Model evaluation and selection**.
5. **Artifact saving** (models, preprocessors, metrics).

These steps can be implemented as:

- Separate scripts under `pipeline/` that are called in sequence, or
- A single orchestrator script (e.g. `pipeline/training_pipeline.py`) that calls modular functions.

### 9.2 Example Pipeline Execution

Conceptually:

```bash
python pipeline/data_ingestion.py
python pipeline/data_processing.py
python pipeline/training_pipeline.py
```

Or a single command:

```bash
python pipeline/training_pipeline.py  # which internally runs all steps
```

The pipeline should read configuration (paths, hyperparameters, etc.) from a central config file so that behavior is consistent across environments.

### 9.3 Data Versioning

To track data versions:

- Use **timestamped folders** for ingested and processed data:
  - `artifacts/ingested/{timestamp}/...`
  - `artifacts/processed/{timestamp}/...`
- In GCS:
  - `gs://YOUR_BUCKET_NAME/ingested/{timestamp}/...`
  - `gs://YOUR_BUCKET_NAME/processed/{timestamp}/...`

Record the data paths and timestamps in:

- MLflow runs (as params or tags).
- Optional metadata files (e.g. JSON/YAML) that store which data version was used for each training run.

### 9.4 Code Versioning (Git)

Code is versioned using **Git**:

- Commit changes frequently with meaningful messages.
- Use branches for new features or experiments.
- Tag releases that correspond to important model versions or deployments.

Best practice:

- Log the **Git commit hash** in MLflow so you can map each experiment to the exact code state:

  - As an MLflow param or tag (e.g. `git_commit`).

### 9.5 Model and Pipeline Artifacts

Store artifacts such as:

- Trained models (pickled or saved via MLflow).
- Preprocessing objects (scalers, encoders).
- Evaluation reports and plots.

Artifacts can be saved locally under `models/` and/or in GCS or MLflow’s artifact store. The Flask app should load the production‑approved model and associated preprocessing artifacts.

### 9.6 Automation and CI Integration

In the CI‑CD setup (Jenkins + Docker + Cloud Run):

- The training pipeline can be triggered:
  - On demand (manual Jenkins job).
  - On a schedule.
  - On new data arrival or new code commits.
- Each run:
  - Pulls the latest code from Git.
  - Uses a defined data version.
  - Logs results to MLflow.
  - Optionally updates the deployed model if performance improves.

This disciplined approach to **pipelines** and **versioning** ensures the ML system remains reliable and auditable over time.

