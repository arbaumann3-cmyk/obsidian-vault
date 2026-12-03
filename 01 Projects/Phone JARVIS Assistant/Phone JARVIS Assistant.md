---
type: project
status: setup
tags: [project, jarvis, android, phone, pc, tailscale, standalone]
created: 2026-11-22
updated: 2026-11-30
repo: C:/Users/arbau/jarvis
---

# 📱 Phone JARVIS Assistant

**Standalone AnaaySampat/jarvis** — separate from Hermes voice stack. Own brain, own phone↔PC link.

## 📍 Quick Access
- **Phone APK**: `com.jarvis.app` (v2.5.6-RC3, patched via GitHub Actions)
- **PC App**: `C:/Users/arbau/AppData/Local/JARVIS/` (`jarvis-backend.exe` + `jarvis-studio-gui.exe`)
  - Backend: `ws://0.0.0.0:8765` (Tailscale-only)
- **Fork**: `C:/Users/arbau/jarvis/` (myfork: `github.com/arbaumann3-cmyk/jarvis`, origin: `AnaaySampat/jarvis`)
- **Phone-PC**: Paired over Tailscale (phone `100.80.58.0`, PC `100.73.125.83`)

## 🏗 Architecture
```
Phone (AnaaySampat/jarvis) ←Tailscale→ PC (jarvis-backend:8765)
                                    ↓
                              May call Hermes when needed
```

## ✅ Working
- [x] Phone APK built & installed (GitHub Actions)
- [x] PC backend + GUI running
- [x] Tailscale pairing verified (backend log: `[Auth] PAIRED`, `[WebRTC] connected`)
- [x] ADB over Tailscale: `adb -s 100.80.58.0:5555 ...`

## ⚠️ Blockers
- **Router AP isolation** blocks phone↔Fire TV (phone on Tailscale `100.x`, TV on LAN `192.168.1.x`)
  - Fix: TV on Tailscale or shared L2 segment
- **Samsung clipboard**: `adb shell cmd clipboard` no-ops → use `adb shell input text '<value>'`
- **APK patching**: Requires GitHub Actions (no local Android toolchain)
- **Samsung backspace**: `input keyevent 67` often fails → close/reopen field

## 🔧 Verify (Don't Trust Self-Reports)
- Paired state: Read backend log, not UI
- Installed: `adb shell pm list packages | grep jarvis`
- Foreground: `dumpsys activity`

## 🔗 Links
- [[01 Projects/Jarvis Voice Stack/Jarvis Voice Stack]] (separate HA/Wyoming system)
- [[02 Areas/AI & Automation/AI & Automation]]
- Skill: `phone-jarvis-assistant`