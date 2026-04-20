# Deployment

## Docker Deployment

The project is fully containerized. The Dockerfile:
1. Installs all Python dependencies
2. Trains and saves ML models at build time
3. Starts FastAPI server on port 8000

```bash
# Build and run
docker-compose up --build

# Run in background
docker-compose up -d

# Stop
docker-compose down
```

---

## Render Deployment (Live URL)

1. Push code to GitHub
2. Go to https://render.com
3. New → Web Service → Connect GitHub repo
4. Select Docker as runtime
5. Click Deploy
6. Get live URL: `https://your-app.onrender.com`

---

## Live URL
🔗 https://cybercrime-risk-prediction.onrender.com

---

## Environment Notes

| Environment | n8n URL |
|---|---|
| Local | `http://localhost:5678/webhook/cybercrime-alert` |
| Docker | `http://host.docker.internal:5678/webhook/cybercrime-alert` |
| Production | Replace with n8n cloud URL |