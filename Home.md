# KissAssist Lua

**KissAssist Lua** is a full-featured combat, support, and automation script for [MacroQuest](https://github.com/macroquest/macroquest) on EverQuest. It is a ground-up Lua port of the classic `kissassist.mac`, run through the MQ2Lua plugin.

One script drives every class and role: tanks taunt and hold, DPS assists and burns, healers triage the group, casters mez and charm, pullers chain-pull a camp, pets are summoned/buffed/managed, and loot is handled automatically — all configured per-character through a simple INI file and an in-game UI.

> **New here?** Jump to **[[Installation]]** → **[[Quick Start]]**.

---

## Feature highlights

- **Role-based automation** — one config, eleven roles (tank, assist, puller, healer support, pet tank, hunter, and more). See **[[Roles]]**.
- **Smart combat** — assist-at thresholds, target switching, melee positioning, auto-fire, and a configurable DPS rotation. See **[[Combat and DPS]]**.
- **Healing & cures** — group/extended-target healing tiers, cure rotations, auto-rez, and corpse recovery. See **[[Healing and Cures]]**.
- **Buffs** — self/group/pet/merc buffs, rebuffing, MGB, buff-begging across the group. See **[[Buffs]]**.
- **Pulling & camp** — chain pulling, pull arcs, ranking, waypoints, and camp/return logic. See **[[Pulling and Camp]]**.
- **Pet management** — summon, buff, toys, suspend, taunt control. See **[[Pet]]**.
- **Bard support** — driven by MQ2Medley for melee/burn/OOC song sets. See **[[Bard]]**.
- **Crowd control** — mez and charm rotations with immune lists. See **[[Crowd Control]]**.
- **Debuffing** — its own debuff rotation separate from DPS. See **[[Debuffing]]**.
- **Conditions engine** — gate any spell/ability on a live MQ TLO expression. See **[[Conditions]]**.
- **AFK safety tools** — GM/stranger detection and death handling. See **[[AFK Tools]]**.
- **In-game UI** — an ImGui control panel for nearly every setting. See **[[User Interface]]**.

---

## How configuration works

Each character has its own config. On first run, KissAssist reads your existing `KissAssist_<Character>.ini`, converts it to a fast Lua data file, and uses that going forward. You can edit settings live in the in-game UI or by hand.

- Concept & file locations: **[[Configuration]]**
- Every section and key: **[[Configuration Reference]]**
- The `Spell|Threshold|Target|Condition` slot syntax: **[[Slot Entry Formats]]**

---

## Quick links

| I want to… | Page |
|---|---|
| Get it installed | **[[Installation]]** |
| Start a character fast | **[[Quick Start]]** |
| Understand roles | **[[Roles]]** |
| See startup options | **[[Command-Line Arguments]]** |
| Look up a setting | **[[Configuration Reference]]** |
| Look up a command | **[[Slash Commands]]** |
| Fix a problem | **[[Troubleshooting]]** · **[[FAQ]]** |

---

*KissAssist Lua is a port/derivative of the community KissAssist macro. See the repository `LICENSE` for terms.*
