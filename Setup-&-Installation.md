# Setup & Installation

## Prerequisites
- Python 3.11+
- Docker Desktop
- Git

---

## Option 1 — Run Locally

**Step 1 — Clone the repo:**
```bash
git clone https://github.com/YOUR_USERNAME/CYBERCRIME-RISK-PREDICTION.git
cd CYBERCRIME-RISK-PREDICTION
```

**Step 2 — Install dependencies:**
```bash
pip install fastapi uvicorn scikit-learn pandas numpy joblib python-multipart requests
```

**Step 3 — Train and save models:**
```bash
python generate_dataset.py
python feature_engineering.py
python train_models.py
python generate_risk_intelligence.py
```

**Step 4 — Save ML models for API:**
```bash
python -c "
import pandas as pd, numpy as np, joblib, os
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.preprocessing import LabelEncoder, StandardScaler
from sklearn.model_selection import train_test_split
# (run the full training script)
"
```

**Step 5 — Start the server:**
```bash
python -m uvicorn backend.main:app --reload --port 8000
```

**Step 6 — Open browser:**
- GIS Map: `http://localhost:8000`
- Complaint Form: `http://localhost:8000/predict-form`
- LEA Dashboard: `http://localhost:8000/lea`
- Reports: `http://localhost:8000/reports`

---

## Option 2 — Run with Docker (Recommended)

**Step 1 — Clone the repo:**
```bash
git clone https://github.com/YOUR_USERNAME/CYBERCRIME-RISK-PREDICTION.git
cd CYBERCRIME-RISK-PREDICTION
```

**Step 2 — Build and run:**
```bash
docker-compose up --build
```

**Step 3 — Open browser:**
`http://localhost:8000`

That's it. Docker handles everything automatically.

---

## n8n Alert Setup (Optional)

1. Run n8n: `npx n8n`
2. Go to `http://localhost:5678`
3. Create webhook node with path: `cybercrime-alert`
4. Add Twilio node for WhatsApp
5. Activate workflow