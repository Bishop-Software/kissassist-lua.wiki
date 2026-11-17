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

; Slow only if the mob isn't already slowed (Cond2)
Turgur's Virulent Swarm|101||cond2
```

The reference is **case-insensitive** and the number is **unpadded** (`|cond1`, `|cond10`, `|cond100`). Older configs that used zero-padded references (`|cond001`) still load — both forms are accepted — but newly saved entries are written unpadded.

See **[[Slot Entry Formats]]** for where the condition field sits in each list type.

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
| `${BurnOn}` | `1` while burns are enabled (`/burn on`), `0` after `/burn off` |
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

## Building conditions in the UI

Open **Config → Conditions**. The tab has a **Conditions On** toggle and a row per slot:

| Column | Purpose |
|---|---|
| **Expression** | Edit the expression text directly. |
| **Label** | The slot name (`Cond1`, `Cond2`, …) — the number you reference in list entries (e.g. `cond1`). |
| **`[...]`** | Open the **Condition Builder** for that slot. |
| **`[-]`** | Clear/remove the slot. |

Use **`[+ Add]`** at the bottom to create another slot. The same `Cond1`, `Cond2`, … labels appear in the condition dropdown on every other tab (DPS, Burn, Aggro, Debuff, Heals, Buffs, Bard), so you pick a condition by name rather than typing the reference.

### Condition Builder

The `[...]` button opens a builder window for that slot with:

- An **expression input** field.
- **Operator buttons** that append common tokens: `${`  `}`  `[`  `]`  `(`  `)`  `.`  `!`  `&&`  `||`  `==`  `!=`  `Equal`  `NotEqual`  `NULL`.
- A **TLO Reference** link that opens MacroQuest's Top-Level-Object docs in your browser.
- A live **Output** box showing what the expression parses to, and a **Result** line showing the authoritative **TRUE**/**FALSE**.
- **Apply** / **Cancel** to save or discard.

The preview is evaluated **once** when the expression settles, then frozen — re-parsing an invalid or half-typed expression every frame would spam the MacroQuest log with parser errors. Click **Refresh** to re-evaluate against current game state. (This is display-only; the assistant always evaluates conditions live at runtime.)

## Tips

- Use the Condition Builder's **Output**/**Result** to confirm an expression before applying it — a `NULL` output or `FALSE` result usually means a member name is wrong.
- You can also test an expression from chat with `/parse <expression>` — it prints the evaluated result.
- Keep conditions cheap; they're checked frequently during combat.

## Related

- **[[Slot Entry Formats]]** · **[[Configuration Reference]]** · **[[User Interface]]** · **[[Slash Commands]]** (`/parse`)
