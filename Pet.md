# Pet

Summoning, buffing, equipping, and managing a pet — including pet-tank roles.

## Enabling

| Command | Action |
|---|---|
| `/peton on` | Enable pet handling. |
| `/peton off` | Disable pet handling. |

`/peton` is an alias for `/togglevariable PetOn` (see **[[Slash Commands]]**). With no value it turns pet handling **off**, and it isn't saved. The **Pet** checkbox on the **Support → Pet** tab switches it and saves `[Pet] PetOn`.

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

## UI toggles

The Support → Pet tab exposes: Pet, Pet Buffs, Shrink, Toys, Suspend, Hold, Taunt Off, Heal on Med — plus editable pet-buff and toy lists.

## Related

- **[[Buffs]]** (pet-buff begging) · **[[Crowd Control]]** (charm pets) · **[[Configuration Reference]]**
