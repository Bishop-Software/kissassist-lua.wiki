# Slash Commands

All commands KissAssist registers while running. Arguments in `[brackets]` are optional.

## Control

| Command | Args | Description |
|---|---|---|
| `/kactl stop` | — | Stop KissAssist immediately (was `/kastop`). |
| `/kactl pause` | `on\|off\|toggle` |off]` | Pause all automation while the script keeps running: `on` pauses, `off` resumes, `toggle` flips it (was `/kapause`). Pausing stops what's in progress (attack, MQ2Melee, stick, nav, moveto, the pet, the bard medley) and resets combat; while paused nothing fights, heals, buffs, pulls or moves, but commands, events and the window keep working. Pausing twice does nothing the second time. `HealWhilePaused`, `MoveWhilePaused` and `WarnAggroWhilePaused` in **[[Configuration Reference]]** keep parts running. Macros and plugins such as MQ2Boxr can read `${KissAssist.Paused}`. Also the **Pause** / **Unpause** button in the status area, and the `paused` **[[Command Line Arguments]]** start paused. |
| `/kactl` | `<verb> [args]` | Script control: strict and quiet, for macros, plugins and scripts. See **`/kactl`** below. |
| `/kactl ui` | `on\|off\|toggle` / `mini on\|off\|toggle` | Show or hide the control panel; `mini` switches compact mode (was `/kaui [mini]`). |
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
| `/backoff` | `[on\|off] [1]` | Back off: stop fighting (attack, MQ2Melee and stick off, combat reset) until resumed. `on`/`1` backs off, `off`/`0` resumes, no argument toggles. `/backoff off 1` (main assist) gives you 3 seconds to target a new mob, which becomes the fight target. With ReturnToCamp, heads back to camp. Also the **Back Off** / **Resume** button in the status area. |
| `/switchnow` | `<targetID>` | Switch to a specific target (non-MA). |
| `/kactl target` | `<targetID>\|clear` | Switch the combat target to that spawn now, or clear it (was `/kaswitchtarget`). A bad ID changes nothing. |
| `/kactl set ManualTargetMode` | `on\|off\|toggle [save]` | Manual Target Swapping (hand-pick your target); was `/katargetmode`. |
| `/switchma` | `<name> [role] [1]` | Change the main assist and your role: yourself → `[role]` (default `tank`), your pet → `pettank`, anyone else → back to your starting role, with your INI settings restored. Sent to the group unless the 3rd arg is `1`. See **[[Roles]]**. |
| `/kisscast` | `<spell> [targetID] [forceInterrupt]` | Cast a spell by name on a target. |
| `/kactl set CastingInterruptOn` | `on\|off\|toggle [save]` | Interrupt casting on (62, all) or off; was `/kainterrupton`. |

## Camp & movement

| Command | Args | Description |
|---|---|---|
| `/makecamphere` | — | Set camp at your current location, for you and every kissassist-lua character in your group (they all camp at your spot). The status row's **Camp Here** button. `/kactl mode camp here group` |
| `/stayhere` | — | The rest of the group stops where it is (no chasing, no camp return); you aren't changed, as in the `.mac`. The status row's **Stay Here** button. `/kactl mode manual others` |
| `/chaseme` | — | The rest of the group chases you; you aren't changed. The status row's **Chase Me** button. `/kactl mode chase me others` |
| `/trackmedown` | `[name]` | Chase a specific player; no arg disables chase. `/kactl mode chase <name>` |

This character's camp on/off and breaking camp for the group are `/kactl mode` forms (below); the status row's **Camp Off** / **Camp On** / **Break Camp** buttons do the same.

## `/kactl`

`/kactl <verb> [args]` is the script-safe way to drive KissAssist: every value is explicit, nothing is sent to the group unless you say `group` or `others`, and it prints nothing unless it fails or you add `verbose`.

Every `on|off` setting also takes `toggle`; a command with no value is rejected rather than guessed. The verbs are `mode` (below), `set`, `pause`, `stop`, `ui`, `target`, `charm`, `medley`, `list` and `test` — see their rows in the tables on this page. `/kactl set <name> <value>|toggle [save]` takes any setting name `/togglevariable` knows; `save` writes it to the config.

| Command | Description |
|---|---|
| `/kactl mode manual [clear]` | No chasing, no returning to camp. The camp spot is kept (`clear` clears it). |
| `/kactl mode camp [here\|resume]` | Return to camp, no chasing. `here` (the default) sets a new camp at your spot; `resume` goes back to the camp you had (nothing if there's none). |
| `/kactl mode chase [<name>\|me]` | Chase `<name>` (no name: whoever you were chasing, else the main assist), no camp return. |
| … `group` | Also every kissassist-lua character in your group or raid (`camp here group`: they all camp at your spot). |
| … `others` | Only the rest of the group, not you (`manual others` is `/stayhere`, `chase me others` is `/chaseme`). |
| … `verbose` | Print the new mode. |

Macros and plugins can read the state from the `${KissAssist}` TLO: `.Mode` (`manual`, `camp` or `chase`), `.Paused`, `.State`, `.Role`, `.MainAssist`, and `.LastResult` — the outcome of the last `/kactl`: `ok` or `error: <why>`.
| `/setpullarc` | `<width> [dir]` | Only pull mobs within a `<width>`-degree arc around the camp, centred on `dir` (degrees, or `n` `ne` `e` `se` `s` `sw` `w` `nw`); no `dir` = the way you face. `0` turns it off. |
| `/setpullranking` | `on\|off\|1\|0` | Pull the zone's `:`-marked `MobsToPull` entries first. Puller roles only; per session (starts off). |

## Pull list management

| Command | Args | Description |
|---|---|---|
| `/addpull` | `[mobname]` | Add a mob to the zone pull list. |
| `/addignore` | `[mobname]` or `<id> 1` | Add a mob to the zone ignore list (by name, or your target if none given). `/addignore <spawnID> 1` instead ignores just that one spawn for this session. |
| `/kactl list burn add` | `[mobname]` | Add a mob (or your target) to the zone burn list (was `/addburn`). |
| `/addimmune` | — | Add current NPC target to the mez-immune list. |

## Pet & mount

| Command | Args | Description |
|---|---|---|
| `/kactl set MountOn` | `on\|off [save]` | Enable/disable the mount system (was `/mounton` / `/mountoff`). |

Pets are switched on and off with the `/peton on` / `/peton off` alias (see [Aliases](#aliases)) or the **Pet** checkbox on the Pet tab.

## Buffs & utility

| Command | Args | Description |
|---|---|---|
| `/buffgroup` | — | Force an immediate buff check. |
| `/campfire` | — | Place a fellowship campfire here through the Fellowship window (moves back to camp first with `ReturnToCamp`; kit `CampfireOn`, or 1 if off). See **[[AFK Tools]]**. |
| `/tbmanager` | `add\|remove [id]`, `reset`, `clear` | Manage the session's "too-buff" list of out-of-group characters (target or spawn ID). |
| `/addfriend` | — | Add current PC target to the Posse list. |
| `/mycmd` | `[args]` | Run your custom command (`[General] MyCmd`). |
| `/togglevariable` | `<Name> [on\|off\|value] [who]` | Set a setting for this session, using the `.mac`'s names (e.g. `MeleeOn`, `ChaseAssist`, `ReturnToCamp`, `PetOn`). `on`/`1` turns it on; `off`/`0` **or no value** turns it off, as in the `.mac`; a number is used as is. Side effects match the `.mac`: `ChaseAssist on [who]` stops returning to camp (and chases `who` if given); `ReturnToCamp on` sets a new camp where you stand; `TargetSwitchingOn` only stays on for the main assist. `/togglevariable waithere` stops chasing and returning to camp. Not saved. |
| `/changevarint` | `<Section> <Name> <value>` | Set a setting **and save it** to your config, e.g. `/changevarint Melee AssistAt 90`. `/changevarint <Name> <value>` sets it without saving. Group Watch takes `GroupWatchOn 1|20` (mode and percent), `GroupWatchPct 30` or `GroupWatchCheck cond3` / `FALSE`. |

## Aliases

At startup KissAssist creates the same `/alias` shortcuts as `kissassist.mac`, so they work on a fresh install too. Aliases are stored in `MacroQuest.ini` (`[Aliases]`) for the whole install, and they stay after KissAssist stops, as with the `.mac`. Only missing aliases, or ones whose text differs from the `.mac`'s, are written. Startup also removes the `.mac`'s old aliases (`/debug`, `/debugbuffs`, `/debugcombat`, `/debugcast`, `/debugchainpull`, `/debugheal`, `/debugmez`, `/debugmove`, `/debugpull`, `/debugrk`, `/dpsspam`), plus the `.mac`'s KissTell task-helper aliases (`/ktdoor`, `/kthail`, `/ktinvite`, `/ktsay`, `/kttarget`), which the Lua port doesn't support. Other aliases you've made are left alone.

Whatever you type after an alias is added to the end of the command, so `/assistat 95` runs `/changevarint Melee AssistAt 95`. Aliases that go through `/togglevariable` follow its rules: `on`/`1` turns the setting on, while `off`/`0` **or no value** turns it off. They are not saved. Aliases that go through `/changevarint <Section> <Name>` save to your config.

> **`/peton` and `/autofireon` with no value turn the setting OFF.** Use `/peton on` / `/peton off` and `/autofireon on` / `/autofireon off`. `/petoff` no longer exists. The **Pet** and **AutoFire** checkboxes switch these on and off and save them.

| Alias | Runs | Notes |
|---|---|---|
| `/afktoolson` | `/changevarint AFKTools AFKToolsOn` | |
| `/assistat` | `/changevarint Melee AssistAt` | e.g. `/assistat 95` |
| `/autofireon` | `/togglevariable AutoFireOn` | |
| `/autorezon` | `/togglevariable AutoRezOn` | |
| `/buffson` | `/togglevariable BuffsOn` | |
| `/camphere` | `/togglevariable ReturnToCamp` | `on` sets a new camp where you stand |
| `/campradius` | `/changevarint General CampRadius` | |
| `/chase` | `/togglevariable ChaseAssist` | `/chase on [who]` |
| `/chasedistance` | `/changevarint General ChaseDistance` | |
| `/chaseoff` | `/changevarint General ChaseAssist 0` | |
| `/chaseon` | `/changevarint General ChaseAssist 1` | |
| `/debugall` | `/debug all on log` | |
| `/dpsinterval` | `/changevarint DPS DPSInterval` | |
| `/dpsmeter` | `/togglevariable DPSMeter` | Not supported in the Lua port |
| `/dpson` | `/changevarint DPS DPSOn` | `0` off, `1` on, `2` any HP + wait for the spell cooldown; saved |
| `/dpsskip` | `/changevarint DPS DPSSkip` | |
| `/dpswrite` | `/togglevariable DPSWriteOn` | Not supported in the Lua port |
| `/healson` | `/changevarint Heals HealsOn` | |
| `/interrupton` | `/togglevariable CastingInterruptOn` | |
| `/katwistpause` | `/togglevariable TwistHold 1` | Bards: hold the twist |
| `/katwistresume` | `/togglevariable TwistHold 0` | Bards: resume the twist |
| `/ktdismount` | `/echo KTDismount` | Dismount and turn MountOn off |
| `/looton` | `/changevarint General LootOn` | Loot isn't ported; no effect |
| `/maxradius` | `/changevarint Pull MaxRadius` | |
| `/maxzrange` | `/changevarint Pull MaxZRange` | |
| `/medcombat` | `/togglevariable MedCombat` | |
| `/medstart` | `/changevarint General MedStart` | |
| `/meleedistance` | `/changevarint Melee MeleeDistance` | |
| `/meleeon` | `/togglevariable MeleeOn` | |
| `/mercassistat` | `/changevarint Merc MercAssistAt` | |
| `/mezon` | `/changevarint Mez MezOn` | |
| `/movewhenhit` | `/togglevariable MoveWhenHit` | Pet-tank roles: move away or back to camp when hit (see [[Pet]]) |
| `/pethold` | `/togglevariable PetHold` | |
| `/peton` | `/togglevariable PetOn` | |
| `/pettoyson` | `/togglevariable PetToysOn` | |
| `/pettoysplz` | `/echo PetToysPlease` | `/pettoysplz <petname>` asks for pet toys |
| `/rebuffon` | `/togglevariable RebuffOn` | |
| `/returntocamp` | `/togglevariable ReturnToCamp` | |
| `/rezallon` / `/rezalloff` | `/togglevariable AutoRezAll 1` / `0` | |
| `/scatteron` | `/togglevariable ScatterOn` | |
| `/setae`, `/setaggro`, `/setbuffs`, `/setburn`, `/setcure`, `/setdps`, `/setheals` | `/iniwrite <Section>` | |
| `/setbackoff` | `/backoff` | |
| `/targetswitch` | `/togglevariable TargetSwitchingOn` | MA only |
| `/trackme` | `/trackmedown` | |
| `/waithere` | `/togglevariable waithere` | Stop chasing and returning to camp |

## Spells

| Command | Args | Description |
|---|---|---|
| `/memmyspells` | `[set]` | Memorize spells from config into gem slots. |
| `/writespells` | — | Save currently memorized gems to config. |

## Charm (charm classes)

| Command | Args | Description |
|---|---|---|
| `/kactl charm` | `on\|off\|toggle [save]` | The charm system (was `/charmon`). |
| `/kactl charm keep` | `on\|off\|toggle [save]` | Charm-keep mode: re-charm when it breaks (was `/charmkeep`). |
| `/kactl charm set` | — | Record the current pet as the tracked charmed pet (was `/setcharmed`). |
| `/kactl charm reset` | — | Clear the recorded charmed pet (was `/resetcharmed`). |
| `/kactl list charmimmune add` | — | Add the current NPC target to the charm-immune list (was `/addcimmune`). |

## Bard (bards only)

| Command | Args | Description |
|---|---|---|
| `/kactl medley quiet` | `on\|off\|toggle` | MQ2Medley quiet mode (was `/kamedleyquiet`). |

See **[[Bard]]** for medley details.

## Testing (developers)

| Command | Args | Description |
|---|---|---|
| `/kactl test` | `<debug_cmds\|toggle_cmds\|camp_cmds\|switchma\|charm_cmds\|switchtarget\|recent\|all>` | Run integration tests (was `/katest`); the run starts on the next main-loop pass. |
