---
type: project
status: active
tags: [project, hermes, agent-manager, multi-agent, terminal, mcp]
created: 2026-12-01
updated: 2026-12-03
repo: C:/Users/arbau/hermes-agents
state_file: C:/Users/arbau/Projects/Active/hermes-multi-agent-terminal/STATE.md
---

# 🤖 Hermes Multi-Agent Terminal

**Run many Hermes agents side by side** — each a full `hermes` (own config/skills/memory), unlimited agents, no fixed 4-pane cap.

## 📍 Quick Access
- **Front end**: Desktop shortcut **`Agent Manager.lnk`** → launches `agent-manager.vbs` → `agent-manager.cmd` → Windows Terminal (`wt.exe` via WindowsApps alias)
- **Agent Manager**: `C:/Users/arbau/AppData/Local/Programs/agent-manager/agent-manager.exe` (v0.50.0)
- **Build dir**: `C:/Users/arbau/hermes-agents/` (agent-manager.cmd, .vbs, test scripts, screenshots)
- **Config**: agent-manager MCP server registered in Hermes (`mcp_servers.agent-manager`, enabled)
- **State file**: `C:/Users/arbau/Projects/Active/hermes-multi-agent-terminal/STATE.md`
- **agent-manager state**: `C:\Users\arbau\AppData\Roaming\agent-manager\` (state.db + feed-messages.json + release-catalog.json)

## ✅ Verified Behaviour
- agent-manager launches native Hermes via **`hermes --cli`** (built-in Hermes profile); unlimited agents (list, not grid)
- In real PTY renders TUI correctly; spawned Hermes went `starting` → `working`, captured conversation id (`v` = revive same thread)
- **CAVEAT** (verified via state.db 2026-12-01): agent-manager's Hermes status detection tuned for Hermes 0.20.0 — **does NOT reliably advance on Hermes 0.23.5** — session row can stay `starting`, `last_status_at` never advances, queued launch prompt in `pending_inputs` may never be delivered. **Typing directly into the pane DOES work**. Upstream CLI-support fix needed.

## 🔄 Active Decision (2026-12-02)
- User briefly tried plain `hermes --cli` tabs (2026-12-02 07:2x)
- **Reversed at 07:51**: "okay, let me go back to agent manager"
- At 08:36: **"I'm going to use hermes through agent manager"**
- **agent-manager (Desktop shortcut) = active front end**; `hermes --cli` tabs = fallback
- Two requests NOT built: (a) see desktop app chats in agent-manager, (b) auto-delete "test" chats
  - (a) not possible — desktop app and `hermes --cli`/agent-manager use **separate conversation stores, no sync**. Bridge started then cancelled ("actually nvm"). Two "test" sessions still exist.

## ⌨️ agent-manager Quick Keys
- `space` = spawn new agent (type task, Enter)
- `tab` = cycle tool (pinned to Hermes)
- `enter` = focus that agent
- `A` = attach full-screen

## 🔧 Windows PowerShell Gotcha
- `$env:LOCALAPPDATA\Microsoft\WindowsApps\hermes.exe --cli` = parse error
- Fix: quote the path (`"$env:LOCALAPPDATA\Microsoft\WindowsApps\hermes.exe" --cli`) or use forward slashes
- Plain `hermes --cli` works after PATH fix (WindowsApps precedes old hermes shim)

## 🏗 Hermes Profiles on This Box
- default, code-dev, quick-tasks, research-analyst, trading-finance, writer
- (+ business-agent, universal-ceo, local)
- **Subagent routing**: configured through **model routes** (`delegation.backends.model_map.routes`), NOT profile routing (user preference 2026-11-30)

## 🔗 Links
- [[02 Areas/AI & Automation/AI & Automation]]
- State: `C:/Users/arbau/Projects/Active/hermes-multi-agent-terminal/STATE.md`
