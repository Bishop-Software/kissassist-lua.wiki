# Conditions

Conditions let you gate any spell, ability, or item on **live game state** using a MacroQuest TLO expression. This is what makes rotations smart — "only cast if the buff is missing", "only nuke if I have mana", "only debuff if the mob isn't already slowed".

## Defining conditions

Conditions are saved in your character's config pickle (`KissAssist_<Name>_<Class>.lua`) under the **`KConditions`** table. The expressions live in an indexed `Cond` array — slot N is `Cond[N]`:

```lua
['KConditions'] = {
    ['ConOn']    = '1',
    ['CondSize'] = '5',
    ['Cond']     = {
        [1] = '${Me.PctMana} > 30',
        [2] = '!${Target.Slowed}',
        [3] = '${Me.Buff[Shield of the Pious].ID}==NULL',
    },
},
```

- `ConOn` — master toggle (`'1'`/`'0'`); when off, every condition evaluates as true.
- `CondSize` — how many condition slots exist.
- `Cond` — the array of expressions, indexed `[1]`, `[2]`, …; each is a standard MQ data expression that evaluates to true/false.

All values are stored as strings (note the quoted `'1'`/`'5'`). The pickle is normally written for you by the UI — edit conditions on the **Config → Conditions** tab rather than by hand.

## Referencing a condition

Append `|condN` to any list entry (DPS, Burn, Aggro, Debuff, Heals, Buffs). The entry only fires when the condition is true:

```
; Nuke only when above 30% mana (Cond1)
Ancient: Spear of Disease|90||cond1

; [Debuff] entry: slow only if the mob isn't already slowed (Cond2)
Turgur's Virulent Swarm|100||cond2
```

The reference is **case-insensitive** and the number is **unpadded** (`|cond1`, `|cond10`, `|cond100`). Older configs that used zero-padded references (`|cond001`) still load — both forms are accepted — but newly saved entries are written unpadded.

See **[[Slot Entry Formats]]** for where the condition field sits in each list type. A `[StartupCommands]` line can end in `|condN` too: it then only runs at startup if the condition is true (see **[[Configuration Reference]]**).

## Composing conditions

A condition can reference another condition slot with `${Cond[N]}` (where `N` is the array index), so you can build a complex check out of smaller ones:

```lua
['Cond'] = {
    [1]  = '${Me.PctMana} > 30',
    [2] = '!${Target.Slowed}',
    [3] = '${Cond[1]} && ${Cond[2]}',
},
```

`${Cond[N]}` is a KissAssist construct (not a real MQ TLO); it is resolved to the referenced slot's true/false value before the rest of the expression is parsed.

## KissAssist variables

As in the `.mac`, a condition can read these KissAssist variables. They aren't MQ TLOs, so they're filled in from the assistant's live state before the expression is parsed. Names ignore case.

| Variable | Value |
|---|---|
| `${BurnOn}` | `1` while burns are enabled (`/kactl set BurnOn on`), `0` after `/kactl set BurnOn off` |
| `${BurnActive}` | `1` while a burn is running |
| `${CombatStart}` | `1` once combat has started |
| `${DPSPaused}` | `1` while DPS is paused |
| `${IAmMA}` | `1` if this character is the main assist |
| `${MyTargetID}` | Spawn ID of the current combat target (`0` if none) |
| `${AggroTargetID}` | Spawn ID of the mob on you (`0` if none) |
| `${Role}` | Current role, e.g. `tank`, `pullertank` |
| `${MainAssist}` | Main assist's name |

String members work on any of them: `.Equal[x]`, `.NotEqual[x]` (both ignore case), `.Find[x]` (position or `NULL`) and `.Length`. Examples:

```
${BurnOn} > 0                                   ; "always burn" entries, toggled with /burn on|off
${Target.PctHPs} > 85 && ${Role.NotEqual[pullertank]}
```

## Editing conditions in the UI

Open **Config → Conditions**. The tab has a **Conditions On** toggle (the `ConOn` setting) and a row per slot:

| Column | Purpose |
|---|---|
| **Expression** | The expression text. Edits are saved as you type. |
| **Label** | The slot name (`Cond1`, `Cond2`, …) — the number you reference in list entries (e.g. `cond1`). |
| **`[-]`** | Clear the slot. On the last slot it also removes the slot (`CondSize` drops by one); on any other slot it just empties it, so the numbers of the slots after it don't change. |

Use **`[+ Add]`** at the bottom to create another slot. The same `Cond1`, `Cond2`, … labels appear in the condition dropdown on the list tabs (DPS, Burn, Aggro, Debuff, Heals, Buffs, Bard), so you pick a condition by name rather than typing the reference.

There's no full-expression tester in the UI; check the pieces in game as described under **Tips**.

## How expressions are evaluated

1. `${Cond[N]}` references and **KissAssist variables** are filled in first.
2. The rest goes through MacroQuest's parser, which expands TLOs (`${Me.PctMana}` → `85`).
3. The result is evaluated as a true/false expression: comparisons (`<`, `>=`, `==`, `!=`), `&&`, `||`, `!`, and parentheses — including a negated group such as `!(${Me.Combat} && ${Me.Moving})`. `NULL` counts as `0`.

If an expression can't be evaluated (usually a typo or a missing `${`), it is treated as **false** and KissAssist prints `Condition could not be evaluated, treating as false: …` once, showing the expression and what it parsed to.

## Tips

- Check one TLO at a time with KissAssist's `/kactl parse` — give it the TLO without `${}`, e.g. `/kactl parse Me.PctMana` or `/kactl parse Target.Slowed` — or several with MQ's `/echo ${Me.PctMana} ${Target.Slowed}`. A `NULL` usually means a member name is wrong. Neither evaluates comparisons, `${Cond[N]}` or KissAssist variables; those only resolve when KissAssist evaluates the condition.
- Watch chat for the `Condition could not be evaluated` warning after editing a condition.
- Keep conditions cheap; they're checked frequently during combat.

## Related

- **[[Slot Entry Formats]]** · **[[Configuration Reference]]** · **[[User Interface]]** · **[[Slash Commands]]** (`/kactl parse`)
