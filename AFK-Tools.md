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

## Why use it

When multi-boxing unattended, these checks reduce the risk of detection or losing a character. Tune the actions to your server's rules and your own risk tolerance.

## Related

- **[[Configuration Reference]]** · **[[Pulling and Camp]]**
