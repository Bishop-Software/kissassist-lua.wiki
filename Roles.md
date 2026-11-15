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
| `manual` | No automatic target acquisition — you pick every target yourself. Heals/buffs still run. |
| `petassist` | Pet assists the MA's target; the character itself does not melee. |
| `tank` | Main tank. Is its own main assist, taunts, holds mobs, full melee combat. |
| `offtank` | Secondary tank — supports the main tank with taunts and positioning. |
| `pettank` | The character's **pet** tanks and holds aggro; the character assists the MA. |
| `puller` | Pulls mobs to camp with a ranged/pull method; relies on a tank to hold them. |
| `pullertank` | Pulls **and** tanks — combines `puller` + `tank`. |
| `pullerpettank` | Pulls while the **pet** tanks the incoming mobs. |
| `hunter` | Solo hunter: pulls mobs within `MaxRadius` and fights them where they're pulled, without bringing them back to camp. Its own main assist, and engages at 100%. See **Hunter roles** below. |
| `hunterpettank` | Like `hunter`, but the **pet** tanks. Also turns off ChaseAssist and mounting, and sends the pet in at 100% (PetAssistAt). |

## Main-assist behavior

- **Tank-type roles** (`tank`, `pullertank`, `pettank`, `pullerpettank`) and the hunter roles (`hunter`, `hunterpettank`) are automatically their own **Main Assist** — you don't pass `ma`.
- All other roles assist whoever you set with `ma <name>` (or a bare name). A character whose own name matches the MA also becomes the MA.

Change the MA live with `/switchma <name>` (see **[[Slash Commands]]**).

## Puller roles & camp

Puller roles (`puller`, `pullertank`, `pullerpettank`, `hunter`, `hunterpettank`) need a camp before they pull. If you start one without a camp set, KissAssist reminds you to run `/makecamphere`. See **[[Pulling and Camp]]**.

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
