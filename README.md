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
* 
