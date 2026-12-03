---
type: project
status: active
tags: [project, mlb, baseball, python, javascript, live-stats]
created: 2026-10-16
updated: 2026-11-30
repo: C:/Users/arbau/MLBTracker
port: 8080
---

# ⚾ MLB Tracker

**Live baseball stats companion** — serves on `127.0.0.1:8080`, 67/67 tests pass.

## 📍 Quick Access
- **Run**: `MLB_PORT=8080 python app.py` (from `C:/Users/arbau/MLBTracker`)
- **Health**: `GET /api/ping` → `{ok, srcMtime, pid, port}`
- **Tests**: `python -m unittest discover -s tests`
- **Mock Server**: `python run_mock.py` (port 8091, game pk 900001)

## 🏗 Architecture
```
MLBTracker/
├── app.py              # stdlib HTTP server, MLB Stats API v1.1
├── static/
│   ├── index.html      # Entry point
│   ├── app.js          # All JS (node --check validates)
│   └── style.css
├── tests/              # 63 backend + 27 browser = 90 tests
└── pitches.db          # Local cache (retention policy TBD)
```

## ✅ Completed (2026-10-16)
- [x] Shared AbortController injection removed
- [x] `refreshFailed` trusted by client
- [x] Season panel labels fixed
- [x] Watchdog + single-instance guard added
- [x] 27/27 banner behavior tests pass
- [x] 42/42 two-game browser tests pass
- [x] 63/63 backend tests pass
- [x] Stale-tab trap fixed (BUILD_STAMP + auto-reload)

## 🔄 Open Items
- [ ] **Pitches.db retention policy** — user decision needed
- [ ] **Two-game video/multiview** — deferred (no MLB.tv API)
- [ ] Playwright e2e tests — never verified end-to-end

## 📋 Key Rules
- JS stays in `static/app.js` (not embedded in Python)
- Kill server by PID: `netstat -ano | grep ':8080'` → `MSYS_NO_PATHCONV=1 taskkill /F /PID <pid>`
- Verify `srcMtime` from `/api/ping` matches `app.py` mtime
- Browser tests: Playwright Core → system Edge only

## 🔗 Links
- [[03 Resources/Documentation/MLB Stats API]]
- [[01 Projects/VizCast+/VizCast+]]
- Skill: `mlb-tracker`