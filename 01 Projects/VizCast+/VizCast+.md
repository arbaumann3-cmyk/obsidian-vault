---
type: project
status: active
tags: [project, baseball, statcast, savant, visualization, python, javascript]
created: 2026-11-07
updated: 2026-11-30
repo: C:/Users/arbau/vizcast
port: 8077
---

# 📊 VizCast+

**Statcast/Savant game visualiser** — 215 tests pass (188 Node + 27 Python). Default theme: Savant light.

## 📍 Quick Access
- **Run**: `VIZCAST_PORT=8077 python vizcast.py` → `http://127.0.0.1:8077`
- **Tests**: `node tests/test_{pitch3d,plots,field}.js` + `python -m unittest discover -s tests`
- **Data**: `static/baselines.json` (~440KB, 661K pitches from 2026 season)

## 🏗 Architecture
```
vizcast/
├── vizcast.py          # Python server
├── static/
│   ├── ui.js           # Grid layout owner
│   ├── settings.js     # Settings drawer
│   ├── pitch3d.js      # 3D pitch visualization
│   ├── plots.js        # Charts (strike zone, movement, etc.)
│   └── field.js        # Field overlay
├── tests/              # Node + Python tests
└── baselines.json      # Only runtime dependency
```

## ✅ Completed
- [x] 3 ui.js layout test failures fixed (DEFAULT_RATIOS mismatch + outdated expectation)
- [x] 215 tests pass
- [x] Savant light default theme
- [x] Baselines from 661K pitches (2026 regular season)

## 🔄 Open Items
- [ ] Polish visuals to "premium product" standard (dark theme, deliberate layout, motion)
- [ ] One-click launch via Desktop LAUNCH_F1_TYRE_MAP.bat pattern
- [ ] Chrome --app window for chromeless experience

## 📋 Key Rules
- Vanilla JS, no build step
- `ui.js` owns grid layout, `settings.js` owns settings drawer
- Raw cache ~482MB (excluded from zip)
- Verify rendered output visually before presenting

## 🔗 Links
- [[01 Projects/MLB Tracker/MLB Tracker]]
- [[03 Resources/Documentation/Statcast API]]