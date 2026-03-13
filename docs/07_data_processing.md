## 7. Data Processing

This document outlines the **data processing and feature engineering** steps applied to the hotel reservation dataset before model training.

### 7.1 Objectives

- Clean and transform raw data into a **model‑ready** format.
- Handle **missing values, outliers, and inconsistent entries**.
- Encode **categorical features** and scale/transform **numerical features** when necessary.
- Split data into **train/validation/test** sets in a reproducible way.

### 7.2 Typical Processing Steps

Exact details may vary by implementation, but a standard pipeline includes:

1. **Schema validation**:
   - Ensure required columns are present.
   - Check data types (e.g. numeric vs categorical).
2. **Missing value handling**:
   - Drop rows/columns with excessive missingness, or
   - Impute (mean/median for numeric, mode or special category for categorical).
3. **Outlier treatment**:
   - Cap or transform extreme values in numerical features (e.g. using quantiles).
4. **Feature engineering**:
   - Derive features such as:
     - Length of stay.
     - Weekend vs. weekday ratios.
     - Time until arrival (lead time buckets).
   - Encode temporal features (month, season, weekday).
5. **Categorical encoding**:
   - One‑hot encoding for nominal categories.
   - Target or frequency encoding if appropriate (and used carefully to avoid leakage).
6. **Scaling/normalization** (if required by the model):
   - Standardization or min‑max scaling for models sensitive to feature scale.
7. **Train/validation/test split**:
   - Use deterministic splits (e.g. with fixed `random_state`) to ensure reproducibility.

### 7.3 Implementation Pattern

Implement processing logic in a dedicated module (e.g. `pipeline/data_processing.py`) that:

- Accepts **ingested data paths** (local or GCS) from configuration.
- Applies the full set of transformations.
- Saves the processed datasets to:
  - Local `artifacts/processed/{timestamp}/...`
  - Or `gs://YOUR_BUCKET_NAME/processed/{timestamp}/...`
- Optionally saves transformation artifacts (e.g. fitted scalers or encoders) for use in production.

### 7.4 Reuse Between Training and Inference

To avoid **train‑serve skew**:

- Encapsulate preprocessing in reusable components (e.g. `sklearn` Pipelines, custom transformer classes, or shared functions).
- Use the **same preprocessing** at training time and in the Flask app:
  - Persist encoders/scalers with the model (using joblib/pickle).
  - Load them in the app before making predictions.

### 7.5 Logging and Monitoring

Track and review:

- Number of rows and columns before/after processing.
- Distributions of key features after transformation.
- Any dropped or capped outliers.

You can log these as artifacts or metrics in MLflow to keep a record of how the data evolved across experiments.

