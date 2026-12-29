# Customer Churn Prediction & Retention Analytics

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![ML](https://img.shields.io/badge/ML-Scikit--Learn-orange.svg)](https://scikit-learn.org)
[![API](https://img.shields.io/badge/API-FastAPI-green.svg)](https://fastapi.tiangolo.com)
[![Dashboard](https://img.shields.io/badge/Dashboard-Streamlit-red.svg)](https://streamlit.io)
[![ROC-AUC](https://img.shields.io/badge/ROC--AUC-0.86-brightgreen.svg)](#)

> 🚀 Live Demo: [Add Streamlit Cloud URL here]

## Executive Summary

This end-to-end analytics project uses a SQLite relational model and SQL feature engineering to prepare 5,000 customer records for churn prediction. XGBoost with SHAP explainability and K-Means segmentation identify at-risk customers and actionable retention segments, while BI exports, a Streamlit dashboard, and FastAPI enable analyst and stakeholder workflows.

## Key Results & Business Impact

### Model Performance

| Metric | Test-Set Value |
|--------|----------------|
| Accuracy | **81%** |
| ROC-AUC | **0.86** |
| Precision | **76%** |
| Recall | **71%** |
| F1-Score | **73%** |

### Top 5 Churn Drivers

1. `failed_payments_30d`
2. `total_sessions_30d`
3. `auto_renew`
4. `avg_session_minutes_30d`
5. `support_tickets_30d`

### Simulated Business Estimates

> **Important transparency note:** The following ROI and revenue figures are **simulated / modeled business estimates based on a synthetic dataset of 5,000 customers**:

- Revenue at risk: **₹4.5M**
- Monthly loss: **₹659K**
- Projected annual savings: **₹1.82M**
- Net savings: **₹804K**
- Modeled ROI: **9.5x**

These estimates reflect scenario assumptions, not audited financial outcomes.

## Dashboard & Visual Previews

### Existing Analysis Visualizations

![ROC Curve](outputs/plots/roc_curve.png)

![Confusion Matrix](outputs/plots/confusion_matrix_t50.png)

![Feature Importance](outputs/plots/feature_importance.png)

![Global Feature Importance](outputs/plots/global_feature_importance.png)

### Streamlit Dashboard

<!-- Add docs/assets/streamlit_dashboard.png -->

### BI Dashboard

<!-- Add docs/assets/bi_dashboard.png -->

> The BI preview should replace this placeholder after exporting a Power BI or Tableau dashboard screenshot.

## Tech Stack

| Area | Technologies |
|------|--------------|
| Data & SQL | Python, pandas, NumPy, SQLite |
| Machine Learning | scikit-learn, XGBoost, SHAP |
| Deployment | FastAPI, Uvicorn, Pydantic, Streamlit |
| Visualization & BI | matplotlib, Plotly, Tableau / Power BI |
| Monitoring & Testing | PSI drift detection, pytest |

## Dataset & SQL Pipeline

- Six SQLite tables: `customers`, `subscriptions`, `transactions`, `app_events_daily`, `support_tickets`, and `churn_labels`
- SQL aggregations produce the 30-day behavioral features used in the ML dataset
- ML dataset contains **17 features** plus the target variable
- Synthetic customer base: **5,000 customers**
- Overall churn rate: approximately **22%**
- Key engineered features include `failed_payments_30d`, `total_sessions_30d`, `auto_renew`, `avg_session_minutes_30d`, and `support_tickets_30d`

The pipeline generates a relational database, builds an analysis-ready dataset, compares models, explains predictions, segments customers, and exports BI-ready outputs.

## Quick Start Guide

### 1. Create an environment and install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Build the SQLite database and ML dataset

```bash
python generate_dataset.py
python src/db_setup.py
python src/load_to_sqlite.py
python src/build_final_dataset.py
```

### 3. Train and explain the model

```bash
python src/preprocess.py
python src/train_models.py
python src/explain.py
```

### 4. Generate customer segments and BI exports

```bash
python src/segmentation.py
python src/retention_strategy.py
python src/build_bi_dataset.py
```

### 5. Launch the API

```bash
pip install -r requirements_api.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 6. Launch Streamlit

```bash
pip install -r requirements_streamlit.txt
streamlit run streamlit_app/Home.py
```

## API Usage

The API exposes single and batch prediction endpoints. API documentation is available at `http://localhost:8000/docs` while the server is running.

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "C001",
    "plan_type": "Premium",
    "monthly_price": 999,
    "age": 28,
    "gender": "Male",
    "location": "Mumbai",
    "device_type": "Android",
    "acquisition_channel": "Organic",
    "auto_renew": 1,
    "total_sessions_30d": 45,
    "avg_session_minutes_30d": 25.5,
    "total_crashes_30d": 2,
    "failed_payments_30d": 0,
    "total_amount_success_30d": 999.0,
    "support_tickets_30d": 0,
    "avg_resolution_time_30d": 0.0
  }'
```

Example response:

```json
{
  "customer_id": "C001",
  "churn_probability": 0.15,
  "churn_prediction": 0,
  "risk_category": "Low"
}
```

See [`README_API.md`](README_API.md) for endpoint details and [`README_STREAMLIT.md`](README_STREAMLIT.md) for dashboard setup.

## Testing, Monitoring & BI Integration

### Run tests

```bash
pip install -r requirements_test.txt
pytest tests/ -v
```

### Generate a monitoring baseline

```bash
python monitoring/monitor.py
```

### Detect distribution drift

```bash
python monitoring/drift.py
```

- PSI interpretation: `< 0.1` indicates no drift, `0.1–0.2` indicates moderate drift, and `>= 0.2` suggests retraining.
- BI-ready data is generated to `bi/tableau_ready_dataset.csv`; KPI definitions and the text dashboard wireframe are in [`bi/churn_kpis.md`](bi/churn_kpis.md) and [`bi/dashboard_wireframe.md`](bi/dashboard_wireframe.md).
- Testing guidance is available in [`docs/testing_guide.md`](docs/testing_guide.md).

## Project Structure

```text
churn_project/
├── app/                 # FastAPI application
├── bi/                  # BI-ready CSV, KPI definitions, and wireframe
├── data/                # Raw and processed data
├── docs/                # Architecture and project documentation
├── generate_dataset.py
├── monitoring/          # Baseline and PSI drift monitoring
├── notebooks/           # EDA, training, and explainability notebooks
├── outputs/             # Metrics, scores, segments, models, and plots
├── src/                 # Database, ML pipeline, scoring, and BI modules
├── streamlit_app/       # Streamlit dashboard
├── tests/               # Data, API, and model tests
├── README_API.md
├── README_STREAMLIT.md
└── requirements*.txt
```

## Documentation

- [`docs/architecture.md`](docs/architecture.md) - system design and data flow
- [`docs/business_summary.md`](docs/business_summary.md) - business value and use cases
- [`docs/ml_summary.md`](docs/ml_summary.md) - model methodology and evaluation
- [`docs/results.md`](docs/results.md) - findings and performance
- [`docs/testing_guide.md`](docs/testing_guide.md) - test strategy and CI/CD
- [`docs/project_plan.md`](docs/project_plan.md) - 10-day project plan

## Author

- **Girish Prakash Mahajan**
- Email: `prakashmahajan075@gmail.com`
- LeetCode: [https://leetcode.com/u/GIRISHMAHAJAN/](https://leetcode.com/u/GIRISHMAHAJAN/)
- GitHub: [https://github.com/Girish3012-AD](https://github.com/Girish3012-AD)
- LinkedIn / Portfolio: `[Add links here]`

## License

Licensed under the [MIT License](LICENSE).

<img width="1797" height="957" alt="Screenshot 2026-12-29 235850" src="https://github.com/user-attachments/assets/ea2e244a-cd2a-4a8d-846d-56765f6f8da3" />

<img width="1548" height="957" alt="Screenshot 2026-12-30 000158" src="https://github.com/user-attachments/assets/5facba86-e8f8-470b-a69c-ec6c05f0b685" />
<img width="1515" height="933" alt="Screenshot 2026-12-29 235942" src="https://github.com/user-attachments/assets/1ad72fe4-d090-45b2-831c-53b92a0a058c" />

<img width="1516" height="937" alt="Screenshot 2026-12-29 235806" src="https://github.com/user-attachments/assets/ba644cbc-14cf-4a18-a152-0d8d2de22fe0" />
