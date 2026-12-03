---
type: project
status: complete
tags: [project, spa, track, reconstruction, fia, geometry, elevation, validation]
created: 2026-11-26
updated: 2026-11-26
repo: C:/Users/arbau/spa-track
---

# 📐 Spa Track Reconstruction

**Complete, 15/15 validation controls pass** — FIA Licence 20, 7.004 km, clockwise, reference width 10m.

## 📍 Quick Access
- **Rebuild**: `tools/refine_pass9.py` → `tools/validate_final.py`
- **Path**: `C:/Users/arbau/spa-track/`

## 🏗 Deliverables
| File | Description |
|------|-------------|
| `SPA_REFERENCE.md` | 774 lines, full documentation |
| `spa_centerline_fia.csv` | 331 vertices, FIA centerline |
| `spa_corners_fia.csv` | 19 corners, FIA spec |
| `spa_francorchamps.geojson` | GeoJSON export |
| `validation_final.json` | 15/15 controls pass |

## 📊 Specifications
| Parameter | Value |
|-----------|-------|
| FIA Licence | 20 |
| Length | 7.004 km |
| Direction | Clockwise |
| Reference Width | 10 m |
| Elevation Relief | 107 m |
| DEM | Raw, published as own column (position-to-value verified) |

## ✅ Validation
- [x] 15/15 controls pass
- [x] FIA licence 20 compliance
- [x] Centerline geometry verified
- [x] Corner positions match FIA spec
- [x] Elevation profile validated

## 🔗 Links
- [[01 Projects/TrackMania Spa/TrackMania Spa]]
- [[02 Areas/F1 & Racing/F1 & Racing]]
- Skill: `motorsport-circuit-data-sources`