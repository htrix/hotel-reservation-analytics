## 5. Data Ingestion with GCP

This document describes how raw hotel reservation data is ingested into the project using **Google Cloud Storage (GCS)** as the main storage backend.

### 5.1 Objectives

- **Centralize** raw and ingested data in a single GCS bucket.
- **Version** ingested snapshots to enable reproducible experiments.
- **Validate** basic schema and data quality during ingestion.

### 5.2 Data Sources

Typical raw sources:

- Local CSV file: `DATASET/Hotel Reservations.csv`.
- (Optional) Database export or external data feeds.

The ingestion step uploads or syncs these sources into GCS under `raw/` and then produces cleaned/validated copies under `ingested/`.

### 5.3 Ingestion Flow Overview

1. **Read raw data**:
   - From local disk (`DATASET/`) or directly from `gs://YOUR_BUCKET_NAME/raw/`.
2. **Basic validation**:
   - Check columns, data types, and missing values at a high level.
   - Optionally drop obvious duplicates or incorrect rows.
3. **Write ingested outputs**:
   - Save **versioned** ingested files to:
     - Local path (e.g. `artifacts/ingested/{timestamp}/...`)
     - GCS path (e.g. `gs://YOUR_BUCKET_NAME/ingested/{timestamp}/...`)
4. **Log ingestion metadata**:
   - Timestamp, input source locations, row counts.
   - Optionally record these in a metadata file or MLflow run.

### 5.4 GCS Access in Python

Accessing GCS (using `google-cloud-storage`):

```python
from google.cloud import storage

client = storage.Client()  # uses GOOGLE_APPLICATION_CREDENTIALS
bucket = client.bucket("YOUR_BUCKET_NAME")
blob = bucket.blob("raw/hotel_reservations.csv")
blob.download_to_filename("DATASET/Hotel Reservations.csv")
```

You can also upload ingested data:

```python
ingested_path = "ingested/2025-01-10/hotel_reservations.parquet"
blob = bucket.blob(ingested_path)
blob.upload_from_filename("local_ingested.parquet")
```

### 5.5 Ingestion Script Responsibilities

A dedicated ingestion script (e.g. `pipeline/data_ingestion.py`) should:

- Read configuration (e.g. from `config.yaml`) for:
  - Source (local vs GCS).
  - Destination paths (local/GCS).
- Perform basic schema checks:
  - Required columns present.
  - Column types compatible with downstream processing.
- Save outputs and log metadata (paths, counts, timestamp).

### 5.6 Error Handling and Logging

For production‑grade ingestion:

- Use a logging framework (`logging` module) instead of `print`.
- Fail fast on **critical issues** (missing required columns, corrupted files).
- Warn on **soft issues** (unexpected categories, minor missingness) and optionally continue.

This ingestion stage is the foundation for reliable downstream **data processing**, **training**, and **deployment**.

