---
type: area
tags: [area, ai, automation, hermes, local-llm, voice, agents, workflows]
created: 2026-11-30
updated: 2026-11-30
---

# 🤖 AI & Automation

**Ongoing responsibility** — Hermes, local models, voice stack, autonomous agents.

## 🎯 Current Focus
- **Hermes** — Primary AI assistant (VYRSE persona)
  - Default: `qwen/qwen4-max:free` (Nous)
  - Delegation: `nemotron-3-ultra` (OpenRouter)
  - MOA enabled, fanout on user turn
- **Local LLM** — LM Studio + Qwen 3.8 27B (context router)
- **Voice Stack** — HA + Wyoming + Hermes (cross-device)
- **Phone JARVIS** — Standalone AnaaySampat/jarvis (separate brain)
- **Autonomous overnight** — Cron jobs (BF sweep, Dream consolidation)

## 🏗 Hermes Stack
| Component | Config |
|-----------|--------|
| Default Model | `qwen/qwen4-max:free` (Nous) |
| Delegation | `nvidia/nemotron-3-ultra` (OpenRouter) |
| MOA Aggregator | `stepfun/step-3.7-flash:free` |
| Auxiliaries | 20+ Nous free models |
| API | `127.0.0.1:8642` + key |

## 🎙️ Voice Systems
| System | Wake | Stack | Status |
|--------|------|-------|--------|
| HA + Wyoming | "hey computer" | Hermes API | Building |
| Phone JARVIS | "Hey Jarvis" | Standalone | Setup |
| Fire TV | ADB | `tv_control.py` | Working |

## 🤖 Autonomous Agents
- **Bot Forge** — Create specialized bots
- **Teammates** — Kanban-based delegation
- **Cron** — BF sweep (21:00), Dream (03:00) with catch-up

## 🔧 Local Models
- **LM Studio**: `C:/Users/arbau/.lmstudio/`, `lms` CLI
- **Context cap**: 16K-32K (avoid SSD swap)
- **Primary use**: Coding, debugging, technical problems

## 🔗 Active Projects
- [[01 Projects/Jarvis Voice Stack/Jarvis Voice Stack]]
- [[01 Projects/Phone JARVIS Assistant/Phone JARVIS Assistant]]
- [[01 Projects/Presence Dimmer/Presence Dimmer]]

## 📚 Resources
- [[03 Resources/Tools & Software/Hermes]]
- [[03 Resources/Tools & Software/LM Studio]]
- [[03 Resources/Tools & Software/Wyoming]]
- [[03 Resources/API References/Together AI]]
- [[03 Resources/API References/OpenRouter]]

## 📅 Recurring
- Daily: Check cron deliveries, model performance
- Weekly: Review bot/agent performance, update skills
- Monthly: Model evaluation, cost optimization