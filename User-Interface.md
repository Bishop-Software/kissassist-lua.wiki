# User Interface

KissAssist Lua includes an in-game ImGui control panel for almost every setting, so you rarely need to edit config by hand.

## Opening and closing

| Command | Action |
|---|---|
| `/kactl ui on\|off\|toggle` | Show or hide the window. |
| `/kactl ui mini on\|off\|toggle` | Switch between full and compact (mini) mode. |
| `/kactl ui on` | Open the settings UI. |

The window (**"KissAssist Lua"**) opens automatically at startup. It's dockable; click the **X** in the title bar to hide it. The `[-]` / `[+]` button in the corner toggles full vs. mini mode.

## Status panel

Always shown at the top:

- Combat state — **DEAD / PAUSED / BACKED OFF / FIGHTING / PULLING / RETURNING / MEDDING / HEALING PET / CHASING / IDLE** (color-coded). While chasing with no target, the **Target** row shows who is being chased.
- Experience and AA progress.
- Mana / Endurance percentages.
- Group member health.
- Charmed pet name (if any).
- **HOLD** while holding position (`/kactl hold`), **PULLS PAUSED** while a puller's pulls are paused (`/kactl pullhold`), and **Forced target:** name (ID) while a forced target is set (`/kactl target`), with a **Clear** button (`/kactl target clear`); shown only when set.
- A row of buttons: **Camp Here** / **Break Camp** (the group's camp), **Camp Off** / **Camp On** (this character's camp), **Chase Me**, **Stay Here**, **Burn Now** (only during a fight), **Buff Now** (a buff pass now, `/kactl buff now`; not during a fight or with a mob on XTarget), **Back Off** / **Resume** (`/kactl backoff on|off`), **Hold** / **Release** (`/kactl hold on|off`), **Pause Pulls** / **Resume Pulls** (puller roles only, `/kactl pullhold on|off`) and **Pause** / **Unpause** (`/kactl pause`).

## Tabs

