---
type: template
name: Weekly Review
tags: [template, review, weekly, sprint, planning]
created: 2026-11-30
---

# 📊 Weekly Review — Week of {{date:YYYY-[W]WW}}

**Period**: {{start_date}} → {{end_date}}
**Focus**: {{focus_area:coding|trading|f1|learning|voice|all}}

## 📈 Project Status
| Project | Status | Progress | Blockers | Next Week |
|---------|--------|----------|----------|-----------|
| [[01 Projects/MLB Tracker/MLB Tracker]] | {{mlb_status}} | {{mlb_progress}} | {{mlb_blockers}} | {{mlb_next}} |
| [[01 Projects/VizCast+/VizCast+]] | {{viz_status}} | {{viz_progress}} | {{viz_blockers}} | {{viz_next}} |
| [[01 Projects/Trading System/Trading System]] | {{trading_status}} | {{trading_progress}} | {{trading_blockers}} | {{trading_next}} |
| [[01 Projects/F1 Racing/F1 Racing]] | {{f1_status}} | {{f1_progress}} | {{f1_blockers}} | {{f1_next}} |
| [[01 Projects/GT7 Automation/GT7 Automation]] | {{gt7_status}} | {{gt7_progress}} | {{gt7_blockers}} | {{gt7_next}} |
| [[01 Projects/TrackMania Spa/TrackMania Spa]] | {{tm_status}} | {{tm_progress}} | {{tm_blockers}} | {{tm_next}} |
| [[01 Projects/Spa Track Reconstruction/Spa Track Reconstruction]] | {{spa_status}} | {{spa_progress}} | {{spa_blockers}} | {{spa_next}} |
| [[01 Projects/Presence Dimmer/Presence Dimmer]] | {{pd_status}} | {{pd_progress}} | {{pd_blockers}} | {{pd_next}} |
| [[01 Projects/Jarvis Voice Stack/Jarvis Voice Stack]] | {{jv_status}} | {{jv_progress}} | {{jv_blockers}} | {{jv_next}} |
| [[01 Projects/Phone JARVIS Assistant/Phone JARVIS Assistant]] | {{pj_status}} | {{pj_progress}} | {{pj_blockers}} | {{pj_next}} |

## ✅ Completed This Week
- {{done_1}}
- {{done_2}}
- {{done_3}}

## 🔄 In Progress (Carry Over)
- {{carry_1}}
- {{carry_2}}

## 🚫 Dropped / Paused
- {{dropped_1}} — Reason: {{reason}}

## 📚 Learning Progress
- **Terminal/DB**: {{learning_terminal}} (Phase {{phase}})
- **New Patterns**: {{new_patterns}}
- **Time Invested**: {{learning_hours}} hrs

## 🤖 Hermes / AI
- **Models Used**: {{models_used}}
- **Subagents**: {{subagent_count}} spawned
- **Cron Deliveries**: {{cron_count}} (BF sweep, Dream)
- **New Skills**: {{new_skills}}

## 💰 Finance & Hardware
- **eGPU Watch**: {{egpu_status}}
- **Home Hub**: {{hub_status}}
- **Trading Capital**: {{trading_capital_status}}
- **Expenses**: {{weekly_expenses}}

## 🎯 Next Week Priorities
1. **P0**: {{priority_1}}
2. **P1**: {{priority_2}}
3. **P2**: {{priority_3}}
4. **Learning**: {{learning_priority}}

## 📅 Calendar Blockers
- {{blocker_day_1}}: {{blocker_event_1}}
- {{blocker_day_2}}: {{blocker_event_2}}

## 💡 Retrospective
**What Worked**: {{worked_well}}
**What Didn't**: {{didnt_work}}
**Improve**: {{improvement}}

---
*Weekly Review | {{date:YYYY-[W]WW}} | Generated via Templater*