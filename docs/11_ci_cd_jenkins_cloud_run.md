## 11. CI-CD Deployment using Jenkins and Google Cloud Run

This document summarizes the **CI-CD pipeline** for building, testing, and deploying the project using **Jenkins**, **Docker**, and **Google Cloud Run**.

> For detailed step‑by‑step Jenkins and Docker instructions, see:
> - `CI-CD Deployment/STEPS.md`
> - `CI-CD Deployment/STEPS FOR CI-CD Deployment on Jenkins.txt`

### 11.1 Objectives

- Automate:
  - Code checkout from Git.
  - Docker image build and test.
  - (Optional) training pipeline run.
  - Deployment to **Google Cloud Run**.
- Enable repeatable, one‑click or trigger‑based deployments.

### 11.2 Jenkins in Docker

Using the provided guides:

- Build a custom Jenkins Docker image (`jenkins-dind`) that:
  - Is based on `jenkins/jenkins:lts`.
  - Has Docker installed.
  - Has Python and pip installed.
  - (Optionally) has Google Cloud SDK installed for deployment.
- Run the Jenkins container and access it via `http://localhost:8080`.
- Install suggested plugins and create a Jenkins user.

### 11.3 Project Dockerfile

The project `Dockerfile` (see CI docs) typically:

- Uses a base image `python:slim`.
- Installs system dependencies (e.g. `libgomp1` for LightGBM).
- Copies project code into `/app`.
- Installs the project in editable mode (`pip install -e .`) or via `requirements.txt`.
- Optionally runs the training pipeline during build:

  - `RUN python pipeline/training_pipeline.py`

- Exposes port **5000** and runs the Flask app:

  - `CMD ["python", "application.py"]`

### 11.4 Jenkins Pipeline (High Level)

A Jenkins pipeline (declarative or freestyle) should:

1. **Checkout code** from your Git repository.
2. **Build Docker image**:

   ```bash
   docker build -t hotel-reservations-ml .
   ```

3. **Run tests / checks** (if configured).
4. **Authenticate to GCP** (service account with proper IAM roles).
5. **Tag and push the image** to a container registry (e.g. Artifact Registry or Container Registry).
6. **Deploy to Cloud Run** using `gcloud`:

   ```bash
   gcloud run deploy hotel-reservations-service \
     --image=REGION-docker.pkg.dev/YOUR_PROJECT_ID/REPO_NAME/hotel-reservations-ml:TAG \
     --platform=managed \
     --region=YOUR_REGION \
     --allow-unauthenticated
   ```

### 11.5 Google Cloud Run Service

Cloud Run will:

- Run the containerized Flask app.
- Autoscale based on incoming traffic.
- Expose a public HTTPS endpoint that users or other services can call.

Configuration notes:

- Ensure the container listens on the port provided by Cloud Run (via the `PORT` environment variable) or map it appropriately in the app.
- Set environment variables for:
  - GCS bucket names.
  - MLflow tracking URI (if needed).
  - Any other configuration your app depends on.

### 11.6 Security and Permissions

Key IAM considerations:

- Service account used by Jenkins/Cloud Run should have:
  - Permissions to **pull images** from your container registry.
  - Access to GCS buckets storing data and/or models.
  - Optional access to MLflow backend (if remote and secured).

Avoid hard‑coding secrets; instead use:

- Secret Manager.
- Encrypted credentials in Jenkins.
- Environment variables injected at runtime.

### 11.7 Monitoring and Updates

Once CI-CD is configured:

- Any new push to a main branch (or a specific branch) can trigger:
  - Docker build.
  - Optional new training run.
  - Cloud Run deployment.
- Monitor:
  - Application logs (via Cloud Logging).
  - Health of Cloud Run service (latency, error rates).
  - Model performance (via periodic evaluations and MLflow).

This CI-CD setup ensures your hotel reservations model can be **continuously improved and safely redeployed** as data, code, and requirements evolve.

