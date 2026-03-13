## 8. Model Training and Experiment Tracking using MLflow

This document describes how models are trained and how experiments are tracked using **MLflow**.

### 8.1 Training Objectives

- Train a robust classifier that predicts **cancellation vs. non‑cancellation** for each reservation.
- Evaluate models using appropriate metrics (e.g. accuracy, precision, recall, F1, ROC AUC).
- Systematically **track experiments** (parameters, metrics, and artifacts) to enable comparison and reproducibility.

### 8.2 Model Choices

Typical models for this problem:

- **Tree‑based models**:
  - Random Forest
  - Gradient Boosting
  - **LightGBM** (highly efficient for tabular data)
- **Linear models**:
  - Logistic Regression (good baseline).

Because the dataset may be **imbalanced** (fewer cancellations than non‑cancellations or vice versa), use:

- Class weights, or
- `imbalanced-learn` techniques (e.g. SMOTE, undersampling).

### 8.3 MLflow Setup

Install MLflow (already in `requirements.txt`) and start a local UI if needed:

```bash
mlflow ui
```

By default, MLflow uses a local file‑based backend; you can configure a remote tracking server later if desired.

### 8.4 Training Script Responsibilities

A dedicated training script (e.g. `pipeline/training_pipeline.py` or `pipeline/train.py`) should:

- Load **processed data** (from local or GCS).
- Split into train/validation/test sets (if not already split).
- Define and train a model (or multiple models).
- Evaluate using chosen metrics.
- Log results to MLflow:
  - **Parameters**: model type, hyperparameters, preprocessing decisions.
  - **Metrics**: accuracy, precision, recall, F1, ROC AUC, etc.
  - **Artifacts**: confusion matrix, ROC curve, feature importance plots, and the trained model itself.

### 8.5 Example MLflow Logging Pattern

Conceptual pattern (simplified):

```python
import mlflow
import mlflow.sklearn

with mlflow.start_run():
    mlflow.log_param("model_type", "lightgbm")
    mlflow.log_params({"num_leaves": 31, "learning_rate": 0.05})

    # train model ...

    mlflow.log_metric("roc_auc", roc_auc)
    mlflow.log_metric("f1_score", f1)

    # log model
    mlflow.sklearn.log_model(model, artifact_path="model")
```

### 8.6 Selecting the Best Model

Using the MLflow UI:

- Compare runs by metrics (e.g. ROC AUC) and parameters.
- Select the **best performing run**.
- Download/export the corresponding model artifact for deployment.

You can also script this process:

- Query runs via the MLflow API.
- Automatically mark the best model and move it to a dedicated location (e.g. `models/production/`).

### 8.7 Reproducibility

To ensure results are reproducible:

- Fix random seeds where applicable.
- Log the **data version** and **code commit hash** as MLflow tags or params.
- Save configuration files (e.g. `config.yaml`) as artifacts.

This integration of **training** and **experiment tracking** is central to the project’s MLOps design.

