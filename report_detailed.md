# Airport Authority Data Analysis — Detailed Report
**Project 8 · MS Business Analytics Portfolio**  
**Tool:** Python / Google Colab / scikit-learn / VADER / Matplotlib  
**Dataset:** Synthetic — 500 flights · 8 airlines · 10 U.S. airports · Jan–Dec 2023  
**Reports:** Weekly Reports 16 (Apr 27–May 3, 2026) & 17 (May 4–10, 2026)  
`random_state=42` throughout

---

## 1. Introduction

Airport operations generate dense data across delay causes, gate utilization, passenger flow, and satisfaction — yet most airport authorities lack analytical frameworks to convert raw data into targeted interventions. This project simulates a data analyst embedded within an airport authority, tasked with diagnosing delay patterns, building predictive models, and translating statistical outputs into actionable recommendations.

The dataset replicates the FAA/BTS On-Time Performance database structure across 8 carriers (Delta, United, American, Southwest, JetBlue, Alaska, Spirit, Frontier) and 10 hub airports over a full calendar year.

---

## 2. Relevance to MS Business Analytics

This project integrates core program competencies:

- **Descriptive analytics** — segmented delay statistics by airline, airport, month, and hour of day
- **Predictive modeling** — binary delay classification (Random Forest, Logistic Regression) and ground time regression
- **NLP / text analytics** — VADER sentiment analysis + TF-IDF complaint theme extraction
- **Data visualization** — 8 chart types including heatmaps, ROC curves, bimodal histograms, and animated forecasts
- **Business communication** — dual-layer executive/technical presentation; 2×2 impact-effort prioritization

---

## 3. Methodology

### Week 1 — Domain Understanding & Data Collection

FAA delay taxonomy, IATA ground handling standards, and airport KPI frameworks were reviewed before any data work. Primary reference databases: FAA ASPM, BTS On-Time Performance, Eurocontrol CODA.

A 500-record synthetic dataset was generated stratified by airline (8 carriers), month (12 months, weighted for June seasonality), and airport (10 hubs). All delay causes standardized to FAA's 5-category taxonomy before aggregation — retroactive re-labeling of 108 records required ~45 minutes.

**Challenge resolved:** Real airline datasets require authentication and are often 1M+ rows. Synthetic generation mitigated a ~1.5-day delay.

### Week 2 — Preprocessing & Feature Engineering

| Feature | Type | Rationale |
|---|---|---|
| `ground_time_flag` | Binary | Separates bimodal peaks at ~35 min (short-haul) and ~75 min (long-haul) |
| `satisfaction_tier` | Ordinal | Handles right-skew (mean=4.72); Low/Medium/High tiers preserve analytical distinction |
| `peak_hour` | Binary | 7–9 AM and 5–7 PM rush windows flagged |
| `day_of_week` | Integer | 0=Mon … 6=Sun |

Train/test split: 80/20 stratified on delay status.

### Week 3 — Statistical Analysis & Model Training

**Descriptive Analysis:** Segmented delay rates by airline, airport, month, hour. ANOVA across airlines (F=1.427, p=0.192) confirmed non-significance at α=0.05 — delay variance is driven more by cause type than by carrier identity.

**Predictive Models trained:**
- Logistic Regression (baseline)
- Random Forest (100 estimators, production model)
- Linear Regression (ground time prediction)

**NLP:** VADER polarity scoring on passenger feedback; TF-IDF extracted top complaint themes. Sentiment tipping point identified at 15-minute delay threshold.

### Week 4 — Insights, Dashboard & Presentation

All outputs consolidated into 5 evidence-backed recommendations with defined KPI targets and implementation timelines. Final deliverables: 4-week comprehensive report, 6-tab Chart.js dashboard, 10-slide dual-layer executive presentation.

---

## 4. Dataset Overview

| KPI | Value |
|---|---|
| Total Flights | 500 |
| On-Time Rate | 85.8% |
| Departure Delays | 71 |
| Cancellations | 8 |
| Avg Departure Delay | 5.2 min |
| Avg Arrival Delay | 9.1 min |
| Avg Passenger Satisfaction | 4.72 / 5.0 |
| Avg Ground Processing Time | 58.3 min |

**Class imbalance:** 429 on-time : 71 delayed = 6:1 ratio (14.2% positive class)

---

## 5. Delay Root Cause Distribution

| Cause | Count | Share |
|---|---|---|
| Weather | 28 | 25.9% |
| Security | 24 | 22.2% |
| Late Aircraft | 21 | 19.4% |
| NAS | 19 | 17.6% |
| Carrier | 16 | 14.8% |

Weather + Security together account for 48.1% of all delayed flights — external/systemic causes dominate over carrier-controllable factors.

---

## 6. Airline Performance

