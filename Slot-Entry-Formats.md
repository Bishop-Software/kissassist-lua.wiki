# Slot Entry Formats

Spell, ability, and item entries in your config lists (DPS, Burn, Aggro, Debuff, Heals, Buffs) use a **pipe-delimited** format. This page is the syntax reference; see **[[Configuration Reference]]** for which list lives in which section.

The first field is always the thing to cast/use (a spell name, AA, disc, or item). Following fields are optional modifiers separated by `|`.

## DPS / Aggro / Debuff

```
SpellName|HPThresh|TargetType|DAMod=±N|condN
```

| Field | Meaning |
|---|---|
| `SpellName` | Spell, AA, disc, or item to use. |
| `HPThresh` | Cast only when the target is at/below this HP%. Must be **1 or more**: an entry with `0` or no value is skipped, as in the `.mac`. Debuffs belong in `[Debuff]`; older configs that marked debuffs in `[DPS]` with HPThresh ≥ 101 have those entries moved to `[Debuff]` automatically on first load. |
| `TargetType` | Who to target: empty = the mob; `me`, `feign`, `ma`, `maonce`, `group1`–`group5`. |
| `DAMod=±N` | Adjust the effective distance/aggro modifier by N. |
| `condN` | Only fire if condition `N` from `[KConditions]` is true (e.g. `cond1`, `cond12`). See **[[Conditions]]**. |

**Special tags** (skipped by the normal DPS loop, handled elsewhere). Tags are case-insensitive, so `|Weave` and `|weave` are the same:

- `|weave` — fired while your spells are on the global cooldown, so clickies and discs go off between spell casts. Only AAs, items and discs are woven (not gem spells); the HP% and `condN` fields still apply. Example: `Unified Phoenix Feather|93|weave|cond4`.
- `|mash` — mash repeatedly when ready.
- `|ambush` — fired once before the first swing of a fight (an opener). An ambush entry can be an item, AA, disc, skill, or `command:<cmd>` to run a command, e.g. `command:/pet attack|99|ambush`.

## Burn

Burn entries use their own, shorter layout (same as the original `.mac`) — there is no HP threshold or DAMod:

```
SpellName|Target|condN
```

| Field | Meaning |
|---|---|
| `SpellName` | Spell, AA, disc, or item to fire during a burn. |
| `Target` | `Mob` (default), `Me`, `MA`, or `Pet`. |
| `condN` | Optional — only fire if condition `N` is true. See **[[Conditions]]**. |

The **Combat → Burn** tab edits these with Spell / Target / Cond columns. Entries saved by older builds in the DPS layout (`SpellName|HP%|Target`) are still read correctly.

## Heals

```
SpellName|HP%|TargetTag|condN
```

| Field | Meaning |
|---|---|
| `SpellName` | Heal spell/AA/item. |
| `HP%` | Cast when the heal target is at/below this HP%. |
| `TargetTag` | Optional. Limits who the heal is used on (see below). |
| `condN` | Gate on a `[KConditions]` expression. |

**Target tags** (same as the `.mac`):

| Tag | Used on |
|---|---|
| *(none)* | Anyone being healed |
| `MA` / `!MA` | Only the main assist / anyone except the main assist |
| `Me` / `!Me` | Only yourself / anyone except yourself |
| `Pet` | Only pets. Your own pet is healed with it whenever `PetOn` is on, by any class. Group members' pets only when `HealGroupPetsOn` is on. |
| `Class\|WAR,PAL` / `!Class\|WAR,PAL` | Only / never these classes (comma-separated, 4th field) |
| `Tap` | Life taps. Cast on the mob you're fighting when **your own** HP is at or below the entry's HP%; never used to heal anyone else. |
| `Mob` | Nuke-heals. Not used yet: entries with this tag are skipped. |

Heals are also skipped when the target is out of the spell's range, and group-only lines (Group v1 spells, Divine Arbitration, Aegis of Superior Divinity, Harmony of the Soul, druid/shaman Intervention and Survival) are only used on group members.

## Buffs

```
SpellName|TargetTag|condN
```

Target tags:

| Tag | Target |
|---|---|
| `\|me` | Self |
| `\|pet` | Your pet |
| `\|ma` | The main assist |
| `\|Mount` | Mount buff |
| `\|Mana\|<pct>` | Self, when your mana is at or below `<pct>` (e.g. `Unified Phoenix Feather\|Mana\|80`) |
| `\|End\|<pct>` | Self, when your endurance is at or below `<pct>` and the disc/AA is ready |
| `\|Dual\|<buff>\|Mana\|<pct>` | Like `\|Mana`, but skipped while `<buff>` is on you (e.g. `Unified Phoenix Feather\|Dual\|Grace of Unity\|Mana\|80`). Not in the `.mac`. |
| `\|Dual\|<buff>\|End\|<pct>` | Like `\|End`, but skipped while `<buff>` is on you. Not in the `.mac`. |
| `\|summon` | Summoned item/buff |
| `\|mgb` | Cast with Mass Group Buff |
| `\|dualmgb` | Double MGB |
| `\|command:X` | Run command `X` as the "buff" |
| `\|condN` | Gate on a `[KConditions]` expression |

## Examples

```
; Fire a nuke only below 90% target HP, on the mob
Ancient: Spear of Disease|90

; [Debuff] entry: cast on the MA's target once
Malosenia|101|maonce

; AA on self when condition 5 is true (100 = any target HP; 0 would skip the entry)
Fundament: Third Spire of Enchantment|100|me|cond5

; Burn: self-buff spire, then a mob-targeted AA gated on condition 2
Fundament: Third Spire of Enchantment|Me
Glyph of Destruction|Mob|cond2

; Group heal at 70%
Word of Restoration|70|group

; MGB haste buff on the group
Speed of the Brood|mgb
```

## Related

- **[[Configuration Reference]]** — which section each list belongs to.
- **[[Conditions]]** — writing the `condN` expressions.
