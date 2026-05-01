# Market Regime Early Warning System

Luis Gonzalez · Data Scientist · Physics · Mexico City

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Open to opportunities](https://img.shields.io/badge/Open_to-opportunities-success.svg)
![Machine Learning](https://img.shields.io/badge/Tech-Machine_Learning-lightgrey.svg)
![SPY](https://img.shields.io/badge/Data-SPY_2000_2010-blue.svg)

---

## TL;DR

* Predicts market stress 10 days ahead
* Optimized for downside risk detection (recall) under asymmetric cost
* Reduces drawdown from -55% to -5.95% during the 2008 crisis
* Full pipeline: $\text{ML} \rightarrow \text{Calibration} \rightarrow \text{Decision} \rightarrow \text{Backtest}$
* Focus: Risk management, not prediction accuracy

---

## From Prediction to Decision to Financial Outcome

Standard machine learning stops at prediction.

This system extends the pipeline:

> $\text{Predicted Probability} \rightarrow \text{Calibrated Signal} \rightarrow \text{Cost-Sensitive Decision} \rightarrow \text{Portfolio Impact}$

This alignment between model output and financial outcome is the core contribution of the project.

---

## Overview

A supervised machine learning pipeline designed to detect equity market stress regimes using macro-financial features (SPY, VIX, Treasury yields).

* Strictly out-of-sample tested (2007–2010)
* Includes the 2008 Global Financial Crisis
* Designed as a decision system under asymmetric risk

> Disclaimer: This is a research prototype, not a production-ready trading system.

---

## Results at a Glance

Strategy $\tau^* = 0.010$ · Test period: 2007–2010

| Metric | Value | Context |
| :--- | :--- | :--- |
| Total Return | +46% | vs. -5.15% Buy & Hold |
| Max Drawdown | -5.95% | vs. -55.19% Buy & Hold |
| Calmar Ratio | 1.706 | Strong |
| Sharpe Ratio | 1.255 | Strong |
| Crisis Recall | 77.6% | 66 / 85 detected |

> Key Insight: Drawdown is reduced approximately 9x compared to the default threshold, while maintaining similar returns.

---

## Equity Curve (Backtest)

<img width="1200" height="600" alt="Equity Curves" src="https://github.com/user-attachments/assets/60f25271-fe1a-4cb6-8283-faf34c29b950" />

---

## Threshold Optimization 

Standard machine learning optimizes symmetric loss functions, which are misaligned with financial risk.

This system utilizes an asymmetric utility function:

$$U(\tau) = 10 \cdot \text{FNR} + 1 \cdot \text{FPR}$$

Resulting in an optimal threshold of:

$$\tau^* = 0.010$$

<img width="1790" height="495" alt="Optimal Threshold" src="https://github.com/user-attachments/assets/67594c6f-5321-4da2-904a-95972b6f5fd0" />

Implications:
* High recall (crisis detection)
* Low precision (false alarms accepted)
* Frequent de-risking

> The system is explicitly designed as a risk control layer, not a return maximization model.

---

## Backtesting

| Strategy | Return | Max Drawdown | Sharpe | Time in Market |
| :--- | :--- | :--- | :--- | :--- |
| Buy & Hold | -5.15% | -55.19% | 0.09 | 100% |
| $\tau = 0.5$ | +46.42% | -45.27% | 0.51 | 97% |
| $\tau^* = 0.010$ | +46.33% | -5.95% | 1.26 | 39% |

Strategy design:
* Long-only with dynamic cash allocation
* Exposure drops to 0% when $P(\text{crisis}) > \tau^*$
* No leverage, no short selling

This results in strong downside protection with significantly reduced market exposure.

---

## Model Performance

| Model | AUC | Recall | F1 |
| :--- | :--- | :--- | :--- |
| Logistic Regression | 0.688 | 0.490 | 0.275 |
| XGBoost | 0.666 | 0.776 | 0.109 |
| LightGBM | 0.679 | 0.423 | 0.253 |
| Random Forest | 0.626 | 0.388 | 0.204 |

* Class imbalance: ~5.7% crisis events
* Accuracy is not used as a primary metric; recall is prioritized.

---

## Walk-Forward Validation

* Mean Sharpe (Out-of-Sample): 1.08
* Walk-Forward Efficiency (WFE): 1.42
* Mean AUC: ~0.64

This indicates performance remains consistent across different market regimes.

---

## Tail Risk Modeling

<img width="1789" height="495" alt="Monte Carlo Simulation" src="https://github.com/user-attachments/assets/3b10b089-ff1e-499d-a069-6e4d06921edc" />

Student's t-distribution fitted via Maximum Likelihood Estimation:

$$\nu = 2.648$$

* $\nu < 3$ indicates extreme fat tails.
* A Gaussian assumption underestimates market risk.

| Metric | t-MLE | Normal |
| :--- | :--- | :--- |
| VaR 95% | -14.5% | -14.9% |
| CVaR 95% | -21.4% | -18.3% |

This reveals approximately 3% hidden tail risk under a standard Gaussian assumption.

---

## Methodology

* Temporal split to ensure no data leakage
* Class imbalance handling via scale_pos_weight
* Probability calibration using Platt Scaling and Isotonic Regression
* Cost-sensitive threshold optimization
* Walk-forward validation
* Financial backtesting (Sharpe, Calmar, Max Drawdown)

---

## Features

* Volatility, momentum, and drawdown metrics
* VIX (level, daily change, z-score)
* Interest rates and the yield curve
* Volatility spikes

All features are strictly backward-looking to simulate real-world conditions.

---

## Limitations

* No transaction costs or slippage applied
* Binary exposure (no continuous position sizing)
* Fixed threshold (not dynamically adaptive)
* Crisis definition is heuristic (-2% over 10 days)
* Tested on a single asset (SPY)

---

## Tech Stack

* Python, XGBoost, LightGBM, Scikit-learn
* NumPy, Pandas, SciPy, Matplotlib, yfinance

---

## Key Takeaway

This project demonstrates:
* Machine learning aligned with actual financial decision-making
* Handling and optimizing for asymmetric risk
* Robust strategy evaluation under shifting regimes
* The integration of machine learning, backtesting, and quantitative risk modeling

---

## Final Note

This repository  a research framework a quantitative risk management prototype.


## Connect with me

<p align="center">
  <a href="https://www.linkedin.com/in/luis-gonzalez-266643284">
    <img src="https://img.shields.io/badge/LinkedIn-luis--gonzalez-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  &nbsp;
  <a href="mailto: luisgera9879@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-luisgera9879-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  &nbsp;
  <a href="https://github.com/luiis-Code">
    <img src="https://img.shields.io/badge/GitHub-luiss--Code-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

<p align="center">
  <sub>Open to Data Science · Quant · Risk Analytics roles</sub>
</p>