| Airline | Flights | Delay Rate | Avg Delay (min) | Satisfaction ★ |
|---|---|---|---|---|
| Spirit | 68 | 7.4% | 2.4 | 4.79 |
| Southwest | 64 | 7.8% | 2.6 | 4.75 |
| Frontier | 64 | 14.1% | 5.0 | 4.73 |
| Delta | 65 | 15.4% | 6.2 | 4.73 |
| American | 68 | 16.2% | 6.1 | 4.73 |
| JetBlue | 51 | 17.6% | 6.6 | 4.68 |
| Alaska | 62 | 17.7% | 6.1 | 4.67 |
| United | 58 | 19.0% | 7.7 | 4.70 |

**Key:** Despite United's 19.0% rate being 2.6× Spirit's 7.4%, ANOVA (F=1.427, p=0.192) confirms these differences are NOT statistically significant. Airline identity (3.7% RF feature importance) is a weak predictor relative to delay cause (57.6%).

---

## 7. Peak Delay Windows

| Window | Delay Rate |
|---|---|
| June (monthly peak) | 22.9% |
| January | 19.0% |
| 10–11 AM (hourly peak) | 19.5% |
| December (most flights) | 55 flights |

---

## 8. Correlation Analysis

Key Pearson correlations:

| Pair | r |
|---|---|
| dep_delay ↔ arr_delay | +0.90 |
| dep_delay ↔ satisfaction | −0.52 |
| arr_delay ↔ satisfaction | −0.46 |
| hour ↔ peak_hour | +0.40 |
| ground_time ↔ hour | −0.15 |

Strong negative correlation between departure delay length and passenger satisfaction confirmed. Ground time shows no meaningful correlation with any delay feature — reinforcing the data gap finding.

---

## 9. ML Models

### 9.1 Logistic Regression (Baseline)

| Metric | Value |
|---|---|
| Accuracy | 89.6% |
| Precision | 50.0% |
| Recall | 53.8% |
| F1 Score | 51.9% |
| ROC-AUC | 0.911 |

### 9.2 Random Forest (Production Model)

| Metric | Value |
|---|---|
| Accuracy | 90.4% |
| Precision | 52.9% |
| Recall | 69.2% |
| F1 Score | 60.0% |
| ROC-AUC | **0.951** |

**RF wins on every metric.** The gap between AUC (0.951) and F1 (0.60) is expected for a 14.2% positive class: AUC measures ranking quality across all thresholds; F1 measures performance at the decision threshold. Both metrics required in stakeholder reports to prevent overconfidence.

### 9.3 Random Forest Feature Importance

| Feature | Importance |
|---|---|
| **Delay Cause** | **57.6%** |
| Distance | 9.3% |
| Passengers | 7.5% |
| Hour of Day | 6.6% |
| Origin Airport | 5.8% |
| Day of Week | 4.2% |
| Month | 4.1% |
| Airline | 3.7% |
| Peak Hour Flag | 1.2% |

Delay cause dominates at 57.6% — confirming root cause type (weather, security, etc.) is far more predictive than any scheduling or carrier factor. This means delay reduction resources should target cause mitigation, not airline-level performance management.

### 9.4 Ground Time Regression

**R² = 0.010** — effectively zero. Flight-level features (distance, passengers, hour, month) cannot explain ground time variance. This is a **data gap diagnosis**: gate assignment logs, crew rotation schedules, and aircraft type are the missing explanatory variables. Reframed as a positive finding in the report, it directly motivated Recommendation #5.

---

## 10. NLP Sentiment Analysis

**VADER polarity scoring** applied to 500 passenger feedback records.

| Sentiment | Count |
|---|---|
| Positive | 399 |
| Neutral | 0 |
| Negative | 101 |

**Key findings:**
- Sentiment tipping point at **15-minute delay threshold** — below this, polarity remains positive
- **Communication failure** is the root cause of negative sentiment in **68% of negative reviews** — not the delay length itself
- Top TF-IDF complaint themes: "no update", "no announcement", "gate change", "no communication", "waited without information"

**Operational implication:** Passengers tolerate delays when communicated to. The fastest ROI intervention is an automated notification system, not delay reduction itself.

---

## 11. 6-Month Delay Rate Forecast

Linear extrapolation on 12 months of 2023 data. 2023 average: 14.2%.

**Limitation clearly stated:** Single-year history prevents proper seasonal decomposition (Holt-Winters or STL requires 2–3 years minimum). June storm-season spike (22.9% historically) is likely underestimated by linear trend. Forecast presented with ±3pp confidence band.

**Next cycle recommendation:** Collect 2024 actuals and apply STL decomposition.

---

## 12. Business Implications — 5 Recommendations

### Rec #1 — Passenger Alert System (🔴 Critical | Week 1)
Automated SMS/app notifications at 10, 30, and 60-minute delay thresholds. Targets the 68% of negative sentiment cases driven by communication absence. Near-zero capital cost; highest ROI of all five recommendations per the Impact × Effort matrix.

**KPI target:** Reduce communication-related negative sentiment by 50% within 90 days.

### Rec #2 — Meteorological Pre-Positioning Protocol (🔴 Critical | Month 1–2)
Weather accounts for 28 of 108 delays (25.9%). Storm pre-positioning coordination between meteorological teams and ground crews. Priority for June and January operations.

