# AFK Tools

Safety automation for unattended play — detecting GMs and strangers, and handling death.

## Settings

Configured under `[AFKTools]`:

- **GM detection** — react if a Game Master appears (e.g. stop, camp, or notify).
- **Stranger watch** — react when an unknown player comes near your camp.
- **Death actions** — what to do when the character dies while AFK.
- **`CampOnDeath`** — camp to the desktop when the character is out of its camp zone, e.g. after dying and respawning at its bind point:
  - `0` off (default)
  - `1` wait 10 minutes from zoning (time for a rez), then camp; coming back to the camp zone in that time cancels it
  - `2` camp at once

  KissAssist ends after camping. Bards stop singing first. A character that dies keeps its camp zone even without `ReturnToCamp` while this is on. It needs `AFKToolsOn` above 0, as in the `.mac`.

The AFK monitor runs in the main loop whenever AFK tools are enabled. Outside the camp zone only `CampOnDeath` runs; the GM and stranger checks are skipped, as in the `.mac`.

## Fellowship campfire

These need a fellowship. The settings are in the UI under **Config → AFK Tools → Fellowship Campfire**.

- **`ClickBacktoCamp`** (`[AFKTools]`, **Click Back to Camp**) — `1`: when you've died (Revival Sickness) and are out of the camp zone, click the **Fellowship Registration Insignia** back to the campfire once it's ready and you're out of combat. It prints a message if there's no campfire up or you don't have an Insignia, and tries again every minute. A puller role that dies more than 150 from camp with `ReturnToCamp` on respawns at its bind point once the Insignia is ready, so it can click back from there. Unlike `CampOnDeath`, it doesn't need `AFKToolsOn`.
- **`CampfireOn`** (`[General]`, **Place Campfire at Camp**) — out of combat and in camp, place a fellowship campfire when 3 or more fellowship members are within 50; with fewer, it prints `Not enough fellowship members` and tries again in 5 minutes. A campfire already up in this zone, or in a guild hall, is kept; one in another zone is replaced. The value picks the entry in the Fellowship window's campsite kit list (`1` = the first; higher entries need Fellowship Campfire Materials, and it falls back to `1` without them). The UI toggle turns it on and off; pick another kit in the INI. "The ground here is too steep to camp" turns it off.
- **`/kactl campfire`**, or the **Place Campfire Now** button, places one right away (kit `1` if `CampfireOn` is off).

## Housekeeping

On every main loop pass, KissAssist also does these, as the `.mac` does. They're skipped during combat, unless you're chain pulling.

- **Trades** — a trade is accepted once the other side clicks Trade, as long as nothing is on your cursor. There's no setting to turn this off.
- **Group invites** — accepted while `AcceptInvitesOn` is `1` (the default). Turn it off with `AcceptInvitesOn=0` in `[General]`, or for the session with `/kactl set AcceptInvitesOn off`.
- **Wizard familiar** — a wizard's familiar is dismissed, even with pets off.
- **Stuck cursor** — an item left on your cursor prints `<item> is stuck on my cursor. Dropping it into inventory in 20s.` and goes to your inventory 20 seconds later. With a full inventory you get `HEY YOUR INVENTORY IS FULL!` instead, and it's dropped once a slot frees up.

**Busy in someone else's fight.** While you're in combat (the game's combat state) but not fighting anything yourself, KissAssist skips its pet, merc, buff, bard, med and pull work while you're moving, feigned, stunned, ducking, binding wounds, invisible (unless chasing, or a rogue), or have a merchant, give, bank, guild bank, tribute or spellbook window open. It picks them up again once that ends. A bard's medley stops while invisible. Healing and your own fights aren't affected.

Rezzes cast on you are accepted by MQ2Rez, which is set up at startup from `RezAcceptOn`; see **[[Configuration Reference]]**.

## Why use it

When multi-boxing unattended, these checks reduce the risk of detection or losing a character. Tune the actions to your server's rules and your own risk tolerance.

## Related

- **[[Configuration Reference]]** · **[[Pulling and Camp]]**
