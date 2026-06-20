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
| `hunter` | Hunts named/target mobs; disables melee-distance gating so it engages designated targets anywhere in camp. |
| `hunterpettank` | Pet tanks while the character hunts named mobs. |

## Main-assist behavior

- **Tank-type roles** (`tank`, `pullertank`, `pettank`, `pullerpettank`, `hunterpettank`) are automatically their own **Main Assist** — you don't pass `ma`.
- All other roles assist whoever you set with `ma <name>` (or a bare name). A character whose own name matches the MA also becomes the MA.

Change the MA live with `/switchma <name>` (see **[[Slash Commands]]**).

## Puller roles & camp

Puller roles (`puller`, `pullertank`, `pullerpettank`, `hunter`, `hunterpettank`) need a camp before they pull. If you start one without a camp set, KissAssist reminds you to run `/makecamphere`. See **[[Pulling and Camp]]**.

## Class-gated behavior

Some systems only activate for the right class regardless of role:

- **Mez** — Bard, Enchanter, Necromancer. See **[[Crowd Control]]**.
- **Charm** — Druid, Enchanter, Necromancer, Bard.
- **Bard medley** — Bard only. See **[[Bard]]**.

## Related

- **[[Command-Line Arguments]]** — how to set role, MA, and assist-at.
- **[[Combat and DPS]]** — what happens once you're engaged.
