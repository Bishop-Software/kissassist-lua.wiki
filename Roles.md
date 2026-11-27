# Roles

A character's **role** decides how it engages in combat — whether it tanks, assists, pulls, or lets its pet hold aggro. You set the role as the first argument at startup (see **[[Command-Line Arguments]]**):

```
/lua run kissassist-lua <role> ...
```

If no role is given, the default is **assist**.

## Role list

| Role | What it does |
|---|---|
| `assist` | Attacks the main assist's current target. The standard DPS/support role. |
| `manual` | You do everything yourself: no automatic targeting, melee, DPS, buffs, heals, mez, debuffs, chasing or camp return. |
| `petassist` | Pet assists the MA's target; the character itself does not melee. |
| `tank` | Main tank. Is its own main assist, engages at 100%, taunts, holds mobs, full melee combat. |
| `offtank` | Secondary tank — supports the main tank with taunts and positioning. |
| `pettank` | The character's **pet** tanks and holds aggro. The character is its own main assist and sends the pet in at 100%. |
| `puller` | Pulls mobs to camp with a ranged/pull method; relies on a tank to hold them. |
| `pullertank` | Pulls **and** tanks — combines `puller` + `tank`. |
| `pullerpettank` | Pulls while the **pet** tanks the incoming mobs. |
| `hunter` | Solo hunter: pulls mobs within `MaxRadius` and fights them where they're pulled, without bringing them back to camp. Its own main assist, and engages at 100%. See **Hunter roles** below. |
| `hunterpettank` | Like `hunter`, but the **pet** tanks. Also turns off ChaseAssist and mounting, and sends the pet in at 100% (PetAssistAt). |

## Main-assist behavior

- **Tank-type roles** (`tank`, `pullertank`, `pettank`, `pullerpettank`) and the hunter roles (`hunter`, `hunterpettank`) are automatically their own **Main Assist** — you don't pass `ma`.
- All other roles assist whoever you set with `ma <name>` (or a bare name). A character whose own name matches the MA also becomes the MA.

Change the MA live with `/kactl ma <name>`; see **Switching the main assist** below.

## Startup setup by role

Once every setting is loaded, KissAssist adjusts some of them for the role, whatever the INI says, as the `.mac` does:

| Role | Settings changed | MQ2Melee / stick |
|---|---|---|
| `assist`, `offtank` | — | with MQ2Melee: aggro off; `/stick mod 0` |
| `tank` | engages at 100% (AssistAt) | with MQ2Melee: aggro on; otherwise `/stick mod -2` |
| `pettank` | engages at 100%; pet sent in at 100% (PetAssistAt); no mounting; leash (`CampRadiusExceed`) = `MaxRadius` + 200; a pet near camp is told to **guard**, otherwise to **follow** | with MQ2Melee: aggro off |
| `petassist` | no melee | with MQ2Melee: aggro off |
| `manual` | melee, DPS, buffs, heals, mez, debuffs, ChaseAssist and ReturnToCamp all off | with MQ2Melee: aggro off |
| puller and hunter roles | see the two sections below | |

For every role, `MezDebuffOnResist` is turned off with a message at startup if `MezDebuffSpell` isn't an AA, item or spell in your book.

## Switching the main assist

`/kactl ma <name> [role] [group]` changes the main assist and, as in the `.mac`, your role:

- **`<name>` is you** — you become the MA with `[role]` (default `tank`), set up as above.
- **`<name>` is your pet** — you become the MA as `pettank`.
- **anyone else** — they become the MA, and you go back to the role you started with.

When the role changes, the settings the role setup touches (AssistAt, melee, DPS, buffs, heals, mez, debuffs, PetAssistAt, mounting, the leash) go back to your INI values first. So an `assist` made `tank` by `/kactl ma` and switched back assists at its own AssistAt again, not 100%. (The `.mac` keeps 100.) Your live ReturnToCamp and ChaseAssist are left as they are.

`/kactl ma` is sent to the rest of the group only with `group` (the `.mac`'s `/switchma` is sent unless its 3rd argument is `1`). Each character that gets it does the same switch on its next pass. The new target is picked up on the next pass too, rather than straight away.

**From the UI:** Combat > Melee shows the current main assist and your role. Pick the new MA (you, a group member, a merc or your pet), a role for them (`tank` by default, as with `/kactl ma`), leave **Broadcast** on to switch the whole group, and click **Switch MA**. It sends the same `/kactl ma` command.

## Tank between fights

After each fight, a `tank` or `pullertank`:

- keeps up with the character it's chasing, if it's in chase mode following a puller;
- with ReturnToCamp, goes back to camp when no mobs are left and it's more than 15 away, or when one mob has aggro and it's more than 75 away (it walks back to meet it). With two or more mobs it stays put and tanks;
- once no mob in camp has aggro, uses any `|End` entries in its `[Buffs]` list whose endurance threshold it's at or below (see **[[Buffs]]**).

## Offtank taking over

An `offtank` becomes the tank (`/kactl ma <me> tank group`) when mobs are in camp and the main assist is dead, or alive but more than 200 away.

## Puller roles & camp

Puller roles (`puller`, `pullertank`, `pullerpettank`, `hunter`, `hunterpettank`) need a camp before they pull. If you start one without a camp set, KissAssist reminds you to run `/kactl mode camp here group`. See **[[Pulling and Camp]]**.

### Puller roles

At startup, KissAssist sets these for `puller`, `pullertank` and `pullerpettank`, whatever the INI says:
- **All three:**
  - **ReturnToCamp** is turned on, so the puller brings each mob back and waits for it in camp.
  - **ChaseAssist** is turned off.
  - **CampRadiusExceed** is set to `MaxRadius` + 200, so the leash only turns ReturnToCamp off when you're dragged well past your pull range.
  - A pet close by is told to **guard**; one farther away is told to **follow**.
- **`pullertank`:** its own main assist, engages at 100%.
- **`pullerpettank`:** its own main assist, engages at 100%, doesn't melee (the pet tanks), doesn't mount, and sends the pet in at 100%.

### Hunter roles

At startup, a hunter's `ReturnToCamp` setting chooses how it moves between kills:
- **`ReturnToCamp=1`:** it's turned off for the session. The hunter fights each mob where it pulled it, keeps hunting from there, and walks back to camp only when no mobs are left in range.
- **`ReturnToCamp=0`:** the hunter stays put when no mobs are left, waiting for respawns. **Pull On Return** is turned on, so after a failed pull it picks up another mob on the way back.

## Class-gated behavior

Some systems only activate for the right class regardless of role:

- **Mez** — Bard, Enchanter, Necromancer. See **[[Crowd Control]]**.
- **Charm** — Druid, Enchanter, Necromancer, Bard.
- **Bard medley** — Bard only. See **[[Bard]]**.

## Related

- **[[Command-Line Arguments]]** — how to set role, MA, and assist-at.
- **[[Combat and DPS]]** — what happens once you're engaged.
