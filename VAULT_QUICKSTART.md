---
type: reference
tags: [vault, setup, quick-start, reference]
created: 2026-12-03
updated: 2026-12-03
---

# 🚀 Obsidian Vault Quick Start

## 🎯 First Time Setup
1. **Open vault**: `C:/Users/arbau/Documents/Obsidian Vault`
2. **Install community plugins** (Settings → Community Plugins → Browse):
   - **Templater** — Template engine (required for templates to work)
   - **Dataview** — Query notes like a database
   - **Calendar** — Visual calendar for daily/weekly notes
   - **Periodic Notes** — Weekly/monthly/yearly notes
   - **Obsidian Git** — Auto-backup to Git
   - **Kanban** — Project boards
   - **Advanced Tables** — Excel-like table editing
   - **Excalidraw** — Hand-drawn diagrams
3. **Enable core plugins** (already configured):
   - Daily Notes, Templates, Kanban, Calendar, Graph, Outliner

## ⌨️ Essential Hotkeys
| Action | Shortcut |
|--------|----------|
| Quick Switcher (open note) | `Ctrl+O` |
| Command Palette | `Ctrl+P` |
| New Note | `Ctrl+N` |
| **Daily Note** | `Ctrl+Shift+N` |
| **Weekly Note** | `Ctrl+Shift+W` |
| Graph View | `Ctrl+G` |
| Search | `Ctrl+Shift+F` |
| File Explorer | `Ctrl+E` |
| Toggle Vim Mode | `Ctrl+Alt+V` |
| Insert Template | `Ctrl+T` |
| Toggle Checklist | `Ctrl+Shift+L` |

## 📂 PARA Structure
```
00 Inbox/           → Quick capture (default new file location)
01 Projects/        → Active projects with deadlines (10 projects)
02 Areas/           → Ongoing responsibilities (7 areas)
03 Resources/       → Reference material (8 categories)
04 Archive/         → Completed/dropped items
Templates/          → Note templates (7 templates)
Assets/             → Images, PDFs, attachments
Daily Notes/        → Daily journal + Weekly/Monthly subfolders
```

## 🗓️ Daily Workflow
1. **Morning**: `Ctrl+Shift+N` → Fill Daily Note template
2. **During work**: Link to project MOCs with `[[`
3. **Evening**: Complete metrics, tomorrow's setup
4. **Weekly**: `Ctrl+Shift+W` → Weekly Review template

## 🔗 Key Entry Points
- **Home.md** — Vault index with all project links
- **Projects Kanban.kanban** — Visual project board
- **01 Projects/** — Each project has a MOC with run commands, tests, status
- **02 Areas/** — Ongoing responsibilities with recurring tasks
- **03 Resources/** — API refs, hardware specs, code snippets, docs

## 🛠️ Project MOC Pattern
Each project in `01 Projects/` has a MOC note with:
- **Quick Access** — Run commands, test commands, health endpoints
- **Architecture** — File tree, key files
- **Completed** — Checklist of done items
- **Open Items** — Blockers, features, decisions needed
- **Key Rules** — Project-specific conventions
- **Links** — Related areas, resources, skills

## 🤖 Hermes Integration
- **VYRSE** persona has full vault context
- **Skills** loaded on demand: `mlb-tracker`, `local-ai-model-management`, etc.
- **Cron jobs** tracked in Daily Notes → Hermes Interactions section
- **Subagents** spawned for parallel work → logged in Daily Notes

## 💡 Tips
- **Templates**: Use `Ctrl+T` → pick template, or auto-applied on folder creation
- **Links**: Type `[[` to autocomplete note names
- **Tags**: Type `#` for tags, use in Dataview queries
- **Properties**: YAML frontmatter for metadata (type, status, tags, dates)
- **Search**: `Ctrl+Shift+F` supports `tag:#project`, `path:"01 Projects"`, `task:"[ ]"`

## 🔄 Maintenance
- **Daily**: `Ctrl+Shift+N` (auto-opens on startup if configured)
- **Weekly**: `Ctrl+Shift+W` → Weekly Review
- **Monthly**: `Ctrl+Shift+M` → Monthly Note
- **Git**: Auto-commit hourly (Obsidian Git plugin)
- **Cleanup**: Archive completed projects to `04 Archive/`

---

*Vault configured: 2026-12-03 | PARA Method | Templater + Dataview + Periodic Notes*