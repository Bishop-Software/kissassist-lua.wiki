# Configuration Reference

Every config section, what it controls, and the feature that reads it. For the syntax used inside spell/ability list entries (the `Spell|Threshold|Target|Condition` pipes), see **[[Slot Entry Formats]]**.

> Sections live in your `KissAssist_<Character>.ini` (migrated to a `.lua` file on first run — see **[[Configuration]]**).

## Section overview

| Section | Feature | Controls |
|---|---|---|
| `[General]` | global | Role, camp, movement, comms, med, loot, and misc toggles |
| `[SpellSets]` | spell loadout | Misc-gem slot (`MiscGem`), spell-set loading |
| `[Spells]` | casting | Gem loadout (`Gem1`…`GemN`), `CastingInterruptOn`, `CheckStuckGem` |
| `[Melee]` | combat | `AssistAt`, `MeleeOn`, `FaceMobOn`, `StickHow`, `AutoFireOn`, `TargetSwitchingOn` |
| `[DPS]` | combat | DPS rotation list (see threshold rule below) |
| `[Debuff]` | debuffing | Debuff rotation (separate from DPS) — see **[[Debuffing]]** |
| `[Burn]` | combat | Burn rotation, `BurnAllNamed` (0/1/2), `UseTribute` |
| `[Aggro]` | combat | Taunt rotation, `AggroOn` |
| `[GoM]` | combat | Gift-of-Mana proc spells |
| `[Heals]` | healing | Heal list, `HealsOn` (0–4), `AutoRezOn`, `XTarHeal` |
| `[Cures]` | healing | Cure list, `CuresOn` (0–3) |
| `[Buffs]` | buffs | Self/group buff list, `BuffsOn`, `RebuffOn`, `CheckBuffsTimer` |
| `[Pet]` | pet | Summon, buffs, toys, combat, suspend |
| `[AE]` | crowd control | AE rotation, `AEOn`, `AERadius` |
| `[Mez]` | crowd control | `MezOn` (0–3), level range, stop-HP, mez spells |
| `[Charm]` | crowd control | Charm config (class-gated DRU/ENC/NEC/BRD) |
| `[Pull]` | pulling | `PullWith`, `PullRange`, `MaxRadius`, `ChainPull`, arc, level filter |
| `[PullAdvanced]` | pulling | `PullLocsOn` (no-pull areas on/off; the areas are per zone in `KissAssist_Info.ini`) |
| `[KConditions]` | conditions | TLO expression strings `Cond1`…`CondN` referenced by `\|condN` in list entries |
| `[StartupCommands]` | startup | `CommandSize`, `Command1`…`CommandN`: commands run once at startup; also sets the window title |
| `[AFKTools]` | AFK safety | GM detection, stranger watch, death actions, `ClickBacktoCamp` (see **[[AFK Tools]]**) |
| `[Merc]` | mercenary | `MercOn`, `MercAssistAt` |

## Notes on key settings

