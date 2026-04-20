# System Architecture

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Python 3.11 | All backend logic |
| ML Framework | Scikit-learn | Logistic Regression + Random Forest |
| Data Processing | Pandas, NumPy | Feature engineering, data manipulation |
| Data Generation | Faker | Synthetic complaint dataset |
| Backend API | FastAPI + Uvicorn | REST API serving predictions |
| Frontend | HTML + Leaflet.js | GIS map and complaint form |
| Alert Routing | n8n | Webhook-based alert automation |
| Notifications | Twilio WhatsApp API | WhatsApp alerts to authorities |
| Containerization | Docker + Docker Compose | Deployment packaging |
| Cloud Hosting | Render | Live public URL |
| Data Storage | CSV files | No database — flat file storage |

---

## Data Flow

Citizen files complaint
↓
POST /predict (FastAPI)
↓
Feature Engineering (scale, encode, transform)
↓
Model 1: Logistic Regression → Risk Score (0–1) + HIGH/LOW
Model 2: Random Forest → Predicted Withdrawal City
↓
If HIGH or CRITICAL → POST to n8n webhook
↓
n8n → Twilio → WhatsApp alert to authorities
↓
Response returned to frontend with full prediction
↓
GIS Map updated | LEA Dashboard updated

---

## Project Structure

CYBERCRIME-RISK-PREDICTION/
├── backend/
│   ├── main.py              ← FastAPI app + all endpoints
│   ├── models/              ← Trained ML model files (.pkl)
│   └── requirements.txt
├── frontend/
│   ├── index.html           ← GIS Map Dashboard
│   ├── predict.html         ← Complaint Input Form
│   ├── lea.html             ← LEA Intelligence Interface
│   └── reports.html         ← EDA & Analytics Reports
├── eda_plots/               ← Generated chart images
├── cybercrime_dataset.csv   ← Synthetic dataset
├── city_risk_stats.csv      ← City risk intelligence
├── generated_alerts.json    ← Alert log
├── Dockerfile
└── docker-compose.yml

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | GIS Map Dashboard |
| GET | `/predict-form` | Complaint Input Form |
| GET | `/lea` | LEA Dashboard |
| GET | `/reports` | Analytics Reports |
| POST | `/predict` | Run ML prediction on complaint |
| GET | `/city-risk` | Get city risk stats for map |
| GET | `/alerts` | Get all alerts (static + session) |
| GET | `/health` | Health check |