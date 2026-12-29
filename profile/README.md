<h1>Remnant Menu Cheatz — tabs, config and setup</h1>

[![Download Remnant Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Godroll checks, stat comparison and enemy layers — read it before you sell it.**

A menu for Remnant built around the drop: godroll checking against your own build, stat comparison on pickup, and the usual combat and vision tabs for the shooting half.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 🎯 Aim | FOV, smoothing, hitbox priority, visibility | 8 |
| 👁️ Vision | Boxes, skeletons, distance, loot markers | 8 |
| 🎒 Loot & rolls | menu with loot and combat layers specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Sensitivity multiplier independent of the in-game value
- Ignore downed or already-engaged targets toggle
- Smoothing curve expressed in milliseconds of travel time
- Close-range deadzone so adjacent targets do not pull the crosshair
- Hold or toggle activation, bound to a side mouse button
- Hitbox priority — head, chest, nearest visible part
- Maximum engagement distance in metres with a slider
- Aimbot tab with an adjustable FOV radius in pixels

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Item rarity colours you define yourself
- Skeleton distance scaling for long-range readability
- Skeleton rendering with joint points
- Draw distance slider instead of one fixed range
- Streamproof rendering so the overlay stays out of captures
- Last-known-position ghosts that fade after a few seconds
- Per-element toggles — every marker is its own switch
- Box thickness, fill opacity and distance fade controls

</details>

<details>
<summary><b>🎒 Loot & rolls</b> — 8 options</summary>

- Build loadout slots
- Duplicate detection across characters
- Godroll check against a saved build profile
- Inventory value estimate per slot
- Talent and mod compatibility warnings
- Local price or tier snapshot
- Perk combination highlighting
- Stat comparison against the currently equipped item

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Multi-profile slots for different playstyles
- Log rotation so long sessions stay readable
- Log viewer with severity filtering
- Plain-text config files you can diff and back up
- Clean exit with no background process left behind
- Hotkey editor with conflict detection
- Tabs with a search box across every module
- Applied-module log so you can see what was on at the time

</details>

## How it works

Looter shooters drown you in near-identical drops. The difference between a good roll and a great one is two numbers in a tooltip, and the decision happens in three seconds under a timer. The menu surfaces the comparison instead of asking you to memorise the godroll table.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Remnant and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Remnant and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
remnant-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

remnant menu cheatz, remnant menu cheats, remnant cheat menu, remnant mod menu, remnant menu, remnant cheats, remnant hacks, remnant cheat panel, remnant cheat download, remnant menu download 2026, remnant cheats 2026, remnant esp, remnant esp download, remnant aimbot, remnant aimbot download, remnant wallhack

remnant wallhack download, remnant godroll checker, remnant godroll checker download, remnant loot esp, remnant loot esp download, remnant stat comparison, remnant stat comparison download, remnant radar, remnant radar download, remnant no recoil, remnant no recoil download, remnant mod menu download, remnant cheat panel download, remnant external menu, remnant external menu download, remnant item filter

remnant item filter download, remnant build helper, remnant build helper download, remnant cheat features, remnant menu tabs, remnant cheat overlay, remnant external overlay, remnant cheat config, remnant cheat profile, remnant menu settings, remnant cheat guide, remnant cheat setup, remnant cheat tutorial, remnant cheat not working, remnant cheat update, remnant cheat reddit

remnant cheat github, remnant cheat working, remnant menu cheatz download, remnant best cheats, remnant cheat pc, remnant cheat windows 10, remnant cheat windows 11, remnant cheat system requirements

[![Download Remnant Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
