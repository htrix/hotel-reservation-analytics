## Hotel Reservations Prediction (MLOps Project)

This project predicts whether a hotel reservation will be **honored or cancelled** using machine learning and wraps the workflow into an **end‑to‑end MLOps pipeline** (data → model → app → CI/CD).

The implementation follows the workflow described in `ALL+MATERIALS+-+1/NOTES & WORKFLOW.pdf`:

- **Database & data ingestion**
- **Data processing & feature engineering**
- **Model training with experiment tracking**
- **Data & code versioning**
- **User‑facing Flask application**
- **Containerization with Docker**
- **CI/CD with Jenkins and (optionally) Google Cloud**

---

## 1. Project Structure

Key folders and files:

- `DATASET/` – raw dataset (e.g. `Hotel Reservations.csv`)
- `notebook/` – exploratory data analysis, feature exploration and model experimentation in Jupyter (`notebook.ipynb`, `notebook_first.ipynb`)
- `utils/common_functions.py` – shared Python utilities used across the project
- `requirements.txt` – Python dependencies
- `docs/`
  - `STEPS.md` – detailed Jenkins + Docker setup guide for CI/CD
  - `STEPS FOR CI-CD Deployment on Jenkins.txt` – additional CI/CD notes (if present)
- `ALL+MATERIALS+-+1/NOTES & WORKFLOW.pdf` – high‑level workflow and milestones for this MLOps project
- (Optional in later stages) `pipeline/`, `application.py`, `Dockerfile`, `.github/` or Jenkins configuration – training pipeline, API/UI app, containerization and automation.

Your concrete code and file names may evolve, but they should map logically to this workflow.

---

## 2. Problem Definition

- **Objective**: Predict whether a hotel reservation will be *honored* or *cancelled*.
- **Input features**: Booking details such as number of adults/children, lead time, type of room, meal plan, payment info, etc. (see dataset).
- **Target**: A binary label representing cancellation vs. successful check‑in.
- **Consumers**: Revenue managers, front‑desk operations, and automated booking systems can use the prediction to overbook intelligently, plan staffing, and reduce revenue loss.

---

## 3. End‑to‑End Workflow Overview

High‑level steps (matching the workflow PDF):

1. **Database Setup**
   - Optionally load the raw CSV dataset into a database (e.g. MySQL/PostgreSQL) for centralized storage.
2. **Project Setup**
   - Initialize this repository, create virtual environment, install dependencies, and set up folder structure.
3. **Data Ingestion**
   - Read raw data from the database or CSV (`DATASET/Hotel Reservations.csv`).
   - Save versioned copies of the raw data (for reproducibility).
4. **Data Processing**
   - Handle missing values, outliers, and data quality issues.
   - Encode categorical variables, scale/transform numerical features.
   - Split into train/validation/test sets.
5. **Model Training**
   - Train ML models (e.g. LightGBM, tree‑based models, or other `scikit‑learn` models).
   - Use appropriate metrics (accuracy, precision/recall, ROC AUC, etc.).
6. **Experiment Tracking**
   - Track experiments and metrics with **MLflow** (or a similar tool), logging:
     - Parameters (hyperparameters, feature sets)
     - Metrics (scores on validation/test)
     - Artifacts (models, plots)
7. **Data & Code Versioning**
   - Use **Git** for code versioning.
   - Optionally use dedicated tools for data versioning (or maintain versioned folders for ingested/processed data).
8. **User Application**
   - Wrap the trained model into a **Flask** web application (`application.py`), exposing:
     - A UI or REST endpoint where users submit booking details.
     - A prediction endpoint that returns “Will Cancel / Will Not Cancel” with probability.
9. **Containerization**
   - Use **Docker** to create an image:
     - Build from a Python base image.
     - Install project dependencies (via `pip install -e .` or `requirements.txt`).
     - Run training pipeline once (if desired) and then start the Flask app.
