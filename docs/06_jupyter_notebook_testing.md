## 6. Jupyter Notebook Testing

This document describes how to use Jupyter notebooks for **exploratory data analysis (EDA)**, **feature exploration**, and **prototype model development**, and how to keep that work aligned with the production pipeline.

### 6.1 Launching Notebooks

From the project root:

```bash
source venv/bin/activate  # ensure virtual env is active
pip install jupyter       # if not already installed
jupyter notebook
```

Open:

- `notebook/notebook.ipynb`
- `notebook/notebook_first.ipynb`

Ensure the selected **kernel** corresponds to your project virtual environment.

### 6.2 Typical Notebook Workflow

Within the notebook:

- **Import libraries**:
  - `pandas`, `numpy`, `matplotlib`, `seaborn`, `sklearn`, etc.
- **Load data**:
  - From local CSV (`notebook/train.csv` or `DATASET/Hotel Reservations.csv`).
  - Or, via GCS paths using `google-cloud-storage` (if you want to mirror production).
- **EDA**:
  - Inspect distributions, correlations, missingness patterns.
  - Explore categorical vs numerical features.
- **Prototype models**:
  - Try baseline models (e.g. logistic regression, random forest, LightGBM).
  - Evaluate metrics and compare quickly.

### 6.3 Best Practices for Notebook Testing

- **Run cells top‑to‑bottom** to avoid state inconsistencies.
- Keep **data loading and preprocessing logic** as close as possible to the production pipeline:
  - If you implement preprocessing in `utils/` or `pipeline/`, import and use those functions instead of duplicating logic.
- Clearly separate:
  - EDA/visualization cells.
  - Modeling/prototyping cells.
  - Any one‑off experiments.

### 6.4 From Notebook to Pipeline

After validating ideas in notebooks:

- Move stable logic (data cleaning, feature engineering, model configs) into **Python modules** under:
  - `utils/`
  - `pipeline/data_processing.py`
  - `pipeline/training_pipeline.py`
- Keep notebooks as **documentation and experimentation artifacts**, not as the only place where important logic lives.

### 6.5 Lightweight Testing Within Notebooks

You can perform quick checks in notebooks before codifying them into tests:

- Validate shapes and column names after transformations.
- Sanity‑check metric calculations.
- Compare new features or model versions side‑by‑side.

For deeper testing, add automated tests (e.g. with `pytest`) that exercise the same logic implemented in your Python modules.

