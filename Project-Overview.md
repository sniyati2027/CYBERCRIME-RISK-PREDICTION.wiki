# Project Overview

## Problem Statement

The National Cybercrime Reporting Portal (NCRP) receives approximately **8,000 complaints daily**. The number is rising. Currently the system is reactive — complaints come in, LEAs act after the fact. By then the money is already withdrawn and gone.

**The goal:** Build a proactive system that predicts WHERE and WHEN the money will be withdrawn — giving authorities a window to intervene.

---

## Objectives

1. Predict if an incoming complaint is **High Risk** (amount > ₹50,000 withdrawn within 2 hours)
2. Predict the likely **withdrawal city** so police can be deployed there
3. Generate **real-time alerts** to law enforcement and banks
4. Provide a **GIS dashboard** for visual monitoring of risk zones
5. Give LEAs an **intelligence interface** to access reports and alert history

---

## Key Deliverables

| Component | Description | Status |
|---|---|---|
| Predictive Analytics Engine | ML models for risk prediction and withdrawal city forecasting | ✅ Complete |
| Risk Heatmap Dashboard | Interactive GIS map with drill-down filters | ✅ Complete |
| Law Enforcement Interface | LEA dashboard with alerts, reports, city intelligence | ✅ Complete |
| Alert & Notification System | Real-time WhatsApp alerts via n8n + Twilio | ✅ Complete |
| Analytics Reports Page | Full EDA, model results, pipeline visualization | ✅ Complete |
| Docker Deployment | Containerized and deployed on Render | ✅ Complete |

---

## Scope

- **Data:** Synthetic dataset of 10,000 complaints modelled on real NCRP patterns
- **Geography:** 10 major Indian cities — Mumbai, Delhi, Kolkata, Bengaluru, Hyderabad, Chennai, Pune, Jaipur, Indore, Lucknow
- **Fraud Types:** UPI Fraud, OTP Scam, Phishing, Credit Card Fraud, Fake Loan App, Online Shopping Scam
- **Prediction Level:** City-level (production would extend to PIN code / ATM level)