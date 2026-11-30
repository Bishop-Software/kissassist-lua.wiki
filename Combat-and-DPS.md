# Combat and DPS

How KissAssist engages, picks targets, and runs its damage rotation.

## Engaging

- In **assist** roles, KissAssist watches the **main assist's** target and engages once it drops to your **assist-at** HP% (`assistat`, default 95; `[Melee] AssistAt`).
- In **tank** roles, the character is its own MA — it acquires and taunts mobs directly.
- **manual** role never auto-acquires; you pick the target and KissAssist runs its rotation on it.

Set the MA at startup (`ma <name>`) or live with `/kactl ma`. See **[[Roles]]** and **[[Command-Line Arguments]]**.

## Melee positioning

Controlled by `[Melee]`:

- **`MeleeOn`** — whether to melee at all.
- **`FaceMobOn`** — turn to face the target when you start attacking it (`1` fast, `2` turn normally). After that the stick keeps you facing it, as in the `.mac`.
- **`StickHow`** (Combat tab: **Stick How**) — how MQ2MoveUtils sticks to the mob. The default is `snaproll`. With `auto` (or `0`), the stick depends on your role:
  - `assist`, `offtank`, `puller`: `snaproll`
  - `tank`, `pullertank`: `snaproll front moveback`
  - `hunter`: `moveback`
  - any other role: a plain stick

  `I` turns sticking off. Any other value is passed to `/stick` as written. With **UseMQ2Melee** on, MQ2Melee does the sticking: on its own (`UseMQ2Melee=1`) or with the stickcmd from your MQ2Melee INI (`UseMQ2Melee=2`, Combat tab **MQ2Melee Stick**). Hover over the Stick How box to see the stick in use.
- **`AutoFireOn`** — ranged auto-fire. UI toggle: **AutoFire** (saved). `/autofireon on` / `/autofireon off` sets it for the session; a bare `/autofireon` turns it **off**.
- **`TargetSwitchingOn`** — let the MA auto-acquire the next/new hostile target: roll to the next mob on a kill and accept a new target mid-fight. UI toggle: **Auto-Acquire Targets**.

### Losing sight of the target

On "You cannot see your target." while attacking, KissAssist stands if you're sitting, faces the mob (`FaceMobOn`) and levels your view. Without MQ2Melee it also moves you:

- **Out of sight** (around a corner): with a nav mesh for the zone, it navigates toward the mob for up to 5 seconds, until it's in range and in sight.
- **In sight** (a ledge, or facing the wrong way): it moves to 2 feet inside `MeleeDistance`.

Then it sticks to the mob again: with a `StickHow` set, it moves to melee range and sticks with `moveback` (and `behindonce` unless you're the main assist); with `StickHow` `0` and `MeleeOn`, a plain `moveback` stick (`!front` unless you're the main assist). Underwater it uses `StickDistUW`. `StickHow` `I` doesn't re-stick. With MQ2Melee on, MQ2Melee repositions you itself. When you're not attacking, it only faces the target. A burst of the same message is handled once.

## DPS rotation

Your `[DPS]` list drives spells/AAs/discs/items. Each entry uses the **[[Slot Entry Formats]]** pipe syntax (`SpellName|HPThresh|TargetType|...`). KissAssist walks the list each combat pass and fires the first ready, in-condition entry that matches the target's HP threshold.

- Entries with HP threshold **≥ 101** act as debuffs (legacy); prefer the dedicated `[Debuff]` section — see **[[Debuffing]]**.
- `|weave`, `|mash`, `|ambush` entries are handled outside the normal loop.
- Entries can be gated on live game state with `|condN` — see **[[Conditions]]**.

**`DPSOn`** (Combat tab → DPS panel: **DPS** combo) sets how the rotation runs:

| Value | Combo | Behavior |
|---|---|---|
| `0` | Off | No DPS rotation. |
| `1` | On (each entry from its HP%) | Each entry fires once the mob is at or below that entry's HP threshold. A gem spell that's on the global spell cooldown is skipped for now, so AAs, discs and items further down the list can fire meanwhile. |
| `2` | On, any HP (wait for spell cooldown) | Entries fire at any mob HP (the HP threshold is ignored), and the rotation waits out the global spell cooldown (up to 3 s) and then casts the gem spell, keeping strict priority order. `\|weave` entries still fire during the cooldown. |

`/dpson 0|1|2` (or `/kactl set DPSOn 2 save`) changes it and saves it; `/kactl set DPSOn 2` changes it for the session only.

## Aggro / taunting

`[Aggro]` holds a taunt rotation used by tank roles (`AggroOn`). Use it for taunt AAs, splash taunts, and aggro-hold abilities.

## Target switching & control

| Command | Use |
|---|---|
| `/kactl backoff on\|off\|toggle [wait]` | Back off: stop fighting (attack, MQ2Melee and stick off, combat reset) until resumed. `on` backs off, `off` resumes, `toggle` flips it. `/kactl backoff off wait` (main assist) gives you 3 seconds to target a new mob, which becomes the fight target. With ReturnToCamp, heads back to camp. Also the **Back Off** / **Resume** button in the status area. |
| `/kactl switch <id>` | Jump to a specific target. |
| `/kactl target <id>\|clear` | Switch (or clear) the combat target. |
| `/kactl set ManualTargetMode on\|off\|toggle` | Manual Target Swapping (hand-pick your target). |
| `/kactl cast <spell> [<id>]` | One-off cast on demand. |

**Auto-Acquire Targets** (`TargetSwitchingOn`) and **Manual Target Swapping** (`/kactl set ManualTargetMode`) work together:

- **Manual Target Swapping on** — you hand-pick the target. The script DPSes whatever NPC you have selected and will not switch off it while it's alive, so you can freely click between live mobs mid-fight (e.g. to balance their HP). Re-targeting from DPS/mash/melee/add-checks all follow your pick.
- **Auto-Acquire Targets on** — when your target dies, the MA automatically rolls to the next hostile (priority: named > alert-4 > closest). Mid-fight, if you target a different mob yourself, the MA takes it as its new fight target (picked up before its next mash abilities).
- **Both on** — manual picks always win while a mob is alive; the moment it dies, the next target is auto-acquired. You can still click any live mob to override at any time.

## Burn

`/kactl set BurnOn on|off` turns burn mode on or off, and `/kactl burn` (or the **Burn Now** button) burns now, turning burn mode on for the session first; `/kactl burn <id>` (or **Burn My Target** on Combat → Burn, for the mob you have targeted) burns that mob rather than the current fight; the `[Burn]` list runs your big cooldowns. `BurnAllNamed` auto-burns when you fight a named mob: `1` any named or a mob on the zone's `MobsToBurn` list, `2` only mobs on that list (`0` off); edit the list with `/kactl list burn add|remove` or the **Burn List** section on Combat → Burn ([Zone lists](Pulling-and-Camp#zone-lists)). `UseTribute` toggles tribute during burns. When a burn starts, "BURN ACTIVATED => Autobots Transform <=" is sent to your other characters over DanNet (or echoed locally without it).

## Related

- **[[Slot Entry Formats]]** · **[[Debuffing]]** · **[[Conditions]]**
- **[[Healing and Cures]]** for the support side.
