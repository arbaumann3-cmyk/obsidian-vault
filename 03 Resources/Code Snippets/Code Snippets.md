---
type: resource
tags: [resource, code, snippets, patterns, templates, reusable]
created: 2026-11-30
updated: 2026-11-30
---

# 💾 Code Snippets

**Reusable code patterns, templates, and boilerplate** for common tasks.

## 📂 Categories
| Category | Examples |
|----------|----------|
| Terminal Commands | MSYS/bash patterns, encoding fixes, path handling |
| Python CLI | `sys.argv` parsing, JSON/CSV I/O, error handling |
| Python Async | `asyncio`, `aiohttp`, `websockets` patterns |
| Database | `sqlite3` CRUD, migrations, connection pooling |
| Hermes Skills | Skill frontmatter, tool definitions, output schemas |
| Obsidian Plugin | CLI commands, Headless sync, Canvas JSON |
| Web Scraping | `web_extract`, `browser_exec`, Defuddle |
| Git Workflow | Commit messages, branching, PR templates |

## 🎯 Frequently Used
```python
# Python CLI pattern (contacts_cli.py)
import sys, json
def main():
    cmd, *args = sys.argv[1:]
    if cmd == "add": ...
    elif cmd == "list": ...

# SQLite pattern
import sqlite3
conn = sqlite3.connect("data.db")
conn.execute("CREATE TABLE IF NOT EXISTS ...")

# Hermes delegate_task
tasks = [{"goal": "...", "context": "...", "output_schema": {...}}]
```

## 🔗 Quick Links
- [[03 Resources/Documentation/Terminal Commands]]
- [[03 Resources/Documentation/Python CLI Patterns]]
- [[01 Projects/MLB Tracker/MLB Tracker]] (app.py patterns)
- [[01 Projects/VizCast+/VizCast+]] (vizcast.py patterns)
- [[01 Projects/Trading System/Trading System]] (6-file structure)

## 📅 Maintenance
- Add patterns after solving new problems
- Tag with project for context
- Keep runnable and tested