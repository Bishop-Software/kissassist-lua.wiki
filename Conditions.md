# Conditions

Conditions let you gate any spell, ability, or item on **live game state** using a MacroQuest TLO expression. This is what makes rotations smart — "only cast if the buff is missing", "only nuke if I have mana", "only debuff if the mob isn't already slowed".

## Defining conditions

Conditions live in the **`[KConditions]`** section as named expressions:

```
[KConditions]
Cond1=${Me.PctMana} > 30
Cond2=!${Target.Slowed}
Cond3=${Me.Buff[Shield of the Pious].ID}==NULL
```

Each `CondN` is a standard MQ data expression that evaluates to true/false.

## Referencing a condition

Append `|condN` to any list entry (DPS, Burn, Aggro, Debuff, Heals, Buffs). The entry only fires when the condition is true:

```
; Nuke only when above 30% mana (Cond1)
Ancient: Spear of Disease|90||cond1

; Slow only if the mob isn't already slowed (Cond2)
Turgur's Virulent Swarm|101||cond2
```

See **[[Slot Entry Formats]]** for where the condition field sits in each list type.

## Building conditions in the UI

The **Spells → Conditions** tab provides a condition builder with 16 slots and a **Conditions On** toggle, so you can compose expressions without editing the config by hand. See **[[User Interface]]**.

## Tips

- Test an expression first with `/parse <expression>` — it prints the evaluated result.
- Keep conditions cheap; they're checked frequently during combat.

## Related

- **[[Slot Entry Formats]]** · **[[Configuration Reference]]** · **[[Slash Commands]]** (`/parse`)
