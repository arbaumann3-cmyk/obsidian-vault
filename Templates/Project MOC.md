---
type: template
name: Project MOC
tags: [template, project, moc]
created: 2026-11-30
---

# {{title}} Project MOC

**Status**: {{status:active|planning|on-hold|complete|dropped}}
**Repo**: {{repo_path}}
**Port**: {{port}}
**Created**: {{date:YYYY-MM-DD}}
**Updated**: {{date:YYYY-MM-DD}}

## 📍 Quick Access
- **Run**: `{{run_command}}`
- **Tests**: `{{test_command}}`
- **Health**: `{{health_endpoint}}`
- **Deploy**: `{{deploy_command}}`

## 🏗 Architecture
```
{{repo_name}}/
├── {{entry_point}}          # Main entry
├── {{config_file}}          # Configuration
├── {{core_modules}}         # Core logic
├── {{tests_dir}}/           # Test suite
└── {{data_dir}}/            # Local data/cache
```

## ✅ Completed
- [ ] {{task_1}}
- [ ] {{task_2}}
- [ ] {{task_3}}

## 🔄 Open Items
- [ ] {{blocker_1}} — {{details}}
- [ ] {{blocker_2}} — {{details}}
- [ ] {{feature_1}} — {{details}}

## 📋 Key Rules
- {{rule_1}}
- {{rule_2}}
- {{rule_3}}

## 🔗 Links
- [[02 Areas/{{area_name}}/{{area_name}}]]
- [[03 Resources/Documentation/{{relevant_doc}}]]
- [[03 Resources/API References/{{relevant_api}}]]
- Skill: `{{relevant_skill}}`

---
*Template: Project MOC | Generated {{date:YYYY-MM-DD}}*