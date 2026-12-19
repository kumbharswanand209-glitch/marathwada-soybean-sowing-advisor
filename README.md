# Marathwada Erratic-Monsoon Soybean Sowing Risk Advisor

A leakage-free, cost-sensitive machine learning advisor built on **31 years of daily NASA POWER agro-meteorological satellite data (1995–2025; 90,584 rows across 8 Marathwada districts)** to estimate the probability of a **post-sowing false start** during the Kharif soybean window (June 1 – July 31).

## Live Reproducible Notebook
* **Kaggle Notebook:** [View executed code, Reliability Diagram & SHAP plots](https://www.kaggle.com/code/swanbyte/marathwada-soybean-sowing-risk-advisor)

## 10-Year Out-of-Sample Results (2016–2025)
| Method | Test ROC-AUC | Brier Score | Mean Pred Risk | Total INR Loss | vs. Always Sow |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Always Sow (Baseline) | — | — | 6.5% (actual) | ₹873,000 | ₹0 |
| XGBoost (Raw, t = 0.286) | 0.638 | 0.0811 | 12.1% | ₹1,324,800 | −₹451,800 |
| **XGBoost + Platt Scaling** | **0.638** | **0.0601** | **7.3%** | **₹873,000** | **₹0** |

## Methodology
* **Strict Chronological Split:** Train `1995–2012` → Validation `2013–2015` → Unseen 10-year replay backtest `2016–2025` (no random shuffling).
* **Asymmetric Cost Matrix:** Optimizes sowing vs. waiting using farmer losses (**₹4,500/acre** resowing loss vs. **₹1,800/acre** delayed-sowing yield penalty; Bayes optimal threshold $t^* = 0.286$).
* **Fixing Climate Regime Shift:** Raw XGBoost over-predicted risk after the false-start rate shifted from 14.9% (1995–2012) to 6.5% (2016–2025). Validation-only **Platt Scaling** reduced Brier Score from `0.0811` to `0.0601`, aligned mean predicted risk with the recent regime, and cut ₹451,800 in false-alarm losses while preserving `0.638` Test ROC-AUC.
* **SHAP Explainability:** Highlights day-of-year timing (`doy_sin`), 7-day wind speed (`WS2M_mean_7d`), 30-day cumulative rainfall, solar radiation, and surface soil wetness (`GWETTOP`) as key physical drivers.

## Repository Contents
* `marathwada-soybean-sowing-risk-advisor.ipynb` — Complete end-to-end pipeline (data pull, feature engineering, XGBoost, Platt/Isotonic calibration, SHAP).


## Community Validation & Field Feedback (December 2026)

To check whether the model's assumptions reflect local farming conditions, I translated the project into a one-page Marathi brief and conducted brief **phone interviews with 7 soybean farmers across 7 of the 8 target districts** (Latur, Beed, Dharashiv, Parbhani, Nanded, Jalna, and Hingoli), facilitated through family and community contacts.

*Note: The points below summarize and synthesize their spoken feedback rather than verbatim transcripts.*

| District | Key Feedback on Cost Assumptions & Model Blind Spots |
|---|---|
| **Latur** | Confirmed ₹4,500/acre resowing loss is realistic (seed + tractor/sowing costs); emphasized knowing sub-surface soil moisture before sowing. |
| **Beed** | Noted farmers wait after the first rain because an 8–10 day dry spell often follows; short-term rain persistence matters more than surface wetness. |
| **Dharashiv** | Flagged ₹1,800/acre delay loss as too low—delayed sowing risks dry spells during flowering, hurting final yield. |
| **Parbhani** | Pointed out that light soil drains fast while black cotton soil retains moisture; one district-wide recommendation ignores soil differences. |
| **Nanded** | Emphasized waiting for *vafsa* (optimal soil moisture) rather than sowing on the first shower; resowing costs exceed ₹4,500 when full re-tilling is needed. |
| **Jalna** | Agreed ₹1,800/acre underestimates delay loss; late sowing affects final output (quintals/acre) while input costs stay fixed. |
| **Hingoli** | Asked for actionable decisions (*sow now vs. wait 2 days*) combining rainfall, moisture, dry-spell risk, and seed variety—not raw forecasts. |

### Limitations of This Outreach
- Small, convenience-based sample (n = 7) via family/community contacts rather than a formal randomized survey.
- Qualitative phone feedback; individual farm costs vary by season, soil type, and labor rates.

### Delay-Loss Sensitivity Check (Responding to Dharashiv & Jalna Feedback)
Following feedback that ₹1,800/acre may underestimate downstream yield losses from delayed sowing, I re-ran the 10-year test-set backtest (2016–2025) across higher delay penalties while keeping resowing loss fixed at ₹4,500/acre:

| Delay Cost (₹/acre) | Bayes Threshold | Always-Sow Loss (₹) | Model Loss (₹) | Net Savings (₹) |
|---|---|---|---|---|
| 1,800 | 0.286 | ₹873,000 | ₹873,000 | ₹0 |
| 2,500 | 0.357 | ₹873,000 | ₹873,000 | ₹0 |
| 3,000 | 0.400 | ₹873,000 | ₹873,000 | ₹0 |

**Interpretation:** Under the 2016–2025 climate regime (6.5% false-start rate), Platt-calibrated probabilities remain conservative and rarely exceed 0.286. As a result, higher delay penalties raise the decision threshold further (0.357–0.400), causing the calibrated model to default to "always sow" across the test window rather than triggering costly false-alarm delays.

