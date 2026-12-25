# Slash Commands

All commands KissAssist registers while running. Arguments in `[brackets]` are optional.

KissAssist has one command of its own, **`/kactl`**, plus the commands of `kissassist.mac`, which still work but are **deprecated**: the first time you use one in a session it prints a line naming its `/kactl` form. Turn those notices off with **Deprecated Command Notices** on the Settings tab (`[General] LegacyCmdNotice=0`), e.g. on boxes MQ2Boxr drives. See **[Deprecated](#deprecated-kissassistmac-compatibility)** for the full list.

## `/kactl`

`/kactl <verb> [args]` is the script-safe way to drive KissAssist:

- Every value is explicit: `on`, `off`, or `toggle` (flips it). A command with no value is rejected rather than guessed.
- Nothing is sent to the group unless you say `group` or `others`, and nothing is saved unless you say `save`.
- It prints nothing unless it fails or you add `verbose`.

Macros and plugins can read the state from the `${KissAssist}` TLO: `.Mode` (`manual`, `camp` or `chase`), `.Paused`, `.State`, `.Role`, `.MainAssist`, `.Target` (the forced target's spawn ID, `0` when none), `.Hold` (`TRUE` while holding), `.PullHold` (`TRUE` while pulls are paused), and `.LastResult` — the outcome of the last `/kactl`: `ok` or `error: <why>`.

### Control

| Command | Description |
|---|---|
| `/kactl pause on\|off\|toggle` | Pause all automation while the script keeps running. Pausing stops what's in progress (attack, MQ2Melee, stick, nav, moveto, the pet, the bard medley) and resets combat; while paused nothing fights, heals, buffs, pulls or moves, but commands, events and the window keep working. Pausing twice does nothing the second time. `HealWhilePaused`, `MoveWhilePaused` and `WarnAggroWhilePaused` in **[[Configuration Reference]]** keep parts running. Also the **Pause** / **Unpause** button, and the `paused` **[[Command Line Arguments]]** start paused. |
| `/kactl stop` | Stop KissAssist. |
| `/kactl ui on\|off\|toggle` | Show or hide the control panel. |
| `/kactl ui mini on\|off\|toggle` | Compact (mini) window. |
| `/kactl set <name> <value>\|toggle [save]` | Set any setting, by the `.mac`'s name or the INI key (e.g. `MeleeOn`, `AssistAt`, `ManualTargetMode`, `MountOn`, `CastingInterruptOn`, `PullRanking`); `save` writes it to your config. Side effects match the `.mac` (e.g. `TargetSwitchingOn` only stays on for the main assist). |
| `/kactl ini write` | Save the config now. |

### Camp & movement

| Command | Description |
|---|---|
| `/kactl mode manual [clear]` | No chasing, no returning to camp; a walk back already under way stops (a puller bringing a pulled mob back still finishes). The camp spot is kept (`clear` clears it). |
| `/kactl mode camp [here\|resume]` | Return to camp, no chasing. `here` (the default) sets a new camp at your spot; `resume` goes back to the camp you had (nothing if there's none). |
| `/kactl mode chase [<name>\|me]` | Chase `<name>` (no name: whoever you were chasing, else the main assist), no camp return. |
| … `group` | Also every kissassist-lua character in your group or raid (`camp here group`: they all camp at your spot). |
| … `others` | Only the rest of the group, not you (`manual others`: they stop where they are; `chase me others`: they chase you). |
| `/kactl pullarc <width> [dir]` | Only pull mobs within a `<width>`-degree arc around the camp, centred on `dir` (degrees, or `n` `ne` `e` `se` `s` `sw` `w` `nw`); no `dir` = the way you face. `0` turns it off. |
| `/kactl pullhold on\|off\|toggle` | Pause or resume pulling (puller roles). While paused no new pull starts; a pull already under way finishes. The same switch as the Pull tab's **Pull** checkbox and `/kactl set PullHold`. Not saved (`[Pull] PullHold` sets the start-up value). Also the **Pause Pulls** / **Resume Pulls** button; the status panel shows **PULLS PAUSED**. |
| `/kactl campfire` | Place a fellowship campfire here through the Fellowship window (moves back to camp first with `ReturnToCamp`; kit `CampfireOn`, or 1 if off). See **[[AFK Tools]]**. |

The status row's camp buttons (**Camp Here** / **Break Camp**, **Camp Off** / **Camp On**, **Chase Me**, **Stay Here**) run these.

### Combat

| Command | Description |
|---|---|
| `/kactl hold on\|off\|toggle` | (Status row: **Hold** / **Release**.) Stay put but keep fighting, e.g. while a script moves you. None of KissAssist's own movement: no return to camp (a walk back already under way stops), no chasing, no stick or closing on the mob, no repositioning, no pulling (a pull under way is dropped). Attacks, casts, heals and buffs carry on from where you stand; a spell with a cast time waits until you stop moving instead of stopping you. Turning it on drops KissAssist's stick; a nav or moveto is left alone (it may be the script's). Not saved; off at startup. The status panel shows **HOLD**. |
| `/kactl backoff on\|off\|toggle [wait]` | Back off: stop fighting (attack, MQ2Melee and stick off, combat reset) until resumed. `off wait` (main assist) gives you 3 seconds to target a new mob, which becomes the fight target. With ReturnToCamp, heads back to camp unless `wait`. Also the **Back Off** / **Resume** button. |
| `/kactl burn [<id>]` | Burn now on that spawn, the fight target, or your NPC target. Turns Burn on for the session first. Also the **Burn Now** button. Burn mode itself: `/kactl set BurnOn on\|off`. |
| `/kactl target <id>\|clear` | (The status panel shows it, with **Clear**.) Forced target: fight that NPC (or an NPC's pet) until it dies or despawns, you clear it, you zone or you die. It replaces your own pick (or the main assist's target) and isn't switched away from. The main assist engages it wherever it is, moving to it first (melee: to melee range; casters: only for line of sight), unless you're holding. Other characters still wait for **AssistAt**. No walk back to camp while it's alive. `clear` goes back to normal target picking. A PC, corpse or merc is refused; a bad ID changes nothing. The status panel shows **Forced target**. |
| `/kactl switch <id>` | Non-MA: switch to the target the main assist called. |
| `/kactl ma <name> [role] [group]` | Change the main assist and your role: yourself → `[role]` (default `tank`), your pet → `pettank`, anyone else → back to your starting role, with your INI settings restored. `group` sends it to the group too. See **[[Roles]]**. |
| `/kactl ignore <id>\|clear` | Ignore one spawn for this session (or clear that list). |
| `/kactl cast <spell> [<id>]` | Cast a spell by name on a target. |

### Lists

| Command | Description |
|---|---|
| `/kactl list pull add [mob]` | Add a mob (or your target) to the zone pull list. |
| `/kactl list ignore add [mob]` | Add a mob (or your target) to the zone ignore list. |
| `/kactl list burn add [mob]` | Add a mob (or your target) to the zone burn list. |
| `/kactl list mezimmune add` | Add your NPC target to the mez-immune list. |
| `/kactl list charmimmune add` | Add your NPC target to the charm-immune list. |
| `/kactl list <list> remove <mob>` | Take a mob off a zone list: `pull`, `ignore`, `burn`, `mezimmune` or `charmimmune` (the immune lists also drop that mob's session IDs). |
| `/kactl list pull first <mob> on\|off` | Mark or unmark a pull list entry to be pulled first with Pull Ranking (the `:` mark). |
| `/kactl list friend add` | Add your PC target to the Posse list. |
| `/kactl list toobuff add\|remove [<id>]`, `clear`, `reset` | The session's "too-buff" list of out-of-group characters to also buff (target or spawn ID); `reset` drops names no longer in the zone. |

### Buffs & spells

| Command | Description |
|---|---|
| `/kactl buff now` | Run a buff pass now, recasting group buffs already on you. Not during a fight or with a mob on XTarget; prints why when skipped. Also the **Buff Now** button. |
| `/kactl spells write` | Save the currently memorized gems to your config. |
| `/kactl spells mem [set]` | Memorize the spells from your config (or a named set) into the gems. |

### Charm (charm classes)

| Command | Description |
|---|---|
| `/kactl charm on\|off\|toggle [save]` | The charm system. |
| `/kactl charm keep on\|off\|toggle [save]` | Charm-keep mode: re-charm when it breaks. |
| `/kactl charm set` | Record the current pet as the tracked charmed pet. |
| `/kactl charm reset` | Clear the recorded charmed pet. |

### Bard (bards only)

| Command | Description |
|---|---|
| `/kactl medley quiet on\|off\|toggle` | MQ2Medley quiet mode. See **[[Bard]]**. |

### Info & debug

| Command | Description |
|---|---|
| `/kactl check [sections]` | Print the current config (role, MA, heals, DPS, pet, camp, …), then check the INI for spell, AA, disc, item and skill names this character can't use, as the `.mac` does. Checks `Buffs`, `DPS`, `Burn`, `Heals`, `AE`, `Cures`, `Pet`, `PetBuffs`, `GoM`, `Mez`, `Aggro` and `Pull` (PullWith); name some (e.g. `/kactl check Heals DPS`) to check just those. The same check runs at startup. |
| `/kactl info zone` | Show this zone's pull, ignore, and burn lists. |
| `/kactl info aggro` | Show XTarget, main assist, and group targeting info. |
| `/kactl debug <area>\|all on\|off\|toggle [log]` | Debug output for a subsystem (`bard`, `buffs`, `cast`, `chainp`, `charm`, `combat`, `comms`, `debuff`, `heals`, `merc`, `mez`, `move`, `pet`, `pull`, `rk`) or `all`; `log` also toggles logging to a file. |
| `/kactl debug dump` | Save recent activity to `logs/kissassist_<name>_<time>.log`: the latest debug messages of every subsystem (on or off) and the commands KissAssist sent. See **[[Troubleshooting]]**. |
| `/kactl parse <TLO>` | Print one MQ TLO's value; give it without `${}`, e.g. `/kactl parse Me.PctMana`. Doesn't evaluate comparisons or KissAssist variables. |
| `/kactl mycmd [command]` | Run your custom command (`[General] MyCmd`), or the one given. |
| `/kactl test <suite>\|all` | Developers: run the integration tests (`debug_cmds`, `toggle_cmds`, `camp_cmds`, `switchma`, `charm_cmds`, `switchtarget`, `recent`); the run starts on the next main-loop pass. |

Pets are switched on and off with `/kactl set PetOn on|off` (or the `/peton on` / `/peton off` alias) or the **Pet** checkbox on the Pet tab.

## Deprecated (kissassist.mac compatibility)

These are `kissassist.mac`'s own commands. They work as they do in the `.mac` — mixed groups, MQ2Boxr and the `.mac`'s aliases rely on them — but each prints a one-line notice the first time it's used in a session.

| Command | Use instead |
|---|---|
| `/togglevariable <Name> [on\|off\|value] [who]` | `/kactl set <Name> <value>` (camp and chase: `/kactl mode`). As in the `.mac`, **no value turns it off**, and it isn't saved; `/togglevariable waithere` stops chasing and returning to camp. |
| `/changevarint <Section> <Name> <value>` | `/kactl set <Name> <value> save`. `/changevarint <Name> <value>` sets without saving. Group Watch takes `GroupWatchOn 1|20` (mode and percent), `GroupWatchPct 30` or `GroupWatchCheck cond3` / `FALSE`. |
| `/makecamphere` | `/kactl mode camp here group` |
| `/stayhere` | `/kactl mode manual others` |
| `/chaseme` | `/kactl mode chase me others` |
| `/trackmedown [name]` | `/kactl mode chase <name>` (no name: `/kactl mode manual`) |
| `/setpullarc <width> [dir]` | `/kactl pullarc <width> [dir]` |
| `/setpullranking on\|off` | `/kactl set PullRanking on\|off` (puller roles; per session) |
| `/campfire` | `/kactl campfire` |
| `/burn [on\|off] [doburn\|<id>]` | `/kactl burn [<id>]`; burn mode: `/kactl set BurnOn on\|off` |
| `/backoff [on\|off] [1]` | `/kactl backoff on\|off\|toggle [wait]` (no argument toggles in the `.mac` form) |
| `/switchnow <id>` | `/kactl switch <id>` |
| `/switchma <name> [role] [1]` | `/kactl ma <name> [role] [group]` (the `.mac` form tells the group unless the 3rd arg is `1`) |
| `/kisscast <spell> [id]` | `/kactl cast <spell> [<id>]` |
| `/addpull [mob]`, `/addignore [mob]`, `/addimmune`, `/addfriend` | `/kactl list pull\|ignore add [mob]`, `/kactl list mezimmune add`, `/kactl list friend add` |
| `/addignore <id> 1` | `/kactl ignore <id>` |
| `/tbmanager add\|remove [id]`, `reset`, `clear` | `/kactl list toobuff ...` |
| `/buffgroup` | `/kactl buff now` |
| `/memmyspells [set]`, `/writespells` | `/kactl spells mem [set]`, `/kactl spells write` |
| `/iniwrite` | `/kactl ini write` |
| `/kasettings` | `/kactl ui on` |
| `/kisscheck [sections]` | `/kactl check [sections]` |
| `/zoneinfo`, `/aggroinfo` | `/kactl info zone`, `/kactl info aggro` |
| `/debug [area] [on\|off] [log]` | `/kactl debug <area>\|all on\|off\|toggle [log]` |
| `/parse <TLO>` | `/kactl parse <TLO>` |
| `/mycmd [args]` | `/kactl mycmd [command]` |

## Aliases

At startup KissAssist creates the same `/alias` shortcuts as `kissassist.mac`, so they work on a fresh install too. Aliases are stored in `MacroQuest.ini` (`[Aliases]`) for the whole install, and they stay after KissAssist stops, as with the `.mac`. Only missing aliases, or ones whose text differs from the `.mac`'s, are written. Startup also removes the `.mac`'s old aliases (`/debug`, `/debugbuffs`, `/debugcombat`, `/debugcast`, `/debugchainpull`, `/debugheal`, `/debugmez`, `/debugmove`, `/debugpull`, `/debugrk`, `/dpsspam`), plus the `.mac`'s KissTell task-helper aliases (`/ktdoor`, `/kthail`, `/ktinvite`, `/ktsay`, `/kttarget`), which the Lua port doesn't support. Other aliases you've made are left alone.

Whatever you type after an alias is added to the end of the command, so `/assistat 95` runs `/changevarint Melee AssistAt 95`. Aliases that go through `/togglevariable` follow its rules: `on`/`1` turns the setting on, while `off`/`0` **or no value** turns it off. They are not saved. Aliases that go through `/changevarint <Section> <Name>` save to your config. Since `/togglevariable` and `/changevarint` are deprecated, the first use of an alias in a session prints a notice naming the `/kactl` form for that setting (e.g. `/camphere` → `/kactl mode camp here`); see **Deprecated** below.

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
| `/looton` | `/changevarint General LootOn` | `1`: start Lootly and pause it in fights; `0`: pause it. See [[Configuration Reference]] |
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
