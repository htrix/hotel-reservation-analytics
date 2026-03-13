## 10. User App Building using Flask and ChatGPT

This document describes the **user‑facing application** built with **Flask** and how tools like **ChatGPT** can assist during development.

### 10.1 Objectives

- Expose the trained model via a simple **web interface** and/or **REST API**.
- Allow users to input reservation details and receive:
  - A **prediction** (cancel vs. not cancel).
  - Optionally, a **probability score**.

### 10.2 Flask Application Structure

A typical Flask app for this project (`application.py`) will:

- Load:
  - The **trained model** artifact.
  - Any **preprocessing objects** (encoders, scalers).
- Define routes such as:
  - `GET /` – returns a home page with a form for input.
  - `POST /predict` – accepts input data and returns prediction results.
- Run on port **5000** (as configured in the Dockerfile).

Example conceptual flow:

1. User fills out a form with reservation features (dates, guests, room type, etc.).
2. Flask app:
   - Validates and preprocesses inputs using the same logic as the training pipeline.
   - Calls the model’s `predict` or `predict_proba` method.
   - Renders the result back to the user.

### 10.3 API Design (Optional)

In addition to an HTML form, the app can provide a JSON‑based API:

- `POST /api/predict`
  - Request body: JSON with feature values.
  - Response: JSON with prediction and probability.

This enables integration with other services or front‑ends.

### 10.4 Using ChatGPT During Development

ChatGPT can help with:

- Designing routes and request/response schemas.
- Drafting Flask boilerplate code and templates.
- Converting notebook logic (EDA, preprocessing, model loading) into clean, modular Python functions.
- Writing documentation and comments that clarify non‑obvious implementation details.

When using ChatGPT:

- Keep **data privacy** in mind – do not paste sensitive credentials or proprietary data.
- Use generated code as a starting point and review it carefully before integrating into production.

### 10.5 Integration with the MLOps Pipeline

The Flask app should:

- Load the same **model version** that was promoted from the training/MLflow workflow.
- Use the **same preprocessing pipeline** used during training to avoid discrepancies.
- Be packaged into a Docker image together with the model and dependencies so that:
  - It can be run locally with `docker run`.
  - It can be deployed to **Cloud Run** or other container platforms.

This user app is the main interface between stakeholders and the trained model, turning experimental ML work into a usable product.

