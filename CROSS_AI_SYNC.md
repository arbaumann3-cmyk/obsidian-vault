---
type: reference
tags: [cross-ai, sync, pattern, documentation, portable]
created: 2026-12-03
updated: 2026-12-03
---

# Cross-AI Sync Pattern — How Any AI Uses This Vault

**Purpose**: Document the markdown patterns so any AI (Claude, Codex, Kimi, Gemini, etc.) can read/write context without Hermes-specific skills.

---

## 📖 Read First (on every session start)

1. **`HERMES_CONTEXT.md`** — Full runtime state (models, projects, config, paths, voice stacks, eGPU, home hub)
2. **`01 Projects/<Name>/<Name>.md`** — Active project MOCs (run commands, status, open items, STATE.md links)
3. **`Daily Notes/YYYY-MM-DD.md`** — Today's focus, completed, in-progress, metrics, Hermes interactions
4. **`Projects Kanban.kanban`** — Visual project board (Backlog/Ready/In Progress/Review/Done)

---

## ✍️ Write Pattern (when you have signal worth keeping)

### 1. Daily Note — Append to `## 🤖 Hermes Interactions` (or `## 🤖 <YourName> Interactions`)

```markdown
- **2026-12-03 10:50 EST** — <What happened. Decision, completion, finding, config change.>
```

**Example:**
```markdown
- **2026-12-03 10:50 EST** — Updated F1 Racing MOC: eGPU plan locked (OwlTree TB3 $78.38 + RTX 3060 $379 + EVGA 500W1 $29.99 = $487). Delegation model confirmed: nemotron-3-ultra via OpenRouter.
```

### 2. Project MOC — Update frontmatter + relevant section

```yaml
# In frontmatter:
updated: 2026-12-03
status: active  # or planning, on-hold, complete, dropped
```

```markdown
## 🔄 Open Items
- [ ] eGPU procurement (Christmas target)
- [ ] Tyre map visual polish

## ✅ Working
- [x] Optimizer script + desktop launcher (archived)
```

### 3. HERMES_CONTEXT.md — Update specific section

Find the relevant table/section and edit inline. Keep it current.

**Example — Models table:**
```markdown
| Role | Model | Provider | Notes |
|------|-------|----------|-------|
| Delegation | nemotron-3-ultra-550b-a55b:free | OpenRouter | MAIN model |
```

### 4. Resource MOCs — Add references

```markdown
| API | Purpose | Auth | Project |
|-----|---------|------|---------|
| New API | What it does | Key type | Project Name |
```

---

## 🔄 Git Sync (after any writes)

```bash
cd /path/to/obsidian-vault
git add -A
git commit -m "Sync: <what changed> — <your name>"
git push
```

**Remote**: `https://github.com/arbaumann3-cmyk/obsidian-vault.git` (token in URL for auth)

---

## 📂 Key File Paths

| Content | Path |
|---------|------|
| Master context | `HERMES_CONTEXT.md` |
| Project MOCs | `01 Projects/<Name>/<Name>.md` |
| Daily notes | `Daily Notes/YYYY-MM-DD.md` |
| Weekly notes | `Daily Notes/Weekly/YYYY-WWW.md` |
| Kanban board | `Projects Kanban.kanban` |
| Templates | `Templates/*.md` |
| Area MOCs | `02 Areas/<Name>/<Name>.md` |
| Resource MOCs | `03 Resources/<Category>/<Category>.md` |

---

## 🎯 What to Capture (Signal, Not Noise)

| Capture | Don't Capture |
|---------|---------------|
| Decisions made | Every tool call |
| Task completions | Internal reasoning |
| Status changes | Raw conversation |
| Config changes (models, ports, cron) | Token counts |
| New findings/references | Failed attempts |
| Blocker resolutions | Routine operations |

---

## 🤝 Multi-AI Workflow

```
AI A (Hermes)          GitHub          AI B (Claude/Codex/Kimi)
    │                   │                      │
    ├─ writes ─────────►│                      │
    │                   ├─ push ──────────────►│
    │                   │                      ├─ pulls
    │                   │                      ├─ reads context
    │                   │                      ├─ writes updates
    │                   │◄─ push ──────────────┤
    │                   │                      │
    ▼                   ▼                      ▼
Has latest context ←────── sync loop ────────► Has latest context
```

---

## 🛠️ Hermes Skill (for reference)

Hermes has a skill `obsidian-sync` with functions:
- `append_daily_note(entry)`
- `update_project_moc(project, updates)`
- `update_hermes_context(section, content)`
- `log_cron(job, status, details)`
- `git_commit_push(message)`

**Other AIs don't use this skill** — they write markdown directly using the patterns above.

---

## 🔑 Secrets (NOT in vault)

| Secret | Managed By |
|--------|------------|
| Hermes API key | Hermes config.yaml |
| TokenHarbor/OpenRouter keys | Hermes config |
| Together AI / Polygon.io / IBKR | Trading System deployment |
| Firebase service account | Phone JARVIS |
| Fire TV pairing token | `f1.com/pair` |

---

*Any AI with this repo = full context. Keep patterns consistent.*