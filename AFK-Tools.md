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

## Housekeeping

On every main loop pass, KissAssist also does these, as the `.mac` does. They're skipped during combat, unless you're chain pulling.

- **Trades** — a trade is accepted once the other side clicks Trade, as long as nothing is on your cursor. There's no setting to turn this off.
- **Group invites** — accepted while `AcceptInvitesOn` is `1` (the default). Turn it off with `AcceptInvitesOn=0` in `[General]`, or for the session with `/togglevariable AcceptInvitesOn 0`.
- **Wizard familiar** — a wizard's familiar is dismissed, even with pets off.
- **Stuck cursor** — an item left on your cursor prints `<item> is stuck on my cursor. Dropping it into inventory in 20s.` and goes to your inventory 20 seconds later. With a full inventory you get `HEY YOUR INVENTORY IS FULL!` instead, and it's dropped once a slot frees up.

Rezzes cast on you are accepted by MQ2Rez, which is set up at startup from `RezAcceptOn`; see **[[Configuration Reference]]**.

## Why use it

When multi-boxing unattended, these checks reduce the risk of detection or losing a character. Tune the actions to your server's rules and your own risk tolerance.

## Related

- **[[Configuration Reference]]** · **[[Pulling and Camp]]**
