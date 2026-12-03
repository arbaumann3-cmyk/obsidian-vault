---
type: project
status: paper-only
tags: [project, trading, quant, python, backtest, deployment]
created: 2026-11-22
updated: 2026-11-30
repo: C:/Users/arbau/WORK/trading_system
---

# 📈 Trading System

**6-file quant system** — paper backtest: 37.9% profit, Sharpe 0.26, max DD 5.6%. Not live — needs deployment.

## 📍 Quick Access
- **Files**: `config.py`, `data.py`, `models.py`, `portfolio.py`, `execution.py`, `risk.py`
- **Backtest**: Run from `C:/Users/arbau/WORK/trading_system`
- **Cloud Inference**: Together AI only (no local Ollama/LM Studio)

## 🏗 Architecture
```
trading_system/
├── config.py       # Strategy parameters, universe, risk limits
├── data.py         # Data ingestion, feature engineering
├── models.py       # ML models (sentiment, price prediction)
├── portfolio.py    # Position sizing, rebalancing
├── execution.py    # Order routing, broker interface
└── risk.py         # Risk limits, drawdown controls
```

## 📊 Paper Results
| Metric | Value |
|--------|-------|
| Total Return | 37.9% |
| Sharpe Ratio | 0.26 |
| Max Drawdown | 5.6% |
| Win Rate | ~52% |

## 🚧 Deployment Blockers
- [ ] **Broker account** — Interactive Brokers / Alpaca / Tradier
- [ ] **Data subscriptions** — Polygon.io, Alpha Vantage, or IEX Cloud
- [ ] **Cloud infra** — VPS/container for 24/7 execution
- [ ] **Monitoring** — Alerts, dashboards, kill switch

## 🔧 Safety Items (Acknowledged)
- Paper-only until live validation
- Position size limits enforced in `risk.py`
- Daily loss limit with auto-flatten
- No leverage, no options, no crypto

## 🔗 Links
- [[02 Areas/Trading & Finance/Trading & Finance]]
- [[03 Resources/API References/Interactive Brokers API]]
- [[03 Resources/API References/Polygon.io API]]
- Skill: `local-ai-model-management` (for sentiment analysis)