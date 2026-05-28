# Airport Authority Data Analysis
**Project 8 · MS Business Analytics Portfolio**

---

## Overview

Analyzed 500 synthetic flights across 8 U.S. airlines and 10 airports (Jan–Dec 2023) using Python, scikit-learn, and VADER sentiment analysis to diagnose delay patterns, build predictive models, and generate evidence-backed recommendations for airport operations management.

---

## Key Results

| Metric | Value |
|---|---|
| Total Flights | 500 |
| On-Time Rate | 85.8% |
| Delayed Flights | 71 (14.2%) |
| Cancellations | 8 |
| Avg Departure Delay | 5.2 min |
| Avg Satisfaction | 4.72 ★ |

---

## Models

| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| Random Forest ✓ | 90.4% | 60.0% | 0.951 |
| Logistic Regression | 89.6% | 51.9% | 0.911 |
| Ground Time R² | — | — | 0.010 |

**Top feature:** Delay Cause (57.6% importance)  
**ANOVA:** F=1.427, p=0.192 — delay differences across airlines NOT significant

---

## Top Findings

1. **Weather (28) and Security (24)** are the top two delay causes — together 48% of all delays
2. **June (22.9%) and January (19.0%)** are peak delay months; **10–11 AM** is the peak hour (19.5%)
3. **Sentiment turns negative at 15 minutes** — driven by communication failure in **68% of cases**, not delay length
4. **Ground time R² = 0.010** — flight-level features alone cannot predict ground operations; gate logs and crew data are missing
5. **Spirit (7.4%) and Southwest (7.8%)** are best-in-class; **United (19.0%)** has the highest delay rate

---

## 5 Recommendations

| # | Action | Priority |
|---|---|---|
| 1 | Passenger alert system (SMS/app at 10/30/60 min) | 🔴 Critical |
| 2 | Meteorological pre-positioning protocol | 🔴 Critical |
| 3 | Peak-hour gate staggering pilot at one hub | 🟡 High |
| 4 | ATL & United operational audit | 🟡 High |
| 5 | Data pipeline enrichment (gate logs + crew data) | 🟢 Medium |

---

## Stack

`Python` · `scikit-learn` · `VADER` · `Matplotlib/Seaborn` · `SciPy`
