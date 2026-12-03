---
type: resource
tags: [resource, articles, blog-posts, tutorials, saved-reads]
created: 2026-11-30
updated: 2026-11-30
---

# 📰 Articles

**Saved articles, blog posts, tutorials** — extracted via Defuddle/Hermes, linked to projects.

## 📂 By Source
| Source | Topics | Tool |
|--------|--------|------|
| Black Forest Labs | FLUX releases, distillation | AI & Automation |
| Google Research | Veo, Gemini, Gemma | AI & Automation |
| Formula1.com / FIA | Technical bulletins, schedule | F1 & Racing |
| Pirelli Motorsport | Tyre compounds, allocations | F1 & Racing |
| Obsidian Blog | Plugin updates, workflows | AI & Automation |
| Hermes/Wilford | Agent patterns, skills | AI & Automation |
| MLB/Statcast | API changes, new endpoints | MLB Tracker, VizCast+ |

## 🎯 Extraction Workflow
1. **Find article** → Hermes `web_extract` or `browser_exec`
2. **Defuddle** → Clean Markdown (Hermes `obsidian:defuddle` skill)
3. **Save** → `00 Inbox` with source URL + date
4. **Process weekly** → Move here, link to project, tag

## 📋 Article Template
```markdown
---
source: "https://..."
date_saved: 2026-11-30
tags: [article, f1, tyre]
project: "[[01 Projects/F1 Racing/F1 Racing]]"
---

# Article Title

## Key Points
- Point 1
- Point 2

## Action Items
- [ ] Task from article
```

## 🔗 Quick Links
- [[03 Resources/Tools & Software/Defuddle]]
- [[00 Inbox/]]
- Hermes skill: `obsidian:defuddle`

## 📅 Maintenance
- Weekly Inbox processing
- Archive read/unactionable
- Keep actionable linked to projects