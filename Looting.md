# Looting

KissAssist loots nearby corpses automatically between fights.

## Settings

Loot behavior is controlled from `[General]`:

| Key | Default | Meaning |
|---|---|---|
| `LootOn` | `1` | Enable/disable looting. |
| `CorpseRadius` | `100` | How far to look for lootable corpses. |
| `SpamLootInfo` | `1` | Print loot activity to chat. |

Looting runs only **out of combat**, so it never interrupts a fight.

## What it loots

Loot rules (what to keep, sell, skip, or destroy) are driven by your loot configuration. Item rules are stored in `Loot.ini` (kept as `.ini`, not migrated — see **[[Configuration]]**).

## Related

- **[[Configuration]]** · **[[Configuration Reference]]**
