# Dataset

## Overview

The dataset was synthetically generated using Python's **Faker** library, modelled on real cybercrime patterns from NCRP reports.

**Why synthetic data?**
Real NCRP complaint data is sensitive, confidential, and not publicly available. Synthetic data allows us to build and test the complete pipeline without privacy concerns.

---

## Dataset Statistics

| Property | Value |
|---|---|
| Total Records | 10,000 |
| Date Range | January 2023 – December 2024 |
| Fraud Types | 6 |
| Cities | 10 |
| High Risk Cases | ~27.5% |

---

## Columns

| Column | Type | Description |
|---|---|---|
| complaint_id | String | Unique ID e.g. CMP_100001 |
| complaint_time | DateTime | When complaint was filed |
| fraud_type | Categorical | Type of fraud |
| fraud_amount | Float | Amount lost in ₹ |
| victim_city | Categorical | City where victim is located |
| time_to_withdrawal | Integer | Minutes between fraud and withdrawal |
| withdrawal_city | Categorical | City where money was withdrawn |
| is_high_risk | Binary | 1 if amount > ₹50,000 AND time < 120 mins |

---

## Fraud Type Distribution

| Fraud Type | Probability |
|---|---|
| UPI Fraud | 30% |
| OTP Scam | 20% |
| Phishing | 15% |
| Credit Card Fraud | 15% |
| Fake Loan App | 10% |
| Online Shopping Scam | 10% |

---

## Engineered Features

14 features created from raw data:

| Feature | Description |
|---|---|
| complaint_hour | Hour of day (0–23) |
| day_of_week | Day (0=Monday, 6=Sunday) |
| is_night | 1 if complaint filed 10PM–5AM |
| log_fraud_amount | Log transform of amount |
| amount_bucket_encoded | Low/Medium/High bucket (0/1/2) |
| type_UPI Fraud | One-hot encoded fraud type |
| type_OTP Scam | One-hot encoded fraud type |
| type_Phishing | One-hot encoded fraud type |
| type_Credit Card Fraud | One-hot encoded fraud type |
| type_Fake Loan App | One-hot encoded fraud type |
| type_Online Shopping Scam | One-hot encoded fraud type |
| victim_city_encoded | Label encoded city |
| is_high_risk | Target variable for Model 1 |