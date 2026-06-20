# Combat and DPS

How KissAssist engages, picks targets, and runs its damage rotation.

## Engaging

- In **assist** roles, KissAssist watches the **main assist's** target and engages once it drops to your **assist-at** HP% (`assistat`, default 95; `[Melee] AssistAt`).
- In **tank** roles, the character is its own MA — it acquires and taunts mobs directly.
- **manual** role never auto-acquires; you pick the target and KissAssist runs its rotation on it.

Set the MA at startup (`ma <name>`) or live with `/switchma`. See **[[Roles]]** and **[[Command-Line Arguments]]**.

## Melee positioning

Controlled by `[Melee]`:

- **`MeleeOn`** — whether to melee at all.
- **`FaceMobOn`** — keep facing the target.
- **`StickHow`** — how MQ2MoveUtils sticks to the mob (front/behind/etc.).
- **`AutoFireOn`** — ranged auto-fire (also `/autofireon`).
- **`TargetSwitchingOn`** — allow switching assist targets mid-fight.

## DPS rotation

Your `[DPS]` list drives spells/AAs/discs/items. Each entry uses the **[[Slot Entry Formats]]** pipe syntax (`SpellName|HPThresh|TargetType|...`). KissAssist walks the list each combat pass and fires the first ready, in-condition entry that matches the target's HP threshold.

- Entries with HP threshold **≥ 101** act as debuffs (legacy); prefer the dedicated `[Debuff]` section — see **[[Debuffing]]**.
- `|weave`, `|mash`, `|ambush` entries are handled outside the normal loop.
- Entries can be gated on live game state with `|condNNN` — see **[[Conditions]]**.

## Aggro / taunting

`[Aggro]` holds a taunt rotation used by tank roles (`AggroOn`). Use it for taunt AAs, splash taunts, and aggro-hold abilities.

## Target switching & control

| Command | Use |
|---|---|
| `/backoff` | Pause/resume DPS. |
| `/switchnow <id>` | Jump to a specific target. |
| `/kaswitchtarget [id]` | Switch (or clear) the combat target. |
| `/katargetmode` | Toggle manual-target mode. |
| `/kisscast <spell> [id]` | One-off cast on demand. |

## Burn

See **[[Burn and Named Mobs|Combat and DPS#burn]]** below. `/burn` toggles burn mode; the `[Burn]` list runs your big cooldowns. `BurnAllNamed` (0/1/2) auto-burns on named mobs, and `UseTribute` toggles tribute during burns. The UI exposes a **Burn Now** button.

## Related

- **[[Slot Entry Formats]]** · **[[Debuffing]]** · **[[Conditions]]**
- **[[Healing and Cures]]** for the support side.
