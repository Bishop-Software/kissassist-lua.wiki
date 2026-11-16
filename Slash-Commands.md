# Slash Commands

All commands KissAssist registers while running. Arguments in `[brackets]` are optional.

## Control

| Command | Args | Description |
|---|---|---|
| `/kastop` | — | Stop KissAssist immediately. |
| `/kaui` | `[mini]` | Open/close the control panel. `mini` toggles compact mode. |
| `/kisscheck` | — | Print current config (role, MA, heals, DPS, pet, camp, …). |
| `/kasettings` | — | Open the settings UI. |
| `/iniwrite` | — | Save current runtime state to the config file. |

## Debug & info

| Command | Args | Description |
|---|---|---|
| `/debug` | `[all\|bard\|buffs\|cast\|chainp\|charm\|combat\|comms\|debuff\|heals\|merc\|mez\|move\|pet\|pull\|rk] [on\|off] [log]` | Toggle debug output for a subsystem; `all` toggles everything. |
| `/parse` | `<expression>` | Evaluate and print an MQ data expression. |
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
| `/togglevariable` | `<var>` | Toggle a state variable on/off. |
| `/changevarint` | `<var> <value>` | Set a numeric state variable. |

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
