# Pet

Summoning, buffing, equipping, and managing a pet — including pet-tank roles.

## Enabling

| Command | Action |
|---|---|
| `/peton on` | Enable pet handling. |
| `/peton off` | Disable pet handling. |

`/peton` is an alias for `/togglevariable PetOn` (see **[[Slash Commands]]**); `/kactl set PetOn on|off` does the same with an explicit value. With no value `/peton` turns pet handling **off**, and it isn't saved. The **Pet** checkbox on the **Support → Pet** tab switches it and saves `[Pet] PetOn`.

Pet behavior is configured under `[Pet]` and on the **Support → Pet** UI tab.

## What it manages

- **Summon** — (re)summon the pet if missing.
- **Pet buffs** — keep your pet-buff list applied.
- **Toys / equipment** — hand the pet its items (pet toys), and beg pet buffs from other casters. A toy entry ending in `|condN` is only handed over while condition N is true (see **[[Conditions]]**).
- **Shrink** — shrink the pet.
- **Suspend** — suspend/unsuspend the pet as needed.
- **Combat** — send the pet to attack, with hold and taunt-off options. With **Hold** on (`PetHoldOn`), the pet is put back on hold after each fight; it gets greater hold (`/pet ghold`) if you have Companion's Discipline rank 2 or higher, otherwise `/pet hold`.

## Pet-tank roles

`pettank`, `pullerpettank`, and `hunterpettank` let the **pet** hold aggro instead of the character. The pet taunts and tanks while the character assists or hunts. See **[[Roles]]**.

### Healing the pet before the next pull

A `pullerpettank` or `hunterpettank` whose pet is at or below 50% health waits before pulling again: it prints "Waiting on pet to full health before next pull" and heals the pet with the `|pet` entries in your heal list until the pet reaches `MedStop`. The Pull tab shows "healing pet" and the status line shows HEALING PET while it waits. The wait ends early if the pet dies or a mob gets aggro. Needs `MedOn`.

With **Heal on Med** on (`[Pet] PetForceHealOnMed=1`), it heals the pet up to `MedStop` before every pull, not only at 50%.

### When a mob hits you

When a mob hits a `pettank`, `pullerpettank` or `hunterpettank` character, KissAssist targets the attacker ("I got hit by >>mob<< ID:N!") and:

- **In camp** (or with Return to Camp off, or as a `hunterpettank`): sends the pet in with `/pet attack` if the mob is within `PetAttackDistance` of the pet, and turns pet taunt on unless **Taunt Off** is set.
- **Out of camp with Return to Camp on:** leaves the pet alone.

Then it faces the mob if `FaceMobOn` is set.

**Move When Hit** (`[Pet] MoveWhenHit=1`, Pet tab, or `/movewhenhit on|off`) also moves you: in camp, you step about 10 feet away from the mob when it's on top of you ("Trying to get away from >>mob<<."); out of camp with Return to Camp on, you head back to camp ("Moving back to camp!"). A `hunterpettank` never goes back to camp. Off by default.

## UI toggles

The Support → Pet tab exposes: Pet, Pet Buffs, Shrink, Toys, Suspend, Hold, Taunt Off, Heal on Med, Move When Hit — plus editable pet-buff and toy lists.

## Related

- **[[Buffs]]** (pet-buff begging) · **[[Crowd Control]]** (charm pets) · **[[Configuration Reference]]**
