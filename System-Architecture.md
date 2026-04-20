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