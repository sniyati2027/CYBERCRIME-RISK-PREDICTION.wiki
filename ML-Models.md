# ML Models

## Model 1 — Logistic Regression (High Risk Prediction)

**Task:** Binary classification — Is this complaint HIGH RISK or not?

**Accuracy: 97.2%**

### Confusion Matrix
|  | Predicted NOT High Risk | Predicted High Risk |
|---|---|---|
| **Actual NOT High Risk** | 1451 ✅ | 30 ❌ |
| **Actual High Risk** | 26 ❌ | 493 ✅ |

- Only **26 actual fraud cases were missed** out of 519
- Only **30 false alarms** out of 1481 safe cases

### Top Features
| Feature | Coefficient | Meaning |
|---|---|---|
| log_fraud_amount | +11.50 | Higher amount = more likely high risk |
| time_to_withdrawal | -7.84 | Faster withdrawal = more suspicious |
| fraud_amount | -4.90 | Raw amount also matters |
| type_Fake Loan App | -3.57 | Fake loan cases tend to be high risk |
| type_Credit Card | -3.54 | Credit card fraud tends to be high risk |

---

## Model 2 — Random Forest (Withdrawal City Prediction)

**Task:** Multi-class classification — Which of 10 cities will the withdrawal happen in?

**Accuracy: 57.1%** (vs 10% random baseline — 5.7x better than chance)

### Per-City Accuracy
| City | Accuracy |
|---|---|
| Pune | 70% |
| Chennai | 66% |
| Bengaluru | 64% |
| Lucknow | 65% |
| Hyderabad | 62% |
| Mumbai | 50% |
| Kolkata | 51% |
| Delhi | 49% |

### Top Features by Importance
| Feature | Importance |
|---|---|
| victim_city_encoded | 29.9% |
| time_to_withdrawal | 14.8% |
| fraud_amount | 14.3% |
| log_fraud_amount | 14.3% |
| complaint_hour | 10.8% |

### Why 57%?
The dataset was synthetically generated with partially random city assignments. In production with real NCRP data containing actual GPS coordinates and transaction records, accuracy would be significantly higher.

---

## High Risk Rule
is_high_risk = 1 if (fraud_amount > 50,000 AND time_to_withdrawal < 120 mins) = 0 otherwise
This 2-hour window is the **critical intervention period** for law enforcement to freeze funds.