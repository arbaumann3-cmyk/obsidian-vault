---
type: resource
tags: [resource, hardware, specs, laptop, phone, tv, egpu, build-plans]
created: 2026-11-30
updated: 2026-11-30
---

# 💻 Hardware Specs

**Device specifications, build plans, and upgrade paths** for all devices.

## 📱 Current Devices
| Device | Spec | IP | Notes |
|--------|------|-----|-------|
| **Dell Latitude 7440** | i7-1365U, 32GB LPDDR5, 1TB NVMe, Iris Xe | 192.168.1.54 | Primary laptop |
| **Samsung Galaxy A16** | SM-A166U, Android 16, 4GB RAM (+12GB virtual) | Tailscale 100.80.58.0 | Phone |
| **PS4** | Standard, GT7 automation target | 192.168.1.207 | UDP telemetry |
| **Toshiba 43V35KU Fire TV** | Fire OS, F1 TV app | 192.168.1.34 | ADB control |
| **HP ProDesk 600 G6 Tower** (planned) | i5-10400, 32GB DDR4, 512GB + RTX 3080 10GB | — | Jarvis Home Hub |

## 🏗 eGPU Build Plan (Black Friday Watch)
| Component | Model | Price | Status |
|-----------|-------|-------|--------|
| TB3 Dock | OwlTree (used, Amazon) | $78.38 | Watching |
| GPU | HP RTX 3060 12GB (used, eBay) | $379 | Watching |
| PSU | EVGA 500W1 | $29.99 | Watching |
| **Total** | | **~$487** | Under $500 cap |

**Bottleneck Analysis**: TB4 PCIe 3.0 x4 ~32Gbps, 15-25% loss. DDR5 32GB $450 vs DDR4 64GB $497 (capacity > speed for AI).

## 🏗 Jarvis Home Hub Build
| Component | Model | Est. Price |
|-----------|-------|------------|
| Tower | HP ProDesk 600 G6 (i5-10400/32GB/512GB) | ~$530 (System Liquidation 7% off) |
| GPU | Used RTX 3080 10GB | ~$380 |
| PSU | Corsair RM750e | ~$100 |
| NVMe | Samsung 990 Pro 2TB | ~$150 |
| 10GbE NIC | Intel X550-T2 | ~$80 |
| **Total** | | **~$1,240** |

**Rejected**: ProDesk 400 G7 SFF (low-profile PCIe only, 210W PSU, 2 RAM slots)

## 🔧 Peripherals
- **DS4 Controller**: Paired via Bluetooth to laptop, DS4Windows 3.3.3
- **Webcam**: "HD Webcam eMeet C950" (USB), built-in "HI556"
- **Ebike**: Eskute M300F (52V 20.8Ah, 1200W peak, full suspension)

## 🔗 Quick Links
- [[01 Projects/F1 Racing/F1 Racing]] (eGPU for gaming)
- [[01 Projects/GT7 Automation/GT7 Automation]] (PS4 + DS4)
- [[01 Projects/Jarvis Voice Stack/Jarvis Voice Stack]] (Home Hub)
- [[02 Areas/Finance & Budgeting/Finance & Budgeting]] (budget tracking)

## 📅 Maintenance
- Black Friday: Check prices, pull trigger
- Quarterly: Dust, thermal paste check
- Annual: SSD health, battery cycles