| Tab | Sub-tabs | Highlights |
|---|---|---|
| **Combat** | Melee · DPS · Debuff · Burn · Aggro · AE | All combat rotations and toggles; spell/ability list editors with add/remove. **Burn** has a **Burn My Target** button (burns the mob you have targeted, `/kactl burn <id>`; **Burn Now** in the button row burns the current fight) and the zone's **Burn List** (the mobs **Burn Named** watches for, see [Zone lists](Pulling-and-Camp#zone-lists)). The bottom of **Melee** shows the current **Main Assist** and your role, with a **Switch MA** control (pick a group member or your pet and a role; **Broadcast** sends it to the group), see **[[Roles]]**. |
| **Healing** | Heals · Cures | **Heals** dropdown (`HealsOn` 0–4: Off / Self, MA and group / Self and group / Self and MA / Self only), Cures-on toggle and editable lists. **Rez Guild/Fellowship** rezzes guild and fellowship corpses out of combat. **XTarget Heals** (Off / Group + XTarget / XTarget only) and **XTarget Slots** set up healing people in Extended Target slots. |
| **Spells** | Spells · Buffs · GoM | Gem options (Check Stuck Gem, Casting Interrupt), **Write Current Gems** / **Mem Spells** buttons; buff list; Gift-of-Mana proc spells. |
| **Support** | Pet · Merc | Pet toggles (buffs, shrink, toys, suspend, hold, taunt-off, heal on med) and lists; merc settings. |
| **Pull** | — | Pull settings (pull method, ranges, arc, level filter, pause and respawn wait) and **Group Watch**. A status line shows **Pulling** or **Pulls held:** with each reason (Pull switched off, holding position (`/kactl hold`), medding, waiting for a group member to med, main assist not found, Pull Pause rest or condition, respawn wait, no camp, the pull ability not ready (with the recast seconds left, or "is not memorized" when the spell isn't in a gem), ...). Collapsible **Pull List** and **Ignore List** sections show and edit this zone's lists from `KissAssist_Info.ini` (see [Zone lists](Pulling-and-Camp#zone-lists)). A **No-Pull Areas** section edits this zone's five no-pull areas (`Y,X\|Range`, with **My Loc** and **Clear** buttons). |
| **Loot** | — | **Loot** toggle (`LootOn`) and a **Looter** dropdown (`LootWith`: Lootly or MQ2LootManager) with a one-line description of each. Switching looter takes effect at once: a running looter that KissAssist started is stopped. One you started yourself is resumed if it was paused and left running, with a warning (stop it yourself if you don't want both). Below, **Installed** and **Running** show the looter's state, and a status line says what KissAssist is doing with it: **Looting**, **Paused for the fight**, **Paused: Loot is off**, **Not running**, **Not installed**, or **Not managed** (Loot has been off all session, so a looter you run yourself is left alone). See [Looting](Configuration-Reference#looting-lootly). |
| **CC** † | Mez · Charm | Crowd-control config; each sub-tab is shown only for the relevant class. **Mez** has the zone's **Mez Immune List** and **Charm** its **Charm Immune List** (see [Zone lists](Pulling-and-Camp#zone-lists)). |
| **Config** | Settings · Conditions · AFK Tools | General settings, including **Return to Camp** and a chase picker: pick a group member (or **Other...** and type a name) and click **Chase** to follow that player (`/kactl mode chase <name>`); the condition builder; AFK / GM-detection tools. |
| **Bard** ‡ | OOC · Melee · Burn · GoM · Med | Bard medley sets and per-set song lists. |

† The **CC** tab appears only for mez/charm classes. ‡ The **Bard** tab appears only for the Bard class.

## Common controls

- **Combat → Melee:** Melee, Auto-Acquire Targets, Manual Target Swapping, Use MQ2Melee (with **MQ2Melee Stick**: Automatic / MQ2Melee INI stickcmd), AutoFire, LOS Check, Auto Hide (Rogue).
- **Spells → Spells:** Write Current Gems, Mem Spells.
- **Bard tab** (bard class): OOC / Melee / Burn / GoM / Med medley sub-tabs, per-set editable song lists, Start/Stop.
- **Camp buttons:** two toggles that follow this character's Return to Camp.
  - **Group:** **Camp Here** (`/kactl mode camp here group`: the whole group camps at your spot); while camping it reads **Break Camp** (`/kactl mode manual clear group`: camp off and cleared for the whole group).
  - **This character:** **Camp Off** (`/kactl mode manual`: stop returning to camp, keep the spot); while not camping it reads **Camp On** (`/kactl mode camp resume`: go back to that camp), greyed out when there's no camp to go back to.
  - Also **Chase Me** (`/kactl mode chase me others`: the rest of the group chases you) and **Stay Here** (`/kactl mode manual others`: the rest of the group stops where it is). Neither moves you.
- **Config → Settings → Return to Camp:** on goes back to the camp you had (`/kactl mode camp resume`), off stops returning to camp and keeps the spot; greyed out when there's no camp.
- **Burn Now** button — `/kactl burn`: burn the fight target now, turning burn mode on for the session first.
- **Back Off** button — `/kactl backoff on`; while backed off it turns orange and reads **Resume** (`/kactl backoff off`).
- **Hold** button — `/kactl hold on`: stay put but keep fighting (no camp return, chase, stick or pulls); while holding it turns orange and reads **Release** (`/kactl hold off`), and the status panel shows **HOLD**.
- **Pause Pulls** button (puller roles) — `/kactl pullhold on`: no new pull starts (a pull under way finishes); while paused it turns orange and reads **Resume Pulls** (`/kactl pullhold off`), and the status panel shows **PULLS PAUSED**. The Pull tab's **Pull** checkbox is the same switch.
- **Pause** button — `/kactl pause on`: all automation stops but the window and commands keep working; while paused it turns magenta and reads **Unpause** (`/kactl pause off`), and the combat state shows **PAUSED**.
- **Config → Settings → While Paused:** **Heal While Paused**, **Move While Paused** and **Warn on Aggro While Paused** (`HealWhilePaused`, `MoveWhilePaused`, `WarnAggroWhilePaused` in **[[Configuration Reference]]**).
- **Config → Settings → DanNet Relay for .mac Boxes:** also send announcements, camp/chase commands and buff info to `kissassist.mac` boxes over DanNet; off by default, needs MQ2DanNet (`DanNetOn` in **[[Configuration Reference]]**).
- **Config → Settings → Deprecated Command Notices:** name the `/kactl` form the first time a `kissassist.mac` command is used in a session (`LegacyCmdNotice` in **[[Configuration Reference]]**).
- **`[-]` in the list tables** (DPS, Burn, Aggro, AE, Debuff, Heals, Cures, Buffs, Pet Buffs, Pet Toys, GoM): removes the row and moves the rows below it up; a table's only row is emptied instead. Bard song sets work the same way, except that the only song is removed too. The Conditions table differs, because entries use conditions by number: see **[[Conditions]]**.
- **Numeric fields:** Camp Radius (1–1000), Chase Distance (1–500), Med Start % (1–100), Med Stop % (1–100).
- **Group Watch** (Pull tab): Off / Whole group / Healers only, with **Group Watch %** (1–100) and **Group Watch Cond** (dropdown: (none) or Cond1–CondN) shown when it's on. See `GroupWatchOn` in **[[Configuration Reference]]**.

## How changes apply

The panel and `/kactl` share one control layer, so a change made in either works the same way and the panel always shows the current value.

- **Settings** save to your INI and take effect at once, as `/kactl set <name> <value> save` would. Some refuse a value the same way the command does. For example, **XTarget Heals** won't turn on while Heals is off, and **Use MQ2Melee** reports "MQ2Melee plugin is not loaded" when the plugin is missing.
- **List editors** (DPS, Burn, Aggro, AE, Debuff, Heals, Cures, Buffs, Pet Buffs, Pet Toys, Conditions, GoM, gems) save each edit and reload the list the same way a restart would. Rez entries in Heals move to the rez list, group heals and heal thresholds are recalculated, and editing Heals resets the group-heal timers.
- **Buttons** (Burn Now, Buff Now, Back Off, Hold, Pause Pulls, Pause, Switch MA, the forced target's Clear) queue their command, which runs on the next pass of the main loop, a moment later.

## Related

- **[[Slash Commands]]** — the command equivalents.
- **[[Configuration Reference]]** — what each setting means.
