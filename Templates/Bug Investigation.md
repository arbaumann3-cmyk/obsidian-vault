---
type: template
name: Bug / Investigation
tags: [template, bug, investigation, debugging, root-cause]
created: 2026-11-30
---

# 🐛 Bug Investigation: {{bug_title}}

**Project**: [[01 Projects/{{project_name}}/{{project_name}}]]
**Reported**: {{date:YYYY-MM-DD}}
**Severity**: {{critical|high|medium|low}}
**Status**: {{open|investigating|root-cause-found|fixing|verified|wontfix}}
**Assigned**: {{assignee:self|hermes}}

## 📋 Symptom
{{symptom_description}}

**Reproduction**:
```bash
{{repro_steps}}
```

**Expected**: {{expected_behavior}}
**Actual**: {{actual_behavior}}

## 🔍 Investigation Log
| Time | Action | Result | Hypothesis |
|------|--------|--------|------------|
| {{time_1}} | {{action_1}} | {{result_1}} | {{hypothesis_1}} |
| {{time_2}} | {{action_2}} | {{result_2}} | {{hypothesis_2}} |
| {{time_3}} | {{action_3}} | {{result_3}} | {{hypothesis_3}} |

## 🎯 Root Cause
{{root_cause_analysis}}

**Evidence**:
- {{evidence_1}}
- {{evidence_2}}

## 🔧 Fix
**Approach**: {{fix_approach}}
**Files Changed**:
- `{{file_1}}` — {{change_1}}
- `{{file_2}}` — {{change_2}}

**Verification**:
```bash
{{verification_command}}
```
**Result**: {{verification_result}}

## 🛡️ Prevention
- [ ] {{prevention_1}} (test / lint / monitor / doc)
- [ ] {{prevention_2}}
- [ ] {{prevention_3}}

## 📚 Related
- [[{{related_bug_1}}]]
- [[{{related_issue_2}}]]
- [[03 Resources/Documentation/{{relevant_doc}}]]

## ⏱️ Timeline
- **Detected**: {{detected_time}}
- **Root Cause**: {{rc_time}}
- **Fixed**: {{fixed_time}}
- **Verified**: {{verified_time}}
- **Total**: {{total_hours}}h

---
*Bug Template | {{date:YYYY-MM-DD}} | Generated via Templater*