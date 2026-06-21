# User Interface

KissAssist Lua includes an in-game ImGui control panel for almost every setting, so you rarely need to edit config by hand.

## Opening and closing

| Command | Action |
|---|---|
| `/kaui` | Toggle the window on/off. |
| `/kaui mini` | Toggle between full and compact (mini) mode. |
| `/kasettings` | Open the settings UI. |

The window (**"KissAssist Lua"**) opens automatically at startup. It's dockable; click the **X** in the title bar to hide it. The `[-]` / `[+]` button in the corner toggles full vs. mini mode.

## Status panel

Always shown at the top:

- Combat state — **DEAD / FIGHTING / RESTING / IDLE** (color-coded).
- Experience and AA progress.
- Mana / Endurance percentages.
- Group member health.
- Charmed pet name (if any).

## Tabs

| Tab | Sub-tabs | Highlights |
|---|---|---|
| **Combat** | Melee · Target · Aggro · Debuff · DPS · Burn · AE · CC | All combat rotations and toggles; spell/ability list editors with add/remove. |
| **Healing** | Heals · Cures | Heals-on/Cures-on toggles and editable lists. |
| **Spells** | Spells · Conditions | Gem options (Check Stuck Gem, Casting Interrupt), **Write Current Gems** / **Mem Spells** buttons, and the condition builder (16 slots). |
| **Support** | Pet · Merc · Bard* | Pet toggles (buffs, shrink, toys, suspend, hold, taunt-off) and lists; merc settings; bard medley sets. |
| **Config** | Settings · Camps | General settings and camp management. |

\* The **Bard** sub-tab appears only for the Bard class.

## Common controls

- **Combat → Melee:** Melee, Auto-Acquire Targets, Manual Target Swapping, Use MQ2Melee, AutoFire, LOS Check, Auto Hide (Rogue).
- **Spells → Spells:** Write Current Gems, Mem Spells.
- **Support → Bard:** Melee / Burn / OOC medley buttons, per-set editable song lists, Start/Stop.
- **Camp buttons:** Camp Here, Camp Off, Chase Me, Stay Here.
- **Burn Now** button — trigger the burn sequence.
- **Numeric fields:** Camp Radius (1–1000), Med Start % (1–100), Med Stop % (1–100).

The UI stays in sync with the `/ka*` chat commands — toggling in the panel runs the same underlying command, so either interface works.

## Related

- **[[Slash Commands]]** — the command equivalents.
- **[[Configuration Reference]]** — what each setting means.