### Combat
- **`AssistAt`** — HP% of the MA's target at which DPS engages. Also settable via `assistat` on the command line.
- **`MeleeOn`** — whether this character melees at all.
- **`UseMQ2Melee`** (Combat tab: **Use MQ2Melee**, **MQ2Melee Stick**) — `0` off, `1` let MQ2Melee fight and stick on its own, `2` MQ2Melee with the stickcmd from its INI. Needs the MQ2Melee plugin loaded (KissAssist doesn't load it). With `0` and the plugin loaded, KissAssist turns MQ2Melee's melee off so it doesn't fight on its own.
- **`StickHow`** (Combat tab: **Stick How**) — how MQ2MoveUtils positions you on the mob (default `snaproll`). `auto` or `0` picks a stick by role; `I` turns sticking off. See **[[Combat and DPS]]**.
- **`TargetSwitchingOn`** — let the MA auto-acquire the next/new hostile target (roll to the next mob on a kill, accept a new target mid-fight). UI toggle: **Auto-Acquire Targets**. Pairs with Manual Target Swapping (`/kactl set ManualTargetMode`) — see **[[Combat and DPS]]**.

### DPS / Burn / Aggro / Debuff lists
- Entries follow the pipe format in **[[Slot Entry Formats]]**.
- Debuffs live in the dedicated `[Debuff]` section — see **[[Debuffing]]**. The old convention of marking a `[DPS]` entry as a debuff with an **HP threshold ≥ 101** is migrated: on first load those entries are moved from `[DPS]` to `[Debuff]`.
- A `[DPS]` entry with an HP threshold of `0` (or none) is skipped; the rest of the list still runs.
- **`DPSOn`** (`[DPS]`, Combat tab: **DPS** combo) — `0` off; `1` each entry from its HP threshold, gem spells on the global cooldown skipped for now; `2` any HP, and wait out the global spell cooldown to keep strict priority order. See **[[Combat and DPS]]**.
- **`BurnAllNamed`** — `0` off, `1`/`2` escalate burn behavior on named mobs.

### Healing
- **`HealsOn`** (Healing tab: **Heals**) — `0` off, `1` self + MA + group, `2` self + group (MA left to the MA heals), `3` self + MA, `4` self only. See **[[Healing and Cures]]**.
- **`CuresOn`** — integer 0–3 selecting cure scope.
- **`XTarHeal`** (Healing tab: **XTarget Heals**) — `0` off, `1` heal the group and the XTarget slots, `2` heal the XTarget slots only (default `0`). **`XTarHealList`** picks the slots: `5|6|7`, `all`/`auto` (every slot not set to Auto Hater) or `autopc` (Specific PC slots). See **[[Healing and Cures]]**.
- **`AutoRezOn`** — rez dead group members with your `[Heals]` rez entries: `0` off, `1` on, `2` only out of combat. Accepting rezzes cast on *you* is `RezAcceptOn` (`[General]`, below).
- **`RezGuildFellowship`** (Heals tab: **Rez Guild/Fellowship**) — out of combat, also rez nearby guild and fellowship members' corpses (default `1`). Lua-only; the mac always does this. See **[[Healing and Cures]]**.

### Buffs
- **`BuffsOn`**, **`RebuffOn`**, **`CheckBuffsTimer`** — enable buffing, allow rebuffing, and how often to re-check. `BuffsOn=2` also buffs group members' pets (see **[[Buffs]]**).
- Buff entries use target tags like `|me`, `|pet`, `|ma`, `|mgb`. See **[[Slot Entry Formats]]**.

### Bard
- **`MedMedley`** (`[General]`, default `med`) — Lua port only. The MQ2Medley set a bard sings while medding; it replaces the macro's `TwistMed`. No songs in the set means sit in silence. See **[[Bard]]**.

### Pet
- **`PetForceHealOnMed`** (Pet tab: **Heal on Med**) — a `pullerpettank` / `hunterpettank` heals its pet up to `MedStop` before every pull, not only when it drops to 50% (default `0`). See **[[Pet]]**.
- **`MoveWhenHit`** (Pet tab: **Move When Hit**) — a pet-tank role that gets hit steps away from the mob, or goes back to camp when it's out of camp with Return to Camp on (default `0`). See **[[Pet]]**.

### Pulling
- **`PullWith`** — `Melee`, `Pet`, a spell/disc/AA/clicky item name, or `Bow|Arrow` for ranged. Sets the pull range (see **[[Pulling and Camp]]**).
- **`PullRadiusToUse`** — percent of the pull method's range to use (default `90`).
- **`PullMeleeStick`** — `1` makes melee pulls `/stick` to the mob (default `0`).
- **`MaxRadius`** — how far from camp to look for pulls. (`PullRange` is worked out from `PullWith`; a saved value is only a fallback.)
- **`ChainPull`** (`puller` role only) — keep a steady stream of incoming mobs: while the group fights a mob, once it drops below `ChainPullHP` the puller goes for the next one, as long as the main assist is in camp, no other mob is in camp or incoming, the current mob isn't named or on the puller, and the puller has under 50% aggro. Between checks the puller DPSes as normal. Other roles ignore this setting.
- **`ChainPullHP`** (Pull tab: **Chain Pull HP %**, shown when Chain Pull is on) — while chain pulling, the next mob is pulled once the current one is below this HP % (default `90`).
- **`PullLevel`** (Pull tab: **Pull Level**) — which mob levels to pull: `min|max` (fixed), `min|max|linked` (moves up one level each time you level), `auto` (your level -5 to +2, recalculated on level up), or `0|0` for any level (default). An invalid range resets to any level.
- **`PullPause`** (Pull tab: **Pull Pause**) — `X|Y`: pull for X minutes, then stop pulling for Y minutes (sitting to med if `MedOn`); the X-minute count restarts if nothing is pulled for Y minutes. Add `|condN` (e.g. `30|2|cond5`, or `0|0|cond5` for the condition alone) to hold pulls while condition N is true. `0` turns it off. The default is `30|2`, as in the `.mac`. The Pull tab counts down a rest.
- **`PullWait`** (Pull tab: **Pull Wait (s)**) — seconds to wait for respawns when nothing is left to pull (default `5`; `0` = keep looking). Heals, buffs and combat keep running during the wait, and a mob aggroing ends it early. The Pull tab counts down the wait.
- **`PullRoleToggle`** (Pull tab: **Group Puller Role**, pullerpettank only) — `1`: while you lead the group and have a merc in it, take the EQ group Puller role for a pull of a mob outside camp, and drop it again back in camp. If you aren't the group leader at startup, a warning is printed and the option is turned off.
- **`GroupWatchOn`** (`[General]`, Pull tab: **Group Watch** / **Group Watch %**) — hold pulls while a group member is low: `1` watches everyone (mana, or endurance for BER/MNK/ROG/WAR; BST/PAL/RNG/SHD on both), `2` only clerics, druids and shamans, `0` off (default). Add the trigger percent as `1|20` (default `20`). A member at or below it holds pulls until they're back to 90%; you sit to med meanwhile, and puller roles tell the group. Non-tank roles also pause (only fighting) while the main assist can't be found in the camp zone. While chain pulling, a dead group member holds pulls too. Change it live with `/kactl set GroupWatchOn 1|30 save`.
- **`GroupWatchCheck`** (`[General]`, Pull tab: **Group Watch Cond**) — `condN` also holds pulls while condition N is true (needs Conditions on); `FALSE` = off (default). The hold lets go when a mob is on you and `MedCombat` is off.
- **`PullLocsOn`** (`[PullAdvanced]`, Pull tab: **No-Pull Areas**) — `1` skips mobs inside this zone's no-pull areas: `PullLocs1`–`5` in the zone section of `KissAssist_Info.ini`, each `Y,X|Range`. Edit them in the Pull tab's **No-Pull Areas** section. See **[[Pulling and Camp]]**.

### Crowd control
- **`MezOn`** (0–3) and **`AEOn`** control single and AE mez. Class-gated. See **[[Crowd Control]]**.

### Conditions
- `[KConditions]` holds named TLO expressions (`Cond1`, `Cond2`, …). Reference one from any list entry with `|condN`. See **[[Conditions]]**.

### Startup commands and window title
- **`[StartupCommands]`** — commands run once when KissAssist starts, in order, half a second apart. They run after KissAssist's own commands are registered, so lines like `/kactl set BurnOn off` or `/kactl set MeleeOn off` work. `CommandSize` is how many lines to read. Empty and `null` lines are skipped. Section and keys are the same as the `.mac`'s, and a `.mac` INI's section is brought across when it's migrated (characters already migrated get it copied in once from the INI or its `.ini.bak`).
  ```ini
  [StartupCommands]
  CommandSize=3
  Command1=/plugin mq2melee
  Command2=/burn off|cond3
  Command3=/noparse /varset WinTitleText ${Me.Name} (${Me.Class.ShortName})
  ```
  In the migrated `.lua` file the lines are a list: `StartupCommands = { CommandSize = '3', Command = { '/plugin mq2melee', ... } }`.
- **`|condN`** at the end of a line runs it only while condition N is true (needs Conditions on). The suffix is removed before the command runs. See **[[Conditions]]**.
- **Window title** — KissAssist sets the EverQuest window title at startup and after every zone, as the `.mac` does. The default is `${Me.Name} (Lvl:${Me.Level} ${Zone.ShortName})`, e.g. `Name (Lvl:115 poknowledge)`. To change it, add a startup line `/noparse /varset WinTitleText <expression>`; it applies straight away. `/varset WinTitleText null` leaves the window title alone.
- Other `/varset <Name> <value>` lines set that `.mac` variable for the session through `/togglevariable` (`/varset` itself only works while a macro is running).

### Rez accept, invites, trades
- **`RezAcceptOn`** (`[General]`, default `1|90`) — at startup KissAssist sets up MQ2Rez to accept rezzes cast on you, as the `.mac` does. `1|90` turns accepting on, turns rez looting off, and only accepts rezzes of 90% or more. `1` alone accepts without changing the percent. `0` turns accepting off. These are MQ2Rez's own settings, so they stay after KissAssist stops. If MQ2Rez isn't loaded, a warning is printed instead.
- **`CampfireOn`** (`[General]`, Config → AFK Tools: **Place Campfire at Camp**) — out of combat and in camp, place a fellowship campfire when 3+ fellowship members are within 50; the value is the campsite kit entry (`1` = first). `0` off (default). See **[[AFK Tools]]**.
- **`AcceptInvitesOn`** (`[General]`, default `1`) — accept group invites from anyone. Change it for the session with `/kactl set AcceptInvitesOn off`.
- **Trades** are always accepted once the other side clicks Trade, as in the `.mac`; there's no setting for this. Nothing is accepted while an item is on your cursor.
- Invites and trades are handled out of combat only, unless you're chain pulling. See **[[AFK Tools]]**.

### Looting (Lootly)
The `.mac`'s corpse looting (`Ninjadvloot.inc`) isn't ported. Instead, KissAssist works with **[Lootly](https://github.com/Bishop-Software/lootly)**, a separate script that loots through EverQuest's Advanced Loot window. Lootly's own settings, loot file and commands are unchanged; see its README.
- **`LootOn`** (`[General]`, default `0` in a new INI) — `1`: KissAssist manages Lootly.
  - If Lootly is installed (`lua/lootly`) but not running, KissAssist starts it with `/lua run lootly`. It tries once; if Lootly exits (for example, because MQ2DanNet isn't loaded, which Lootly needs), KissAssist doesn't keep restarting it. It also doesn't restart a Lootly you stop with `/lua stop lootly`. Turn `LootOn` off and on to let it try again.
  - Lootly is paused (`/lootly off`) while you fight and turned back on (`/lootly on`) when the fight ends, so it doesn't loot mid-fight. If Lootly is restarted during a fight, it's paused again straight away.
  - Turning `LootOn` off during a session (`/kactl set LootOn off` or `/looton 0`) pauses Lootly without stopping it.
  - When KissAssist stops, Lootly is left on.
- With `LootOn=0` all session, KissAssist doesn't touch Lootly: run it yourself with `/lua run lootly` and it loots as usual, fights included.
- If Lootly isn't installed, `LootOn` does nothing.
- **`LootWith`** (`[General]`, default `lootly`) — Lua port only. Which looter `LootOn` manages; case is ignored. `lootly` (the Lua script above) or `mq2lootmanager` (the MQ2LootManager plugin, which follows EQ's own Advanced Loot Always Need/Greed and Never settings: KissAssist loads it with `/plugin MQ2LootManager load` and pauses it with `/lootmanager pause on|off`; the start, fight-pause and shutdown rules above apply the same way). An unknown name prints a warning at startup and turns this feature off. It can be changed during a session from the **Loot** tab or with `/kactl set LootWith <name>`: a running looter that KissAssist started is stopped (`/lua stop lootly` or `/plugin MQ2LootManager unload`). One you started yourself is resumed if it was paused, left running, and a warning says so. The new one is started if `LootOn` is on.

### Pause (`/kactl pause`)
Lua port only; the `.mac` has no equivalent. All three are `[General]`, `0` off (default) or `1` on, and are also on **Config → Settings → While Paused**. See `/kactl pause` in **[[Slash Commands]]**.
- **`HealWhilePaused`** — keep curing and healing while paused.
- **`MoveWhilePaused`** — keep returning to camp (with ReturnToCamp) and chasing (with ChaseAssist) while paused. It won't start a pull on the way back.
- **`WarnAggroWhilePaused`** — while paused, print a warning and `/beep` when something is on your XTarget as a hater, at most every 10 seconds.

### Deprecated command notices
Lua port only. **`LegacyCmdNotice`** (`[General]`, default `1`; **Config → Settings → Deprecated Command Notices**) — the first time a `kissassist.mac` command (`/burn`, `/backoff`, `/camphere`, ...) is used in a session, print a line naming its `/kactl` form. `0` turns that off, e.g. on boxes MQ2Boxr or another macro drives. See **[[Slash Commands]]**.

### Chat relay
- **`ChatRelay`** (`[General]`) — pass guild and/or fellowship chat to your other KissAssist characters: `1` guild, `2` fellowship, `3` both, `0` off (default). Sent over Lua actors, so only Lua KissAssist characters receive it (not `.mac` ones); no EQBC or DanNet needed. Each receiving character prints relayed lines in purple as `<Name> tells Guild: <text>`, except characters in that same guild or fellowship, who already see them. When several boxes relay the same line it prints once.

### DanNet relay for .mac boxes
- **`DanNetOn`** (`[General]`, default `0`; **Config → Settings → DanNet Relay for .mac Boxes**, or `/kactl set DanNetOn on|off [save]`) — for groups that also run `kissassist.mac` boxes. Lua KissAssist characters talk to each other over Lua actors either way; with `DanNetOn=1` they also send to `.mac` boxes over DanNet: announcements (`/dgtell all`), camp/chase commands (`/dgge`), the `KissAssist_Buffs.ini` buff list and pet buff queries. Needs MQ2DanNet: it can't be turned on while the plugin isn't loaded. Takes effect at once.

## Related

- **[[Slot Entry Formats]]** — the pipe syntax for list entries.
- **[[Configuration]]** — file locations and migration.
