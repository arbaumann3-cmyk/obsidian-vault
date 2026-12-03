---
type: template
name: Session / Meeting Notes
tags: [template, session, meeting, coding-session]
created: 2026-11-30
---

# 💬 Session Notes — {{date:YYYY-MM-DD}} {{time:HH:mm}}

**Type**: {{type:coding|debugging|research|planning|review|learning}}
**Project**: [[01 Projects/{{project_name}}/{{project_name}}]]
**Duration**: {{duration_min}} min
**Participants**: {{participants:solo|hermes|pair}}

## 🎯 Goal
{{session_goal}}

## 📋 Agenda / Plan
1. {{step_1}}
2. {{step_2}}
3. {{step_3}}

## 🔧 Commands Run
```bash
{{command_1}}
{{command_2}}
{{command_3}}
```

## ✅ Outcomes
- **Completed**: {{outcome_1}}
- **Discovered**: {{discovery_1}}
- **Blocked**: {{blocker_1}} → {{resolution_or_next_step}}

## 🐛 Issues / Bugs
| Issue | Severity | Status | Notes |
|-------|----------|--------|-------|
| {{issue_1}} | {{high|med|low}} | {{open|fixed|wontfix}} | {{notes}} |

## 📚 Resources Referenced
- [[{{resource_1}}]]
- [[{{resource_2}}]]
- {{external_url_1}}

## 🔄 Follow-up
- [ ] {{followup_1}} → [[01 Projects/{{project_name}}/{{project_name}}]]
- [ ] {{followup_2}} → [[00 Inbox/{{inbox_item}}]]

## 💡 Insights / Learnings
- {{insight_1}}
- {{insight_2}}

---
*Session Template | {{date:YYYY-MM-DD}} | Generated via Templater*