---
type: template
name: Research Note
tags: [template, research, investigation, analysis]
created: 2026-11-30
---

# 🔬 Research: {{topic}}

**Question**: {{research_question}}
**Project**: [[01 Projects/{{project_name}}/{{project_name}}]] | [[02 Areas/{{area_name}}/{{area_name}}]]
**Date**: {{date:YYYY-MM-DD}}
**Status**: {{status:in-progress|complete|blocked}}
**Sources**: {{source_count}}

## 🎯 Hypothesis / Expected Outcome
{{hypothesis}}

## 📚 Sources
| Source | Type | Key Finding | Relevance |
|--------|------|-------------|-----------|
| {{source_1}} | {{paper|article|doc|code}} | {{finding_1}} | {{high|med|low}} |
| {{source_2}} | {{paper|article|doc|code}} | {{finding_2}} | {{high|med|low}} |
| {{source_3}} | {{paper|article|doc|code}} | {{finding_3}} | {{high|med|low}} |

## 🔍 Investigation Steps
1. {{step_1}} → {{result_1}}
2. {{step_2}} → {{result_2}}
3. {{step_3}} → {{result_3}}

## 💡 Key Findings
- **Finding 1**: {{finding_1_detail}}
- **Finding 2**: {{finding_2_detail}}
- **Finding 3**: {{finding_3_detail}}

## ⚠️ Contradictions / Gaps
- {{gap_1}}
- {{gap_2}}

## ✅ Conclusion / Answer
{{conclusion}}

## 🔄 Action Items
- [ ] {{action_1}} → [[01 Projects/{{project_name}}/{{project_name}}]]
- [ ] {{action_2}} → [[03 Resources/Research Papers/{{paper_name}}]]
- [ ] {{action_3}} → [[00 Inbox/{{inbox_item}}]]

## 📎 Artifacts
- Code: `{{code_path}}`
- Data: `{{data_path}}`
- Diagram: `{{canvas_path}}`

---
*Research Template | {{date:YYYY-MM-DD}} | Generated via Templater*