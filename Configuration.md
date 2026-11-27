# Configuration

Every character has its own configuration. KissAssist Lua keeps the familiar `KissAssist_<Character>.ini` format but, on first run, converts it to a fast Lua data file that it uses from then on.

## How it works

1. **Resolve the file.** At startup KissAssist looks for `KissAssist_<YourCharacter>.ini` (or the file you pass with `ini <file>` — see **[[Command-Line Arguments]]**).
2. **Migrate once.** The first time it sees an `.ini`, it reads every section, writes the equivalent `.lua` config under the MacroQuest config directory, and renames the original to `.ini.bak`.
   - Migrated config lives in: `<MacroQuest config dir>/kissassist-lua/`
   - Your original is preserved as `KissAssist_<Character>.ini.bak`.
3. **Load.** On every subsequent run it loads the `.lua` config directly.

> **Two files stay as `.ini`** and are *not* migrated, because they're shared/written across characters at runtime:
> - `KissAssist_Buffs.ini` — cross-character buff state.
> - `KissAssist_Info.ini` — zone-scoped pull lists and named-mob watch lists.

## Editing your config

You have three options:

- **In-game UI** (easiest) — `/kactl ui on` opens a control panel for most settings, including combat, heals, buffs, pet, and spell lists. Changes apply live. See **[[User Interface]]**.
- **Edit the migrated `.lua` file** under `<MacroQuest config dir>/kissassist-lua/`.
- **Edit the original `.ini`** — delete/rename the migrated `.lua` (or restore the `.ini.bak`) to force a fresh migration on next start.

Use `/kactl ini write` to save current runtime state back to the config file.

## What's configurable

Settings are grouped into sections such as `[General]`, `[Melee]`, `[DPS]`, `[Heals]`, `[Buffs]`, `[Pet]`, `[Pull]`, and more. Each section is read by the matching feature.

- Full list of sections, keys, and types: **[[Configuration Reference]]**
- The `Spell|Threshold|Target|Condition` syntax used in DPS/Heal/Buff lists: **[[Slot Entry Formats]]**

## Spell sets and gems

KissAssist can memorize a spell loadout from your config:

- `/kactl spells mem [set]` — memorize the spells defined in your config into gem slots.
- `/kactl spells write` — save your currently memorized gems back to the config.

Misc-gem slots (configured under `[Spells]`) let KissAssist temporarily swap a gem for a situational spell and restore it afterward.

## Related

- **[[Configuration Reference]]** — every section and key.
- **[[Slot Entry Formats]]** — how to write spell/ability entries.
- **[[Conditions]]** — gating entries on live game state.
