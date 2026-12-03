---
type: project
status: complete
tags: [project, trackmania, spa, map, gbx, validated]
created: 2026-11-26
updated: 2026-11-26
repo: C:/Users/arbau/trackmania-spa
---

# 🗺️ TrackMania Spa Map

**Complete, validated** — `out/Spa-Francorchamps.Map.Gbx` (2096 blocks) + `.Map.xml`. TM2020 only.

## 📍 Quick Access
- **Rebuild**: `.venv\Scripts\python.exe tools\compile_spa.py` → `validate_independent.py` → `corner_order_test.py` (12/12)
- **Console**: TM2020 only (Turbo cannot import custom maps to PS4)
- **Upload**: Ubisoft account → favourite → play from Local

## 🏗 Deliverables
| File | Size | Description |
|------|------|-------------|
| `out/Spa-Francorchamps.Map.Gbx` | 2096 blocks | Main map file |
| `out/Spa-Francorchamps.Map.xml` | — | XML representation |

## 🔧 Technical Details
- **GBX Format**: LZO1X raw (no header), surgery approach (don't hand-craft chunk stream)
- **Validation**: 12/12 corner order tests pass
- **Python Env**: `.venv` in project root

## ✅ Complete
- [x] Map compiles without errors
- [x] Independent validation passes
- [x] Corner order verified (12/12)
- [x] Ready for TM2020 upload

## 🔗 Links
- [[01 Projects/Spa Track Reconstruction/Spa Track Reconstruction]]
- [[02 Areas/F1 & Racing/F1 & Racing]]
- [[03 Resources/Documentation/TrackMania GBX Format]]