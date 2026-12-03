---
type: reference
tags: [hermes, context, runtime, state, master-reference, portable]
created: 2026-12-03
updated: 2026-12-03
---

# HERMES CONTEXT — Portable Runtime State

**Purpose**: Single source of truth. If Hermes is wiped, any AI reading this vault can resume all projects, workflows, and context.

> **Last synced**: 2026-12-03 10:15 EST
> **Source**: Hermes memory + PROJECT STATE.md files + active config

---

## User Profile (Alan)
- **16**, Holly Springs High School (Avent Acres, NC 27540)
- **Schedule**: School days 6 AM wake / 11 PM bed; other days ~8 AM wake
- **Devices**: Dell Latitude 7440 (i7-1365U, 32GB LPDDR5, 1TB NVMe, Iris Xe) — 192.168.1.54
  Samsung Galaxy A16 (SM-A166U, Android 16) — Tailscale 100.80.58.0
  PS4 (GT7 target) — 192.168.1.207
  Toshiba 43V35KU Fire TV — 192.168.1.34
- **Comm style**: Direct, no hedging, kills threads with "forget about X", verifies before reporting
- **Coding**: Self-rated 2/10 — needs complete runnable files, not snippets
- **Browser**: Chrome only (Family Link blocks DevTools/extensions)
- **AI preference**: Free cloud models (TokenHarbor/Nous), not local

---

## Active Projects (10 + 1)
| Project | Status | Key State | State File |
|---------|--------|-----------|------------|
| MLB Tracker | Active | 67/67 tests, pitches.db retention TBD | — |
| VizCast+ | Active | 215 tests pass, premium visual polish needed | — |
| Trading System | Paper-only | 37.9% return, 0.26 Sharpe, needs broker/data/cloud | — |
| GT7 Automation | Active | DS4 paired, DS4Windows running, output path unblocked | Projects/Active/gt7_automation/STATE.md |
| Jarvis Voice Stack | Building | Wyoming bridge loopback works, Home Hub build planned | Projects/Active/jarvis-hub/STATE.md |
| Phone JARVIS | Setup | APK built, Tailscale paired, Fire TV blocked by AP isolation | — |
| Presence Dimmer | Working | v13, MediaPipe iris, calibration saved, ToggleDimmer.bat | — |
| TrackMania Spa | Done | 2096 blocks, 12/12 corner tests, TM2020 only | — |
| Spa Track Recon | Done | 15/15 controls, FIA Licence 20, 7.004km | — |
| F1 Racing | Active | Optimizer built, eGPU ~$487 plan (Christmas) | Projects/Active/f1-25-gaming/STATE.md |
| Hermes Multi-Agent | Active | agent-manager v0.50.0 front end, Hermes 0.23.5 caveat | Projects/Active/hermes-multi-agent-terminal/STATE.md |

> **Dropped (do not revive)**: Website business ($799), Garage listings, E-commerce, F1 Fire TV playback

---

## Hermes Runtime Config (verified 2026-12-02)

### Models
| Role | Model | Provider | Notes |
|------|-------|----------|-------|
| Default | qwen/qwen4-max:free | Nous | Was qwen4max:free — NO LONGER FREE |
| Delegation | nvidia/nemotron-3-ultra-550b-a55b:free | OpenRouter | MAIN model |
| MOA Aggregator | stepfun/step-3.7-flash:free | Nous | MOA enabled but top-level moa.enabled=false |

### Delegation Routes (model_map.routes)
- tokenrouter + openrouter only — NO Nous models in subagents
- Free only: openrouter 1000/day, tokenharbor 200/day
- Auxiliaries (free_only=true):
  - vision/compression/review/title/skills_hub/mcp/profile_describer/voice_chat/monitor -> Nous free (stepfun/step-3.7-flash:free, upstage/solar-mini4:free, meituan/longcat-2.5:free, reflection/beam-1.0-501b-a23b:free)
  - curator/sales_analysis/data_extraction -> TokenHarbor (deepseek-v4.1-flash:free, qwen3.8-flash, mimo-v2.6-flash)
  - web_summary/email_drafting -> OpenRouter nemotron

