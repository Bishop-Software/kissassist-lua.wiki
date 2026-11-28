# Healing and Cures

Triage healing, cures, auto-rez, and corpse recovery.

## Heals

Configured under `[Heals]`:

- **`HealsOn`** (Healing tab: **Heals** dropdown) — who this character heals:
  - `0` **Off**
  - `1` **Self, MA and group** — yourself, the main assist (also out of group), and the most hurt in the group / XTarget slots
  - `2` **Self and group (MA left to MA heals)** — as `1`, but the group scan leaves the main assist (and the main assist's pet) out, so the MA is healed only by the MA heal check
  - `3` **Self and MA** — no group scan
  - `4` **Self only**

  Modes 1–3 only differ for classes that can heal others (BST, CLR, DRU, ENC, PAL, RNG, SHM).
- **`HealGroupPetsOn`** — also heal group members' pets. Cleric and wizard "pets" (hammers and swords) are never healed.
- **Your own pet** — with `PetOn` set, heal entries tagged `pet` (e.g. `Mend Companion|60|pet`) heal your own pet when its HP drops to that percent. This works for any class, including pet classes that aren't healers, and doesn't need `HealGroupPetsOn`.
- After a heal lands, KissAssist checks everyone's health again right away, up to 5 times in a row, rather than waiting for its next pass.
- **`AutoRezOn`** — rez dead group members using your `[Heals]` rez entries: `0` off, `1` on, `2` only out of combat.
- **`XTarHeal`** (Healing tab: **XTarget Heals**) — also heal the people in chosen Extended Target slots, e.g. a tank in another group:
  - `0` (**Off**): no XTarget healing.
  - `1` (**Group + XTarget**): the group and the XTarget slots.
  - `2` (**XTarget only**): just the XTarget slots, not the group. Yourself and the main assist are still healed.

  The most hurt person across them is healed first. The same `SingleHealPointRange` applies, and the Auto Hater slot, which holds mobs, is always skipped.
- **`XTarHealList`** (Healing tab: **XTarget Slots**, shown when XTarget Heals is on) — which slots to watch:
  - `5|6|7`: those slots. A `0` ends the list.
  - `all`: every slot not set to Auto Hater, with a warning for each Auto Hater slot.
  - `auto`: the same, without the warnings.
  - `autopc`: only slots set to **Specific PC**.

  Put the people you want healed into those XTarget slots in game, as Specific PC targets. The Healing tab lists the slots being watched.

Heal entries use the **[[Slot Entry Formats]]** heal syntax: `SpellName|HP%|TargetTag|condN`. KissAssist heals the most-hurt valid target whose HP has dropped to an entry's `HP%`.

Med thresholds (when to sit and recover mana) are exposed in the UI as **Med Start %** / **Med Stop %**. Below Med Start the character sits and announces "My Mana is N% time to med." to the group (or echoes it without DanNet), then meds until Med Stop. A mob ends the med; after the fight it sits again and meds the rest of the way to Med Stop, even if it's now above Med Start ("Medding Interrupted. My Mana is N% time to Resume."). Endurance classes do the same with endurance.

## Cures

Configured under `[Cures]`:

- **`CuresOn`** — integer **0–3** selecting cure scope.
- Cure entries clear detrimental effects (poison, disease, curse, corruption) from group members.

## Auto-rez & corpse recovery

- With `AutoRezOn`, KissAssist rezzes dead group members' corpses with your rez entries.
- Out of combat it also rezzes nearby corpses of **guild** and **fellowship** members, and corpses on the XTarget slots you heal with **XTarget Heals** (`XTarHeal`). Each corpse is tried at most every 3 minutes. A Call of the Wild style rez skips players who are already in the zone. Turn off the guild and fellowship part with the Heals tab's **Rez Guild/Fellowship** toggle (`[Heals] RezGuildFellowship=0`); XTarget corpses still follow `XTarHeal`.
- `AutoRezAll` (`/rezallon`) rezzes any nearby player corpse out of combat, up to 3 times each.
- Accepting rezzes cast on you is handled by MQ2Rez, which KissAssist sets up at startup from `RezAcceptOn` (`[General]`, default `1|90`: accept rezzes of 90% or more). See **[[Configuration Reference]]**.
- Corpse recovery runs in the main loop to help dead/returning members regroup.

## Tips

- Healers commonly run the **assist** or **manual** role with `HealsOn` set — they still benefit from assist/targeting logic while prioritizing heals.
- Gate emergency heals/AAs on conditions with `|condN` (see **[[Conditions]]**).

## Related

- **[[Slot Entry Formats]]** · **[[Buffs]]** · **[[Configuration Reference]]**
