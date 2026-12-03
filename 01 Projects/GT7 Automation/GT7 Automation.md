---
type: project
status: active
tags: [project, gt7, ps4, automation, telemetry, neural-network, ds4]
created: 2026-09-26
updated: 2026-12-03
repo: C:/Users/arbau/WORK/gt7_automation
ps4_ip: 192.168.1.207
laptop_ip: 192.168.1.54
state_file: C:/Users/arbau/Projects/Active/gt7_automation/STATE.md
---

# 🏎️ GT7 Automation

**PS4 automation via UDP telemetry** — revived 2026-11-25 (was dormant since Sep 2026).

## 📍 Quick Access
- **Telemetry**: UDP from PS4 `192.168.1.207` → laptop `192.168.1.54`
- **Decryption**: Salsa20 confirmed (Lap 15/0, Fuel 54.9-55/100, Speed 61, RPM 6834, Throttle 255%)
- **Output Path**: Laptop Bluetooth DS4 → DS4Windows + Python/vgamepad/Bleak → PS4
- **Key File**: `telemetry_brain.py` (650+ lines, NN policy + evolutionary learning, pit strategy)
- **State file**: `C:/Users/arbau/Projects/Active/gt7_automation/STATE.md`

## ✅ Verified Working (2026-11-26)
- [x] **DS4 paired to laptop via Bluetooth** — PowerShell PnP: "Wireless Controller" Status OK
- [x] **DS4Windows 3.3.3 RUNNING** — PID 13444, StartTime 2026-11-25 20:14:06 EST (survived overnight)
- [x] Executable: `C:\Users\arbau\WORK\gt7_automation\ds4windows-3-3-3\DS4Windows\DS4Windows.exe`
- [x] UDP telemetry broadcasting from PS4, Salsa20 decryption working
- [x] `vgamepad` + `Bleak` installed

## 🔧 Critical Path Correction
- **Project lives at**: `C:\Users\arbau\WORK\gt7_automation\` — NOT `C:\Users\arbau\gt7_automation\`
- Contents: `telemetry_brain.py`, `telemetry_dashboard.py`, `verify_ds4windows.py`, `chiaki/`, `REMOTE_PLAY_SETUP.md`, several DS4Windows builds

## 🔄 Output Path Status
- laptop Bluetooth DS4 → DS4Windows → PS4 192.168.1.207 — **UNBLOCKED** (DS4 paired, DS4Windows running)
- **Unverified**: Whether PC actually forwards inputs to PS4 for GT7; whether "One More Lawn" sees pad as XInput

## 🔧 Technical Details
- **GT-Telem**: `TurismoClient.start()` blocks — use raw UDP
- **DS4Windows config**: `C:\Users\arbau\AppData\Roaming\DS4Windows\Profiles.xml` (touched 2026-11-26 03:05)
- **Helper scripts** (scratch): `unpair_ds4.ps1`, `check_ds4.ps1`

## 🔗 Links
- [[02 Areas/F1 & Racing/F1 & Racing]]
- [[03 Resources/Hardware Specs/PS4 Network Setup]]
- State: `C:/Users/arbau/Projects/Active/gt7_automation/STATE.md`