### API & Ports
- Hermes API: 127.0.0.1:8642 + key hermes_314218889cd115174cfe1cf4e48cf907a2905f31e7cad78a268e0e79a011d75f
- Voice ports open: 8124, 8642, 8643, 8766, 10300
- Wyoming TTS: 10301 (SAPI), Bridge: 10302 — NOT listening on 10301/10302 (HA/Piper uses 8123/8124)

### Cron Jobs (verified 2026-12-02)
- Dream (0 3 * * *): model=deepseek-v4.1-flash:free via TokenHarbor — Dec 2 run completed 07:45 but delivery_failed; Dec 3 03:00 skipped (laptop asleep), catch_up fired 08:53
- BF Sweep (e637ba194b04): DELETED after last run Nov 30 07:06
- Laptop sleeps overnight -> cron ticks skipped -> catch_up resumes on wake

---

## Critical Technical Facts (must-know)

| Area | Fact |
|------|------|
| MSYS2 paths | /c/Users/... fails silently — use relative, PowerShell, Python raw paths, or find |
| strftime | %-I fails on Windows — use manual 12hr helper |
| taskkill | //F mangled by MSYS — use MSYS_NO_PATHCONV=1 taskkill /F /PID or PowerShell Stop-Process |
| browser_exec | Times out — use Playwright Core driving system Edge |
| write_file | Stale write blocked — write to new path then mv -f |
| delegate_task | Async — sync return often empty; real result in ~/AppData/Local/hermes/cache/delegation/live/<id>/task-0.log |
| delegation config | Provider and model as TWO separate keys, never combined nous:<model> |
| Hermes config.yaml | Security-restricted — edit via hermes config set only |
| Chrome | --load-extension blocked by Family Link/school policy |
| ADB wireless | Requires re-pairing after timeout/restart |
| pm clear | Wipes ALL app data (not just cache) |
| vision_analyze | 429 rate limit ~13-15 min retry — keep capturing frames, retry ID after cooldown |
| GBX format | LZO1X raw (no header), surgery approach |
| TrackMania | TM2020 only (Turbo cannot import custom maps to PS4) |
| Dell 7440 RAM | Max 4800MHz LPDDR5 — 6400MHz physically impossible |
| WSL Ubuntu-24.04 | IS the Home Assistant voice stack (Hey Jarvis phone satellite) — NEVER delete |
| Chrome cache | NEVER delete — permanent rule |
| Hermes install | Microsoft Store app NousResearchInc.HermesAgent (payload in WindowsApps) — working CLI = C:\Users\arbau\AppData\Local\Microsoft\WindowsApps\hermes.exe |
| Obsidian | Installed AppData/Local/Programs/Obsidian; vault C:/Users/arbau/Documents/Obsidian Vault (PARA) |

---

## Key Paths

| Purpose | Path |
|---------|------|
| Projects root | C:/Users/arbau/Projects/{Active,Archived,Research}/ |
| Tools | C:/Users/arbau/Tools/{AI_Tools,Chrome_Profiles,JARVIS,Android_SDK,CrossDevice,DS4Windows}/ |
| Soul.md | C:/Users/arbau/AppData/Local/hermes/SOUL.md |
| Memory | C:/Users/arbau/AppData/Local/hermes/memories/MEMORY.md + USER.md |
| Hermes config | C:/Users/arbau/AppData/Local/hermes/config.yaml |
| Lessons | C:/Users/arbau/lessons/training/ |
| Obsidian Vault | C:/Users/arbau/Documents/Obsidian Vault/ |
| STATE.md files | C:/Users/arbau/Projects/Active/<proj>/STATE.md |

---

## Voice Stacks (Two Separate Systems)

