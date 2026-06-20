# Debuffing

KissAssist runs debuffs from a dedicated **`[Debuff]`** section, separate from the DPS rotation, so slows, malos, tashes, and other debuffs are applied reliably without competing with damage spells.

## Configuration

Add debuff entries to `[Debuff]` using the **[[Slot Entry Formats]]** pipe syntax:

```
SpellName|HPThresh|TargetType|condNNN
```

Typical debuffs target the mob and fire early in the fight (high HP threshold). Examples:

```
Malosenia|101|maonce
Turgur's Virulent Swarm|101
```

## Relationship to the DPS list

Historically, `[DPS]` entries with an HP threshold **≥ 101** were treated as debuffs. That still works, but the dedicated `[Debuff]` section is the preferred place — it keeps debuffs organized and out of the damage rotation. See **[[Combat and DPS]]**.

## Conditions

Gate a debuff on live state (e.g. "only if the mob isn't already slowed") with `|condNNN` — see **[[Conditions]]**.

## Related

- **[[Combat and DPS]]** · **[[Slot Entry Formats]]** · **[[Configuration Reference]]**