**KPI target:** Reduce weather-attributable delay rate by 20% in peak months.

### Rec #3 — Peak-Hour Gate Staggering Pilot (🟡 High | Month 2–3)
10–11 AM window has a 19.5% delay rate. 60-day staggered departure slot pilot at one hub airport to measure impact on delay rate.

**KPI target:** Reduce 10–11 AM delay rate from 19.5% to <15%.

### Rec #4 — ATL & United Operational Audit (🟡 High | Month 2–4)
ATL has the highest airport delay rate (22%+); United has the highest airline delay rate (19.0%). Commission a targeted gate allocation, crew scheduling, and turnaround procedure audit.

**KPI target:** Bring ATL and United delay rates below the 15% average threshold.

### Rec #5 — Data Pipeline Enrichment (🟢 Medium | Month 4–6)
Ground time R² = 0.010 proves current feature set is insufficient for ground operations prediction. Integrate gate assignment logs, crew rotation schedules, and aircraft type data.

**KPI target:** Improve ground time model R² from ~0.01 to >0.35 after enrichment.

---

## 13. Lessons Learned

1. **Dataset access planning must precede Week 1.** Real airline data requires API keys, licensing review, and large-file sampling strategies. Delayed start cost ~1.5 days.

2. **Standardize taxonomy before aggregating.** Retroactive re-labeling of 108 records required after delay cause subcategories were identified. Map to standard framework (FAA 5-category) as a preprocessing step.

3. **Inspect distributions visually before reporting means.** Ground time showed a bimodal distribution (peaks at ~35 and ~75 min) that made mean-based summaries misleading without segmentation.

4. **Ordinal encoding outperforms raw scores on skewed distributions.** Satisfaction mean of 4.72 with right-skew compressed variation. Low/Medium/High tiers revealed differences that raw scores obscured.

5. **AUC and F1 diverge on imbalanced classes — report both.** AUC=0.951 with F1=0.60 initially appeared contradictory. For 14.2% positive class rate, these metrics measure fundamentally different things. Always explain the distinction to stakeholders.

6. **A failed model is a finding.** R²=0.010 on ground time is not a failure to discard — it is evidence that the feature set is insufficient, which is itself a diagnostic pointing to missing data.

7. **Seasonal forecasting requires multi-year data.** Linear extrapolation underestimates the June spike (22.9%). Explicit ±3pp confidence bands and written limitations are required for single-year forecasts.

8. **Use a dual-layer presentation structure for mixed audiences.** Front slides (1–6): plain language and percentages only. Slides 7–10: progressive model terminology. Technical appendix for analysts.

9. **Prioritize recommendations with an Impact × Effort matrix.** Without a structured framework, stakeholders default to easy wins. The 2×2 matrix confirmed the alert system (low effort, high impact) as fastest ROI.

10. **The 15-minute sentiment tipping point is operationally specific.** Passengers tolerate sub-15-minute delays without negative polarity shift. Above 15 minutes, the driver is communication absence, not delay length itself.

---

## 14. Limitations & Future Work

### Limitations
- Synthetic dataset (n=500) cannot capture rare operational edge cases present in multi-year real-world data
- VADER applied to simulated feedback; production NLP requires structured survey data or raw CRM comments
- Ground time model (R²=0.010) confirms feature set insufficiency — gate and crew data required
- 6-month forecast uses linear extrapolation on 12 months; proper seasonal decomposition requires 2–3 years minimum

### Future Work
- Re-train Random Forest on 2024 actuals with enriched features (gate logs, aircraft type, crew rotation) — validate AUC improvement
- Implement Holt-Winters decomposition once 2024 data is collected
- Expand NLP pipeline to structured feedback surveys; named entity extraction on complaint themes
- Build real-time operational dashboard consuming live FAA/BTS data feeds for day-of-operations monitoring
- Extend ATL & United audit findings into a predictive gate allocation model

---

## 15. Conclusion

This project delivered a complete analytical pipeline — domain understanding through production-ready models and executive recommendations — for airport delay management. The Random Forest classifier achieved AUC=0.951 on a 14.2%-positive imbalanced dataset, while NLP sentiment analysis identified communication failure (not delay length) as the primary driver of passenger dissatisfaction in 68% of negative cases.

The most significant operational finding is that delay cause category explains 57.6% of predictive variance — dwarfing airline identity (3.7%) and scheduling factors. Delay reduction efforts are best directed at root cause mitigation (weather pre-positioning, security coordination) rather than airline-level performance management.

The failed ground time regression (R²=0.010), reframed as a data gap diagnosis, produced the highest-leverage long-term recommendation: enriching the data pipeline with gate and crew logs to unlock ground operations modeling — the missing analytical layer for true airport efficiency optimization.

---

*Repository: `airport-authority-data-analysis` · Author: MSW-yar · Stack: Python, scikit-learn, VADER, Matplotlib, SciPy*
