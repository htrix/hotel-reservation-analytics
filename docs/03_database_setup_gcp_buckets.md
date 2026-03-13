## 3. Database Setup with GCP Buckets

This project uses **Google Cloud Storage (GCS) buckets** as the primary storage layer for raw and processed data, playing a similar role to a database for training workflows.

### 3.1 Prerequisites

- A **Google Cloud Platform (GCP)** project.
- **Billing enabled** on the project.
- **gcloud CLI** installed locally or inside the Jenkins container (see CI-CD docs).
- A **service account** with appropriate permissions (e.g. `Storage Admin` for the dataset bucket).

### 3.2 Create a GCS Bucket

You can create a bucket via the GCP Console or using `gcloud`:

```bash
gcloud config set project YOUR_PROJECT_ID

gcloud storage buckets create gs://YOUR_BUCKET_NAME \
  --location=YOUR_REGION
```

Recommendations:

- Use a **lowercase, globally unique** bucket name (e.g. `hotel-reservations-ml-data`).
- Choose a region close to where your training and deployment will run (e.g. `us-central1`).

### 3.3 Organize Data in the Bucket

Suggested folder structure inside the bucket:

- `raw/` – raw source files (e.g. original CSVs).
- `ingested/` – ingested data snapshots (after basic validation).
- `processed/` – cleaned and feature‑engineered datasets for training.
- `models/` – exported trained models (optional if you also track via MLflow).

Example object paths:

- `gs://YOUR_BUCKET_NAME/raw/hotel_reservations.csv`
- `gs://YOUR_BUCKET_NAME/processed/train.parquet`

### 3.4 Authentication from Local / Notebook Environment

1. **Download service account key (JSON)** from GCP Console.
2. Set the environment variable before running ingestion or training:

```bash
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account-key.json
```

3. In Python, use `google-cloud-storage` (already in `requirements.txt`) to access the bucket.

### 3.5 Using GCS in the Project

Typical patterns:

- **Upload raw data**:
  - Copy local CSV (e.g. `DATASET/Hotel Reservations.csv`) to `gs://YOUR_BUCKET_NAME/raw/`.
- **Data ingestion scripts**:
  - Read from `raw/` or `ingested/` paths.
  - Write versioned outputs to `ingested/` and `processed/`.
- **Training pipeline**:
  - Reads processed data from `processed/`.
  - Optionally writes trained model artifacts to `models/` or to MLflow’s artifact store.

This design decouples **storage** (GCS) from **compute** (local machine, Jenkins, or Cloud Run), which is a common practice in production MLOps systems.

