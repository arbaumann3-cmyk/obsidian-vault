---
type: project
status: building
tags: [project, jarvis, voice, homeassistant, wyoming, hermes, cross-device]
created: 2026-11-25
updated: 2026-12-03
repo: C:/Users/arbau/ha-hermes-voice
state_file: C:/Users/arbau/Projects/Active/jarvis-hub/STATE.md
---

# 🎙️ Jarvis Voice Stack

**Home Assistant + Wyoming bridge + Hermes** — cross-device voice control.

## 📍 Quick Access
- **Bridge**: `C:/Users/arbau/ha-hermes-voice/bridge/`
  - `tts_sapi.py` — SAPI TTS on `tcp://0.0.0.0:10301`
  - `wyoming_bridge.py` — Satellite bridge on `tcp://0.0.0.0:10302`
- **STT**: faster-whisper on 10300 (WSL/VM-side)
- **Phone Wake**: "Hey Jarvis"
- **PC Wake**: "hey computer" (sherpa)
- **Fire TV**: ADB control via `tv_control.py`
- **State file**: `C:/Users/arbau/Projects/Active/jarvis-hub/STATE.md` (Jarvis Home Hub build plan)

## 🏗 Architecture
```
Phone (Hey Jarvis) → Wyoming STT (10300) → Wyoming Bridge (10302) → Hermes API (8642) → TTS (10301) → Audio
                                                                    ↓
                                                              HA Bridge (TokenHarbor direct)
```

## ✅ Working
- [x] Wyoming bridge (STT → Hermes → TTS loopback verified)
- [x] HA bridge uses TokenHarbor direct (`CHAT_BACKEND=direct`)
- [x] Fire TV ADB control (`com.formulaone.production`, ER401 fix: `f1.com/pair`)
- [x] Ports open: 8124, 8642, 8643, 8766, 10300
- [x] Cron: BF sweep (21:00), Dream (03:00) with catch-up

## 🔧 Critical Interpreter & Packages
- **Python**: `C:\Users\arbau\AppData\Local\hermes\tools\python-3.14.9+20261021-win32-x64\pythonw.exe`
- **Packages**: `wyoming==1.11.0`, `aiohttp`, `pywin32` (312+ for cp314)

## 🔄 Restart + Verify
1. Kill: `MSYS_NO_PATHCONV=1 taskkill /F /PID <pid>` (find via `netstat -ano | grep :1030`)
2. Restart: `MSYS_NO_PATHCONV=1 cmd /c "C:\Users\arbau\ha-hermes-voice\bridge\restart_tts_bridge.bat"`
3. Verify: 3 sequential `describe` connections per service, `Synthesize` on 10301, loopback test

## 🏗 Jarvis Home Hub Build Plan (from STATE.md)
| Part | Choice | Price seen |
|------|--------|-----------|
| Tower (preferred) | HP ProDesk 600 G6 Tower — i5-10400, 32GB DDR4, 512GB NVMe, Win11 Pro, Grade A | ~$530 (System Liquidation, 7% auto) |
| Tower (cheapest) | HP ProDesk 600 G4 Tower — i5-8500, 16GB (upgrade to 32GB ~+$40) | ~$369 |
| GPU | used RTX 3080 10GB GDDR6X (BuyRefurbished, NC local) | ~$380 |
| PSU | Corsair RM750e 750W ATX 3.0 | ~$110 |
| SSD | Samsung 990 Pro 2TB | ~$390 |
| NIC | Intel X550-T2 dual 10GbE + USB-C 10GbE adapter + Cat6a | ~$220 |

**REJECTED**: HP ProDesk 400 G7 SFF (low-profile PCIe only, 210W PSU, 2 RAM slots — cannot take full RTX 3080)

**Budget**: ~$1,000-1,500 (grew from $300-500 mini-PC idea)

**Status**: No order confirmed as of 2026-11-26. Nov 2026 refurb towers/GPUs have no BF doorbusters — Pre-BF codes ARE the sale. Recommendation: buy tower now, GPU in January.

## 🔗 Links
- [[01 Projects/Phone JARVIS Assistant/Phone JARVIS Assistant]] (separate system)
- [[02 Areas/AI & Automation/AI & Automation]]
- Skill: `wyoming-voice-stack-windows`
- State: `C:/Users/arbau/Projects/Active/jarvis-hub/STATE.md`
