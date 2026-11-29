# Quick Start

This gets one character up and assisting. For multi-box groups, repeat per character with the appropriate **[[role|Roles]]**.

## 1. Pick a role

The most common starting point is **assist** (attack what the main assist attacks). Tanks use **tank**, healers typically run **assist** or **manual** with heals enabled. See **[[Roles]]** for the full list.

## 2. Start the script

Pass your role and main assist on the command line:

```
/lua run kissassist-lua assist ma Tankname assistat 90
```

- `assist` — this character's role.
- `ma Tankname` — the character whose target everyone assists.
- `assistat 90` — begin attacking once the MA's target drops to 90% HP.

Shorthand also works — a bare name is treated as the MA, a bare number 1–100 as assist-at:

```
/lua run kissassist-lua assist Tankname 90
```

A **tank** is its own main assist, so it doesn't need `ma`:

```
/lua run kissassist-lua tank
```

See **[[Command-Line Arguments]]** for every option.

## 3. Set your camp

Move to where you want the group to fight and click **Camp Here** in the status row, or run:

```
/kactl mode camp here group
```

Until a camp is set, a puller doesn't pull and the status panel shows **No Camp Set**. Characters return to camp after combat and pullers pull back to this spot. Use `/kactl mode manual` to stop returning to camp on one character (`/kactl mode camp resume` goes back to it), or `/kactl mode manual clear group` to break camp for the whole group. The status row's camp buttons do the same.

## 4. Confirm settings

```
/kisscheck
```

This prints the current role, main assist, assist-at, heals/DPS/pet status, and camp. Open the in-game control panel with:

```
/kactl ui on
```

## 5. Tune your spell/ability lists

Combat rotations, heals, buffs, and pulls are driven by your per-character config. You can edit them live in the **[[User Interface]]** or by hand — see **[[Configuration]]** and the **[[Slot Entry Formats]]** that describe the `Spell|Threshold|Target|Condition` syntax.

## Common first commands

| Command | Does |
|---|---|
| `/kactl mode camp here group` | Set camp at your current spot |
| `/kactl burn` | Burn now (use all cooldowns) |
| `/kactl backoff on\|off` | Back off (`on`) / resume (`off`) |
| `/peton on` `/peton off` | Enable/disable pet handling |
| `/kactl mode chase me others` | Tell the rest of the group to follow you |
| `/kactl ui toggle` | Open/close the control panel |
| `/kactl stop` | Stop the script |

Full list: **[[Slash Commands]]**.
