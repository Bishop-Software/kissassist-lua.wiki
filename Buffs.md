# Buffs

Self, group, pet, and merc buffing, with rebuffing and group buff-begging.

## Configuration

`[Buffs]` controls the buff system:

- **`BuffsOn`** — `0` off, `1` on, `2` on and also buff group members' pets (Spells tab: **Buffs On**, and **Buff Group Pets** under it).
- **`RebuffOn`** — recast buffs that have worn off.
- **`CheckBuffsTimer`** — how often to re-check buffs.

Buff entries use the **[[Slot Entry Formats]]** buff syntax: `SpellName|TargetTag|condN`.

## Target tags

| Tag | Buffs |
|---|---|
| `\|me` | Self |
| `\|pet` | Your pet |
| `\|ma` | The main assist |
| `\|Mana\|<pct>` | Self, when your mana is at or below `<pct>` (e.g. `Unified Phoenix Feather\|Mana\|80`) |
| `\|End\|<pct>` | Self, when your endurance is at or below `<pct>` and the disc/AA is ready. A `tank` or `pullertank` also checks these between fights, without waiting for the full buff pass. |
| `\|Dual\|<buff>\|Mana\|<pct>` | Like `\|Mana`, but skipped while `<buff>` is on you (e.g. `Unified Phoenix Feather\|Dual\|Grace of Unity\|Mana\|80`). Not in the `.mac`. |
| `\|Dual\|<buff>\|End\|<pct>` | Like `\|End`, but skipped while `<buff>` is on you. Not in the `.mac`. |
| `\|Dual\|<buff>` | Cast the item, AA or spell, and check for `<buff>`. If either is a group buff (Group v1/v2), one click covers everyone in range: it's cast once when someone is missing `<buff>`, then the whole group waits out the duration (e.g. `Rapier of Somber Notes\|Dual\|Symphony of Battle`). The `.mac` clicks once per member. Add `\|me` to check only yourself. |
| `\|Mount` | Mount buff |
| `\|summon` | Summoned item/component |
| `\|mgb` | Cast with Mass Group Buff |
| `\|dualmgb` | Double MGB |
| `\|command:X` | Run command `X` in place of a buff |

## Group members' pets

With `BuffsOn=2`, after a group member gets a group buff (or is checked for it), their pet is checked too, and gets the buff if it doesn't have it, it isn't blocked on the pet, and it stacks. Pets of clerics, paladins, wizards, bards, berserkers, monks, rogues, rangers and warriors are skipped, as in the `.mac`.

- **Your own pet** is checked directly.
- **Owners running KissAssist Lua** are asked over the Lua actor messages; no plugin needed.
- **Owners running the `.mac`** are asked over DanNet, which needs `DanNetOn=1` and MQ2DanNet on both characters.

Pets have no buff timer of their own: they're checked whenever their owner's buff is.

## Buff-begging across the group

KissAssist can request buffs from other group members who provide them, and respond to others' requests — so a group buffs itself up without manual coordination. Force an immediate pass with `/kactl buff now`. It also recasts group buffs that are already on you, for members who are missing them, as the `.mac`'s `/buffgroup` does. If the pass can't run (buffs off, a mob on XTarget, casting, invisible, moving), it says why.

## Cross-character buff state

KissAssist Lua characters share their buffs, debuffs (for cures) and beg requests over Lua actors, so they work across PCs and need no extra plugin. `KissAssist_Buffs.ini` (kept as `.ini`, not migrated — see **[[Configuration]]**) is still written for `kissassist.mac` characters on the same PC, and beg requests also go to `.mac` characters over DanNet with `DanNetOn=1` (see **[[Configuration Reference]]**).

## Managing the "too-buff" list

The too-buff list holds the names of characters **outside your group** to also buff (up to 50), as in the `.mac`. It lasts for the session only and isn't saved.

```
/tbmanager add [id]      add the target (or the spawn with that ID)
/tbmanager remove [id]   remove the target (or that ID)
/tbmanager reset         drop names that are no longer in the zone
/tbmanager clear         empty the list
```

> The list doesn't buff anyone: in the `.mac` it is only read by a buff routine that is never called, so the command just maintains the list, as in the `.mac`.

## Related

- **[[Pet]]** for pet-specific buffs · **[[Slot Entry Formats]]** · **[[Conditions]]**
