---
type: project
status: active
tags: [project, f1, racing, gaming, optimization, iris-xe, steam, egpu]
created: 2026-11-26
updated: 2026-12-03
repo: C:/Program Files (x86)/Steam/steamapps/common/F1 25
state_file: C:/Users/arbau/Projects/Active/f1-25-gaming/STATE.md
---

# 🏁 F1 Racing (F1 25 + 26 Season Pack)

**Gaming on Dell Latitude 7440 (Iris Xe iGPU)** — target 60-75fps.

## 📍 Quick Access
- **Game**: Steam → F1 25 (`F1_25.exe`, 88GB installed, verified 2026-11-26)
- **Optimizer**: `C:/Users/arbau/f1_25_optimizer.py` (18,870 B, 2026-11-26)
- **Launcher**: Archived at `C:/Users/arbau/Desktop/Desktop_Archive/LAUNCH_F1_25_OPTIMIZED.bat` (writes Iris-Xe minimum profile to `%LOCALAPPDATA%\Codemasters\F1 25\settings`)
- **Tyre Map**: `LAUNCH_F1_TYRE_MAP.bat` → Chrome `--app` window (corner window, no chrome)
- **State file**: `C:/Users/arbau/Projects/Active/f1-25-gaming/STATE.md` (detailed runtime state)

## 🎮 Current Setup
| Component | Spec |
|-----------|------|
| GPU | Iris Xe (iGPU) — no dGPU |
| Target | 60-75fps @ 1080p low/med |
| Controller | DS4 via Bluetooth → DS4Windows |
| Optimizer | Python script: process priority, GPU scheduler, power plan |
| Profile apply status | **Not confirmed** — settings dir was "Not found yet" 2026-11-27; user said "just optimize my computer, I'll launch it myself" |

## 🔧 eGPU Plan — NOT ORDERED (target: Christmas 2026)
- **Hardware constraint**: Dell 7440 has **no free M.2 M-key slot** → OCuLink impossible; Thunderbolt only (TB4, PCIe 3.0 x4, ~32 Gbps, expect 15-25% loss)
- **Chosen trio** (reviewed 2026-11-27, ~$487 < $500 cap):
  1. OwlTree Thunderbolt eGPU dock — ~$78.38 used (Amazon) — user said "lock in the dock"
  2. Used RTX 3060 12GB — ~$379 (user corrected from $349)
  3. EVGA 500 W1 PSU — ~$29.99 (eBay)
- **Order status UNKNOWN** — no purchase confirmed. User: "I think I'm going to get that, it's on my list for Christmas"
- **Rejected**: MINISFORUM DEG1 OCuLink $109 (no M-key), DEG2 TB $219, Peladn RTX 3050 8GB $229

## 📊 Tyre Model (Validated)
| Compound | Dry Crossover | Wet Crossover |
|----------|---------------|---------------|
| C5→C4 | L*=11.4 [7.3,15.5] | — |
| Slick→Inter | — | 0.357mm [0.296,0.418] |
| Inter→Wet | — | 1.759mm [0.945,2.573] |
| Sector Wear | S1: 0.75, S2: 1.07, S3: 1.16 | — |

## ✅ Working
- [x] F1 25 installed + 26 season pack DLC
- [x] Optimizer script + desktop launcher (archived)
- [x] DS4 paired + DS4Windows running
- [x] Tyre map HTML launches in Chrome --app

## 🔄 Open
- [ ] Apply F1 optimizer profile once F1 25 creates its settings dir (or run as admin); confirm settings dir exists
- [ ] eGPU procurement (Christmas target)
- [ ] Tyre map visual polish ("premium product" standard)
- [ ] MultiViewer sync automation (S/D keys, follower offset)

## 🔗 Links
- [[01 Projects/TrackMania Spa/TrackMania Spa]]
- [[01 Projects/Spa Track Reconstruction/Spa Track Reconstruction]]
- [[02 Areas/F1 & Racing/F1 & Racing]]
- [[03 Resources/Hardware Specs/eGPU Build Plan]]
- State: `C:/Users/arbau/Projects/Active/f1-25-gaming/STATE.md`
