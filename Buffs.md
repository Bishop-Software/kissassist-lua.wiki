# Buffs

Self, group, pet, and merc buffing, with rebuffing and group buff-begging.

## Configuration

`[Buffs]` controls the buff system:

- **`BuffsOn`** — enable buffing.
- **`RebuffOn`** — recast buffs that have worn off.
- **`CheckBuffsTimer`** — how often to re-check buffs.

Buff entries use the **[[Slot Entry Formats]]** buff syntax: `SpellName|TargetTag|condN`.

## Target tags

| Tag | Buffs |
|---|---|
| `\|me` | Self |
| `\|pet` | Your pet |
| `\|ma` | The main assist |
| `\|mana` | Mana-using members |
| `\|Mount` | Mount buff |
| `\|summon` | Summoned item/component |
| `\|mgb` | Cast with Mass Group Buff |
| `\|dualmgb` | Double MGB |
| `\|command:X` | Run command `X` in place of a buff |

## Buff-begging across the group

KissAssist can request buffs from other group members who provide them, and respond to others' requests — so a group buffs itself up without manual coordination. Force an immediate pass with `/buffgroup`.

## Cross-character buff state

Buff state shared across characters is stored in `KissAssist_Buffs.ini` (kept as `.ini`, not migrated — see **[[Configuration]]**).

## Managing the "too-buff" list

The too-buff list holds the names of characters **outside your group** to also buff (up to 50), as in the `.mac`. It lasts for the session only and isn't saved.

```
/tbmanager add [id]      add the target (or the spawn with that ID)
/tbmanager remove [id]   remove the target (or that ID)
/tbmanager reset         drop names that are no longer in the zone
/tbmanager clear         empty the list
```

> Buffing the characters on this list isn't ported yet; the command only maintains the list for now.

## Related

- **[[Pet]]** for pet-specific buffs · **[[Slot Entry Formats]]** · **[[Conditions]]**
