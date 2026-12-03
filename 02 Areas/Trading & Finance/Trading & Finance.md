---
type: area
tags: [area, trading, finance, quant, backtest, deployment, stocks, crypto]
created: 2026-11-30
updated: 2026-11-30
---

# 📈 Trading & Finance

**Ongoing responsibility** — quant research, backtesting, eventual live deployment.

## 🎯 Current Focus
- **Trading System** — paper backtest: 37.9% profit, Sharpe 0.26, max DD 5.6%
- **Deployment blockers**: Broker account, data subscriptions, cloud infra
- **Sentiment analysis** — Together AI cloud inference (no local Ollama)

## 📊 Paper Results
| Metric | Value |
|--------|-------|
| Total Return | 37.9% |
| Sharpe Ratio | 0.26 |
| Max Drawdown | 5.6% |
| Status | Paper-only |

## 🚧 Deployment Checklist
- [ ] Broker account (IBKR / Alpaca / Tradier)
- [ ] Data feed (Polygon.io / Alpha Vantage / IEX Cloud)
- [ ] Cloud VPS (24/7 execution)
- [ ] Monitoring & alerts
- [ ] Kill switch / daily loss limit

## 🔧 Stack
- **Language**: Python
- **Inference**: Together AI (cloud only)
- **Data**: MLB Stats API, Statcast, Yahoo Finance
- **Backtest**: Custom 6-file system

## 📚 Resources
- [[03 Resources/API References/Interactive Brokers API]]
- [[03 Resources/API References/Polygon.io API]]
- [[03 Resources/API References/Yahoo Finance]]
- [[03 Resources/Research Papers/Quant Strategies]]

## 🔗 Active Projects
- [[01 Projects/Trading System/Trading System]]

## 📅 Recurring
- Daily: Market scan, news check
- Weekly: Strategy review, backtest new ideas
- Monthly: Risk parameter review