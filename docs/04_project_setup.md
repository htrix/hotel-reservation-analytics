## 4. Project Setup

This document explains how to set up the **local development environment** and project structure for the hotel reservations MLOps project.

### 4.1 Clone the Repository

```bash
git clone <YOUR_REPO_URL>.git
cd "Hotel prediction"
```

Ensure that Git is configured with your user name and email.

### 4.2 Create and Activate Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

Upgrade `pip`:

```bash
pip install --upgrade pip
```

### 4.3 Install Python Dependencies

Install all base dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

Key libraries:

- `pandas`, `numpy`, `scikit-learn`, `imbalanced-learn`, `lightgbm`
- `mlflow` for experiment tracking
- `flask` for the user app
- `seaborn` and `matplotlib` for EDA/visualizations
- `google-cloud-storage` and `pyyaml` for cloud and configuration handling

Install Jupyter for notebook work:

```bash
pip install jupyter
```

### 4.4 Recommended Project Layout

Typical layout (your repo may evolve over time):

- `DATASET/` – raw dataset files.
- `notebook/` – notebooks for EDA and experimentation.
- `utils/` – shared utilities (e.g. `common_functions.py`).
- `pipeline/` – data ingestion, processing, and training pipelines.
- `models/` – trained model artifacts (if stored locally).
- `docs/` – documentation (this folder).
- `CI-CD Deployment/` – Jenkins, Docker, and deployment guides.
- `application.py` – Flask application entry point.
- `Dockerfile` – container image definition.
- `requirements.txt` – Python dependencies.

### 4.5 Environment Variables and Configuration

Use environment variables or YAML configuration files to avoid hard‑coding secrets and paths:

- GCP project ID and bucket name.
- MLflow tracking URI (if using a remote tracking server).
- Database or storage credentials.

Example pattern:

- `config/config.yaml` to define:
  - Data paths (local/GCS).
  - Model parameters.
  - Training and evaluation settings.

### 4.6 Quality and Tooling (Optional but Recommended)

To make the project more production‑ready:

- Add **formatters/linters** (e.g. `black`, `flake8`, `isort`).
- Add **tests** under `tests/` and run them in CI.
- Set up **pre‑commit hooks** to enforce code quality before committing.

This setup document, along with `README.md`, should be your starting point before moving on to data ingestion and the rest of the pipeline.

