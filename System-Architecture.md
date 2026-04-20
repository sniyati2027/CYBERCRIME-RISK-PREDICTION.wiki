System Architecture

## Tech Stack

| Layer | Technology | Purpose |
|------|-----------|---------|
| Language | Python 3.11 | Backend logic |
| ML Framework | Scikit-learn | Logistic Regression & Random Forest models |
| Data Processing | Pandas, NumPy | Feature engineering & data manipulation |
| Data Generation | Faker | Synthetic complaint dataset creation |
| Backend API | FastAPI + Uvicorn | REST API for serving predictions |
| Frontend | HTML + Leaflet.js | GIS map visualization & complaint form |
| Alert Routing | n8n | Webhook-based alert automation |
| Notifications | Twilio WhatsApp API | Sends alerts to authorities |
| Containerization | Docker + Docker Compose | Packaging & deployment |
| Cloud Hosting | Render | Public deployment |
| Data Storage | CSV files | Flat-file storage (no database) |

---

## Data Flow

1. Citizen submits complaint
   └── POST /predict (FastAPI)

2. Backend Processing
   └── Feature Engineering
       • Scaling
       • Encoding
       • Transformation

3. Machine Learning Models
   ├── Logistic Regression
   │     → Risk Score (0–1)
   │     → Classification (HIGH / LOW)
   │
   └── Random Forest
         → Predicted Withdrawal City

4. Alert Trigger System
   └── If risk = HIGH or CRITICAL
         → Send request to n8n Webhook

5. Notification Pipeline
   └── n8n → Twilio → WhatsApp Alert to Authorities

6. Response Handling
   └── Prediction returned to frontend

7. UI Updates
   ├── GIS Map updated
   └── LEA Dashboard updated

---

## Project Structure

CYBERCRIME-RISK-PREDICTION/
│
├── backend/
│   ├── main.py              # FastAPI app & endpoints
│   ├── models/              # Trained ML models (.pkl)
│   └── requirements.txt
│
├── frontend/
│   ├── index.html           # GIS Map Dashboard
│   ├── predict.html         # Complaint Input Form
│   ├── lea.html             # LEA Intelligence Dashboard
│   └── reports.html         # EDA & Analytics Reports
│
├── eda_plots/               # Generated charts
├── cybercrime_dataset.csv   # Synthetic dataset
├── city_risk_stats.csv      # City-level risk insights
├── generated_alerts.json    # Alert logs
│
├── Dockerfile
└── docker-compose.yml


## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | / | GIS Map Dashboard |
| GET | /predict-form | Complaint Input Form |
| GET | /lea | Law Enforcement Dashboard |
| GET | /reports | Analytics Reports |
| POST | /predict | Run ML prediction on complaint |
| GET | /city-risk | Retrieve city risk statistics |
| GET | /alerts | Fetch all alerts (static + session) |
| GET | /health | Health check endpoint |
