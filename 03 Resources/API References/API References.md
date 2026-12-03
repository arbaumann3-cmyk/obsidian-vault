---
type: resource
tags: [resource, api, references, endpoints, authentication, keys]
created: 2026-11-30
updated: 2026-11-30
---

# 🔌 API References

**API endpoints, authentication, and integration notes** for external services.

## 📂 Active APIs
| API | Purpose | Auth | Project |
|-----|---------|------|---------|
| MLB Stats API v1.1 | Schedule, boxscore, live data | None | MLB Tracker |
| Statcast / Savant | Pitch data, baselines | None | VizCast+ |
| Interactive Brokers | Live trading execution | OAuth + cert | Trading System |
| Polygon.io | Market data, websockets | API key | Trading System |
| Yahoo Finance | Quotes, history, search | None | Trading System |
| Together AI | Cloud LLM inference | API key | Trading System (sentiment) |
| OpenRouter | Delegation models | API key | Hermes |
| TokenHarbor | Free models (deepseek, qwen, mimo) | API key | Hermes/Voice |
| F1 TV / Formula1.com | Session data, deep links | Entitlement | F1 Racing |
| Firebase / Google | Phone JARVIS backend | Service account | Phone JARVIS |

## 🔐 Key Management
- **Never commit keys** — use env vars or Hermes config
- **Hermes config.yaml** — `hermes config set` only (security-restricted)
- **Phone JARVIS** — Keys entered in-app (Gemini/Groq/Vertex/OpenRouter)
- **Fire TV** — `f1.com/pair` for ER401 token refresh

## 📋 Integration Patterns
- **REST**: `curl` / Python `urllib` / `requests`
- **WebSocket**: MLB Stats live, Polygon.io streams
- **GraphQL**: GitHub API, Shopify (if needed)
- **ADB**: Fire TV intents, phone control

## 🔗 Quick Links
- [[03 Resources/Documentation/MLB Stats API]]
- [[03 Resources/Documentation/Statcast API]]
- [[03 Resources/Documentation/F1 TV Deep Links]]
- [[01 Projects/Trading System/Trading System]] (deployment blockers)

## 📅 Maintenance
- Rotate keys quarterly
- Document rate limits
- Test endpoints monthly