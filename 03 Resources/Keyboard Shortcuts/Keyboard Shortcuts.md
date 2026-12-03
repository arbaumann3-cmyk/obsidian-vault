---
type: resource
tags: [resource, shortcuts, hotkeys, productivity, obsidian, chrome, terminal, hermes]
created: 2026-11-30
updated: 2026-11-30
---

# ⌨️ Keyboard Shortcuts

**Essential hotkeys** across Obsidian, Chrome, Terminal, and Hermes workflow.

## 📝 Obsidian (Desktop)
| Action | Shortcut |
|--------|----------|
| Quick Switcher (open note) | `Ctrl+O` |
| Command Palette | `Ctrl+P` |
| New Note | `Ctrl+N` |
| New Note (in folder) | `Ctrl+Shift+N` |
| Daily Note (today) | `Ctrl+Shift+N` (with Daily Notes plugin) |
| Search (vault) | `Ctrl+Shift+F` |
| Graph View | `Ctrl+G` |
| Backlink Pane | `Ctrl+Shift+]` |
| Outline Pane | `Ctrl+Shift+O` |
| Toggle Sidebar | `Ctrl+Shift+S` |
| Split Vertical | `Ctrl+\` |
| Split Horizontal | `Ctrl+Shift+\` |
| Close Pane | `Ctrl+W` |
| Next/Prev Tab | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| Rename File | `F2` |
| Delete File | `Delete` (with confirmation) |

## 🌐 Chrome (Hermes Extension)
| Action | Shortcut |
|--------|----------|
| New Tab | `Ctrl+T` |
| Close Tab | `Ctrl+W` |
| Reopen Closed Tab | `Ctrl+Shift+T` |
| Switch Tab | `Ctrl+1-8` / `Ctrl+9` (last) |
| DevTools | `F12` |
| Inspect Element | `Ctrl+Shift+C` |
| Console | `Ctrl+Shift+J` |
| Find in Page | `Ctrl+F` |
| Address Bar | `Ctrl+L` / `Alt+D` |
| Reload | `F5` / `Ctrl+R` |
| Hard Reload | `Ctrl+Shift+R` |

## 🖥 Terminal (MSYS/bash in Hermes)
| Action | Shortcut |
|--------|----------|
| Clear Screen | `Ctrl+L` |
| Interrupt Command | `Ctrl+C` |
| EOF / Exit | `Ctrl+D` |
| Suspend | `Ctrl+Z` |
| Search History | `Ctrl+R` |
| Start of Line | `Ctrl+A` |
| End of Line | `Ctrl+E` |
| Delete Word Back | `Ctrl+W` |
| Delete to End | `Ctrl+K` |
| Previous Command | `↑` |
| Next Command | `↓` |

## 🤖 Hermes Desktop App
| Action | Shortcut |
|--------|----------|
| New Chat | `Ctrl+N` |
| Focus Input | `Ctrl+Shift+I` |
| Toggle Sidebar | `Ctrl+B` |
| Settings | `Ctrl+,.` |
| Model Selector | `Ctrl+M` |
| Delegation Config | `Ctrl+D` |

## 🎮 Gaming (F1 25 / TrackMania)
| Action | Key |
|--------|-----|
| Accelerate | Right Trigger / `W` |
| Brake | Left Trigger / `S` |
| Steer | Left Stick / `A` `D` |
| Shift Up | `X` / `Space` |
| Shift Down | `B` / `Ctrl` |
| DRS | `Y` / `E` |
| Overtake | `RB` / `Shift` |
| MFD Navigation | D-Pad / Arrow Keys |

## 📱 Phone (ADB / scrcpy)
| Action | Command |
|--------|---------|
| Screenshot | `adb shell screencap -p /sdcard/screen.png` |
| Screen Record | `adb shell screenrecord /sdcard/rec.mp4` |
| Input Text | `adb shell input text "text"` |
| Tap | `adb shell input tap x y` |
| Swipe | `adb shell input swipe x1 y1 x2 y2 duration` |
| Key Event | `adb shell input keyevent KEYCODE` |

## 🔗 Quick Links
- [[03 Resources/Tools & Software/]] (tool configs)
- [[02 Areas/Learning & Skills/Learning & Skills]] (terminal practice)
- Hermes skill: `terminal-database-learning`

## 📅 Pro Tips
- **Obsidian**: Remap `Ctrl+Shift+N` to Daily Note via Hotkeys settings
- **Terminal**: `bind '"\C-f": "fg\n"'` for quick foreground
- **Hermes**: Use `Ctrl+M` to switch models mid-conversation