10. **CI/CD with Jenkins**
    - Use Jenkins in Docker (see `docs/STEPS.md`) to:
      - Pull latest code from this repo.
      - Build Docker image.
      - Run tests and/or training pipeline.
      - Deploy/update the running application container.
11. **(Optional) Cloud Deployment**
    - Use Google Cloud SDK (installed inside Jenkins container) to:
      - Push image to a container registry.
      - Deploy the app on a cloud service (e.g. Cloud Run, GKE, or VM).

---

## 4. Environment Setup

### 4.1. Local Python Environment

From the root of the project:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

pip install --upgrade pip
pip install -r requirements.txt
```

`requirements.txt` includes (at minimum):

- `pandas`
- `numpy`
- `scikit-learn`
- `imbalanced-learn`
- `lightgbm`
- `mlflow`
- `flask`
- `seaborn`
- `google-cloud-storage`
- `pyyaml`

### 4.2. Jupyter Notebooks

To explore data and models:

```bash
pip install jupyter
jupyter notebook
```

Open `notebook/notebook.ipynb` or `notebook/notebook_first.ipynb` and run the cells in order (make sure the kernel uses the same virtual environment).

---

## 5. Running the Project Locally

> Note: The exact script names may differ in your repo; adjust commands accordingly.

### 5.1. Data Ingestion & Processing

Run the ingestion/preprocessing component (if present), for example:

```bash
python pipeline/data_ingestion.py
python pipeline/data_processing.py
```

These scripts should:

- Read raw data from `DATASET/` or a database.
- Clean and transform the data.
- Persist processed datasets to a versioned folder.

### 5.2. Model Training

Train the model using the training pipeline script:

```bash
python pipeline/training_pipeline.py
```

Expected responsibilities:

- Load processed data.
- Train models (e.g. LightGBM).
- Log experiments and metrics with MLflow.
- Save the best model artifact to a `models/` directory.

### 5.3. Run the Flask Application

Once a model is trained and saved:

```bash
python application.py
```

Then open `http://localhost:5000` in your browser to access the prediction interface or REST endpoints.

---

## 6. Docker & CI/CD (Summary)

For detailed instructions, see `docs/STEPS.md`. High‑level flow:

1. **Custom Jenkins in Docker**
   - Build and run a Jenkins Docker image (`jenkins-dind`) that has Docker, Python, pip and Google Cloud SDK installed.
2. **Project Dockerfile**
   - Create a `Dockerfile` in the project root that:
     - Uses a `python:slim` base image.
     - Installs system dependencies (e.g. `libgomp1` for LightGBM).
     - Copies project code and installs it (`pip install -e .` or `pip install -r requirements.txt`).
     - Optionally runs `python pipeline/training_pipeline.py` during build.
     - Exposes port `5000` and runs `application.py`.
3. **Build & Run Locally**

   ```bash
   docker build -t hotel-reservations-ml .
   docker run -d -p 5000:5000 hotel-reservations-ml
   ```

4. **Configure Jenkins Pipeline**
   - Jenkins pulls your Git repo.
   - Runs tests / quality checks.
   - Builds and pushes Docker image.
   - Deploys or updates running container (locally or on cloud).

---

## 7. Experiment Tracking with MLflow

- Start an MLflow tracking server (or use the local file‑based backend):

  ```bash
  mlflow ui
  ```

  Then open `http://localhost:5000` or whichever port MLflow uses.

- Log experiments from your training scripts:
  - Parameters: model type, hyperparameters, features.
  - Metrics: evaluation results.
  - Artifacts: plots, confusion matrices, feature importance, and trained models.

---

## 8. Contributing / Extending

Ways to extend this project:

- Add more robust **data validation** (e.g. schema checks).
- Introduce **hyperparameter optimization** and automated model selection.
- Enhance the **frontend** of the Flask app for better UX.
- Add **monitoring** (data drift, model performance in production).
- Integrate a full **cloud deployment** pipeline (Cloud Run / GKE plus managed database).

---