### 1. HA + Wyoming + Hermes (Cross-Device)
- Phone wake: Hey Jarvis -> Wyoming STT (10300) -> Bridge (10302) -> Hermes API (8642) -> TTS (10301)
- PC wake: hey computer (sherpa)
- Fire TV: ADB via tv_control.py (ER401 fix: f1.com/pair)
- HA bridge: TokenHarbor direct (CHAT_BACKEND=direct)
- WSL: Ubuntu-24.04 runs HA (hass in ha_venv, port 8123, HASS_BRIDGE_URL=http://172.26.112.1:8643/v1)

### 2. Phone JARVIS (Standalone, AnaaySampat/jarvis)
- Phone APK: com.jarvis.app v2.5.6-RC3 (patched via GitHub Actions)
- PC App: C:/Users/arbau/AppData/Local/JARVIS/ (jarvis-backend.exe + jarvis-studio-gui.exe, ws://0.0.0.0:8765 Tailscale-only)
- Fork: C:/Users/arbau/jarvis/ (myfork: github.com/arbaumann3-cmyk/jarvis, origin: AnaaySampat/jarvis)
- Phone-PC: Paired over Tailscale (phone 100.80.58.0, PC 100.73.125.83)
- Blocker: Router AP isolation blocks phone<->Fire TV (phone on Tailscale 100.x, TV on LAN 192.168.1.x)
- Goal: Standalone brain, own phone<->PC link, can call Hermes when needed

---

## eGPU Build (F1 25/26, Christmas 2026 target)
- Constraint: Dell 7440 NO free M.2 M-key -> OCuLink impossible, Thunderbolt only
- Plan: OwlTree TB3 dock $78.38 + used HP RTX 3060 12GB $379 + EVGA 500W1 $29.99 = ~$487 (< $500 cap)
- Bottleneck: TB4 PCIe 3.0 x4 ~32Gbps, 15-25% loss
- RAM: DDR5 32GB $450 vs DDR4 64GB $497 (capacity > speed for AI)
- Status: NOT ORDERED — user: "on my list for Christmas"

---

## Jarvis Home Hub Build
- Tower: HP ProDesk 600 G6 Tower (i5-10400/32GB/512GB) ~$530 (System Liquidation 7% off)
- GPU: Used RTX 3080 10GB ~$380
- PSU: Corsair RM750e ~$110
- SSD: Samsung 990 Pro 2TB ~$390
- NIC: Intel X550-T2 10GbE ~$220
- Total: ~$1,240
- REJECTED: ProDesk 400 G7 SFF (low-profile PCIe, 210W PSU, 2 RAM slots)
- Status: No order confirmed. Nov 2026: no BF doorbusters, Pre-BF codes ARE the sale.

---

## Learning Plan
- Terminal + Database from scratch
- Phase 1: contacts.txt (4 entries) done
- Phase 2: Python CLI contact book (add/list/delete/search via sys.argv, contacts.json in data/) done
- Trigger: "I've got X minutes" / "I got x mins teach me"
- Training files: C:/Users/arbau/lessons/training/

---

## How to Resume Work (for any AI)

1. Read this file -> full context
2. Read project MOCs in 01 Projects/ -> run commands, test commands, architecture, open items
3. Read STATE.md for each active project (linked in MOCs) -> detailed runtime state
4. Check Kanban -> Projects Kanban.kanban for visual status
5. Open daily note -> Ctrl+Shift+N -> see today's focus, metrics, Hermes interactions
6. Run Hermes -> hermes --cli or Desktop Agent Manager.lnk
7. Verify before reporting — never state done without observing

---

## Keys & Secrets (NOT in vault — managed externally)
- Hermes API key (in config.yaml)
- TokenHarbor API key (Hermes config)
- OpenRouter API key (Hermes config)
- Together AI API key (Trading System)
- Polygon.io / IBKR / Alpaca keys (Trading System deployment)
- Firebase/Google service account (Phone JARVIS)
- Fire TV pairing token (f1.com/pair for ER401)

---

*This note is the portable brain. Keep it current. Any AI with this vault = full context.*