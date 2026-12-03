---
type: project
status: working
tags: [project, presence, dimmer, mediapipe, iris, calibration, python]
created: 2026-11-25
updated: 2026-11-30
repo: C:/Users/arbau
---

# 👁️ Presence Dimmer v13

**Working** — MediaPipe FaceLandmarker iris tracking, calibration saved. Toggle via Desktop shortcut.

## 📍 Quick Access
- **Script**: `C:/Users/arbau/presence_dimmer_v13.py`
- **Model**: `C:/Users/arbau/face_landmarker.task`
- **Calibration**: `C:/Users/arbau/presence_dimmer_calibration.json`
- **Toggle**: Desktop → `ToggleDimmer.bat`

## 🏗 Architecture
- **Iris Tracking**: MediaPipe FaceLandmarker (not face detection)
- **Calibration**: Saved permanently (no re-calibration needed)
- **Response**: Dim within 0.5s, brighten instantly
- **Brightness**: Restores to pre-dim level (not full brightness)

## ⚠️ Known Limitations
- **Camera LED**: Hardware-only, cannot be disabled via software
- **PowerShell subprocess**: Needs `CREATE_NO_WINDOW` + `-WindowStyle Hidden` from GUI apps

## ✅ Working
- [x] Iris tracking via MediaPipe
- [x] Calibration persistence
- [x] Desktop toggle (ToggleDimmer.bat)
- [x] v13 stable

## 🔗 Links
- [[02 Areas/Coding & Development/Coding & Development]]
- [[03 Resources/Tools & Software/MediaPipe]]