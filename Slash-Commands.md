# Slash Commands

All commands KissAssist registers while running. Arguments in `[brackets]` are optional.

## Control

| Command | Args | Description |
|---|---|---|
| `/kastop` | — | Stop KissAssist immediately. |
| `/kaui` | `[mini]` | Open/close the control panel. `mini` toggles compact mode. |
| `/kisscheck` | `[sections]` | Print the current config (role, MA, heals, DPS, pet, camp, …), then check the INI for spell, AA, disc, item and skill names this character can't use, as the `.mac` does. Checks `Buffs`, `DPS`, `Burn`, `Heals`, `AE`, `Cures`, `Pet`, `PetBuffs`, `GoM`, `Mez`, `Aggro` and `Pull` (PullWith); name some (e.g. `/kisscheck Heals DPS`) to check just those. The same check runs at startup. |
| `/kasettings` | — | Open the settings UI. |
| `/iniwrite` | — | Save current runtime state to the config file. |

## Debug & info

| Command | Args | Description |
|---|---|---|
| `/debug` | `[all\|bard\|buffs\|cast\|chainp\|charm\|combat\|comms\|debuff\|heals\|merc\|mez\|move\|pet\|pull\|rk] [on\|off] [log]` | Toggle debug output for a subsystem; `all` toggles everything. |
| `/parse` | `<TLO>` | Print one MQ TLO's value; give it without `${}`, e.g. `/parse Me.PctMana`. Doesn't evaluate comparisons or KissAssist variables. |
| `/zoneinfo` | — | Show this zone's pull, ignore, and burn lists. |
| `/aggroinfo` | — | Show XTarget, main assist, and group targeting info. |

## Combat

| Command | Args | Description |
|---|---|---|
| `/burn` | `[on\|off] [doburn\|<targetID>]` | Toggle burn mode, or trigger a burn on a target. |
| `/backoff` | `[on\|off]` | Pause or resume DPS. |
| `/switchnow` | `<targetID>` | Switch to a specific target (non-MA). |
| `/kaswitchtarget` | `[targetID]` | Switch combat target; no arg clears it. |
| `/katargetmode` | — | Toggle Manual Target Swapping (hand-pick your target). |
| `/switchma` | `<name> [role] [broadcast]` | Change the main assist; broadcasts to group unless 3rd arg is 0. |
| `/kisscast` | `<spell> [targetID] [forceInterrupt]` | Cast a spell by name on a target. |
| `/kainterrupton` | — | Toggle interrupt-casting on/off. |
| `/autofireon` | — | Toggle auto-fire (ranged). |

## Camp & movement

| Command | Args | Description |
|---|---|---|
| `/makecamphere` | — | Set camp at your current location. |
| `/stayhere` | — | Set camp and lock down (alias of makecamphere). |
| `/campoff` | — | Disable camp and clear the location. |
| `/chaseme` | — | Tell the group to chase you. |
| `/trackmedown` | `[name]` | Chase a specific player; no arg disables chase. |
| `/setpullarc` | `<width> [dir]` | Only pull mobs within a `<width>`-degree arc around the camp, centred on `dir` (degrees, or `n` `ne` `e` `se` `s` `sw` `w` `nw`); no `dir` = the way you face. `0` turns it off. |
| `/setpullranking` | `on\|off\|1\|0` | Pull the zone's `:`-marked `MobsToPull` entries first. Puller roles only; per session (starts off). |

## Pull list management

| Command | Args | Description |
|---|---|---|
| `/addpull` | `[mobname]` | Add a mob to the zone pull list. |
| `/addignore` | `[mobname]` or `<id> 1` | Add a mob to the zone ignore list (by name, or your target if none given). `/addignore <spawnID> 1` instead ignores just that one spawn for this session. |
| `/addburn` | `[mobname]` | Add a mob to the zone burn list. |
| `/addimmune` | — | Add current NPC target to the mez-immune list. |

## Pet & mount

| Command | Args | Description |
|---|---|---|
| `/peton` / `/petoff` | — | Enable/disable the pet system. |
| `/mounton` / `/mountoff` | — | Enable/disable the mount system. |

## Buffs & utility

| Command | Args | Description |
|---|---|---|
| `/buffgroup` | — | Force an immediate buff check. |
| `/campfire` | — | Place a Fellowship Campfire at camp. |
| `/tbmanager` | `add\|remove [id]`, `reset`, `clear` | Manage the session's "too-buff" list of out-of-group characters (target or spawn ID). |
| `/addfriend` | — | Add current PC target to the Posse list. |
| `/mycmd` | `[args]` | Run your custom command (`[General] MyCmd`). |
| `/togglevariable` | `<Name> [on\|off\|value] [who]` | Set a setting for this session, using the `.mac`'s names (e.g. `MeleeOn`, `ChaseAssist`, `ReturnToCamp`, `PetOn`). `on`/`1` turns it on; `off`/`0` **or no value** turns it off, as in the `.mac`; a number is used as is. Side effects match the `.mac`: `ChaseAssist on [who]` stops returning to camp (and chases `who` if given); `ReturnToCamp on` sets a new camp where you stand; `TargetSwitchingOn` only stays on for the main assist. `/togglevariable waithere` stops chasing and returning to camp. Not saved. |
| `/changevarint` | `<Section> <Name> <value>` | Set a setting **and save it** to your config, e.g. `/changevarint Melee AssistAt 90`. `/changevarint <Name> <value>` sets it without saving. Group Watch takes `GroupWatchOn 1|20` (mode and percent), `GroupWatchPct 30` or `GroupWatchCheck cond3` / `FALSE`. |

Aliases left over from `kissassist.mac` (`/chase`, `/camphere`, `/meleeon`, `/assistat`, `/maxradius`, ...) go through these two commands, so they work the same way.

## Spells

| Command | Args | Description |
|---|---|---|
| `/memmyspells` | `[set]` | Memorize spells from config into gem slots. |
| `/writespells` | — | Save currently memorized gems to config. |

## Charm (charm classes)

| Command | Args | Description |
|---|---|---|
| `/charmon` | — | Toggle the charm system. |
| `/charmkeep` | — | Toggle charm-keep mode. |
| `/setcharmed` | — | Record the current pet as the tracked charmed pet. |
| `/resetcharmed` | — | Clear the recorded charmed pet. |
| `/addcimmune` | — | Add current NPC target to the charm-immune list. |

## Bard (bards only)

| Command | Args | Description |
|---|---|---|
| `/kamedleyquiet` | — | Toggle quiet-medley mode. |

See **[[Bard]]** for medley details.

## Testing (developers)

| Command | Args | Description |
|---|---|---|
| `/katest` | `<debug_cmds\|toggle_cmds\|camp_cmds\|switchma\|charm_cmds\|all>` | Run integration tests. |
