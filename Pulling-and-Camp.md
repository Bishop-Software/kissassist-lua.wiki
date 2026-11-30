# Pulling and Camp

Setting a camp, returning to it, and chain-pulling mobs.

## Camp

A camp is the anchor point the group fights at and returns to.

| Command | Action |
|---|---|
| `/kactl mode camp here group` | Set camp at your current spot, for you and every kissassist-lua character in your group (they all camp at your spot). Was `/makecamphere`. |
| `/kactl mode manual others` | The rest of the group stops where it is: no chasing, no returning to camp. You aren't changed (as in the `.mac`). Was `/stayhere`. |
| `/kactl mode manual` | Stop returning to camp (and chasing), this character only. The camp spot is kept, so `/kactl mode camp resume` can go back to it. |
| `/kactl mode manual clear group` | Break camp for the group: camp off and the spot cleared on you and every kissassist-lua character in your group or raid. |
| `/kactl mode camp resume` | Go back to the camp you had (this character only). Does nothing if there's no camp. Add `group` to send every character back to its own camp. |

- **Camp radius** (how far you'll chase before returning) is set in the UI / `[General]`.
- After combat, characters walk back to camp. Pullers pull mobs back to it.
- Turning camp off (`/kactl mode manual`, **Camp Off**, **Stay Here** on the others, or switching to chase) also stops a walk back that's already under way, so a script's own movement isn't fought; the `.mac` finished the walk. A forced return still finishes: a puller bringing a pulled mob back, or the walk back to fight a mob in camp or after summoning a corpse.
- A puller that turns its own camp off (`/kactl mode manual`, or **Camp Off**) keeps pulling around the old camp but no longer walks back to it. To stop pulling, break camp (`/kactl mode manual clear group`; no camp means no pulls) or switch Pull off.
- See **[[Slash Commands]]** → `/kactl` for every mode form.

### Hold position

`/kactl hold on` (or the status row's **Hold** button) keeps a character where it is without pausing it: no walking back to camp (a walk back already under way stops, which the `.mac` never did), no chasing, no closing on the mob, no pulling. It still fights, casts and heals from where it stands, and a spell with a cast time waits until you stop moving rather than stopping you. Meant for scripts that move a character themselves (e.g. a scripted walk in a mission). `/kactl hold off` lets it move again; camp and chase settings are unchanged. See **[[Slash Commands]]**.

A forced target (`/kactl target <id>`) also keeps a character from walking back to camp until that mob is dead or cleared.

## Chase

Instead of a fixed camp, the group can follow a player:

| Command | Action |
|---|---|
| `/kactl mode chase me others` | The rest of the group chases you (and stops returning to camp). You aren't changed. Was `/chaseme`. |
| `/kactl mode chase <name>` | Chase a named player (`/kactl mode manual` stops). Was `/trackmedown`. In the UI: Config → Settings, the name picker (group members, or **Other...** to type a name) and **Chase**. |

Chase settings in `[General]`:

- **`ChaseAssist`** — `0` off, `1` chase but stop moving while fighting near the chase target, `2` keep chasing during fights.
- **`ChaseDistance`** — how close to stay to the chase target (default 25). Also on the Settings tab.
- **`WhoToChase`** — who to follow. If empty, KissAssist chases the main assist, as the `.mac` does.

Camp, stay and chase commands sent to the group (the `group` / `others` forms of `/kactl mode`, and the `.mac`'s `/makecamphere`, `/stayhere`, `/chaseme`) are only obeyed when they come from a member of your own group or raid, so separate groups boxed on one machine don't move each other.

## Pulling

Puller roles (`puller`, `pullertank`, `pullerpettank`, `hunter`, `hunterpettank`) bring mobs to camp. **A camp must be set first** — KissAssist reminds you at startup if it isn't.

Configured under `[Pull]`:

- **`PullWith`** — the method to pull with: `Melee`, `Pet`, a spell, disc, AA or clicky item name, or a ranged weapon and its ammo as `Bow|Arrow` (a throwing item works too, e.g. `Dagger|Dagger`). For a `Bow|Arrow` pull the bow and ammo can be in your bags: the puller swaps them into the ranged and ammo slots for the pull, then puts back whatever was in those slots when KissAssist started. If a ranged pull gets "You cannot see your target.", the puller faces the mob, waits a second and fires again. The pull range is worked out from it: 15 for Melee, 185 for Pet, otherwise the spell/AA/item range (bow + arrow range for bows). The Pull tab shows the current range next to Pull With. A melee pull keeps closing in and swinging until the mob aggros or takes damage; if it never engages before the pull times out, the puller gives up and returns. The puller only looks for a mob once the `PullWith` ability is ready, so a spell with a long recast (especially one that's also in your DPS list and gets cast at the end of fights) means a wait after each kill; the Pull tab shows `<spell> not ready (Ns)` while it counts down. Pick a short-recast spell to pull with, and make sure it's memorized: a spell that isn't in a gem never gets ready, and the Pull tab says `is not memorized`.
- **`PullMeleeStick`** (Pull tab: **Melee Pull Stick**) — melee pulls use `/stick` to close in as well as `/moveto`.

**After a pull** the puller runs back to camp and waits (up to 45 seconds) for the mob: a `pullertank` until the mob is in melee range of camp, a `puller` until it reaches camp or the main assist, and a `pullerpettank` sends its pet once the mob is within pet attack range. A `pullertank` or `pullerpettank` that gets hit in camp while waiting stops waiting and fights ("I got hit by >>mob<< ID: N while waiting for mob."); if the nearest mob in camp isn't the one it pulled, it drops its target so it picks up the one in camp. If a pull doesn't land (a resist, "You cannot see your target.", the ability not ready), the puller stays where it is and tries again, moving closer when the mob is out of sight, until the pull timer (about 25 seconds, longer while it's still moving) runs out. If the mob loses interest, or a pull has to be abandoned because the mob can't be reached or the timer ran out, that mob is added to the pull ignore list and isn't pulled again for up to 5 minutes (the list is cleared every 5 minutes). It is still fought if it reaches camp.
- **`PullRadiusToUse`** (Pull tab: **Pull Range %**) — percent of the spell/AA/item range to pull from (default `90`).
- **`MaxRadius`** — search distance for pull targets around camp.
- **How the puller moves** is picked automatically, as in the `.mac`: with the **MQ2Nav** plugin loaded and a mesh for the zone, pulls use nav and any mob with a nav path inside `MaxRadius` can be pulled; without a mesh, only mobs in line of sight from the puller are pulled. The choice is printed at startup ("PULL: Using MQ2Nav to Pull with …") and made again after zoning. Non-puller roles use nav the same way for camp and chase movement.
- **`ChainPull`** (`puller` role only) — keep a steady stream of incoming mobs: while the group fights a mob, once it drops below `ChainPullHP` the puller goes for the next one, as long as the main assist is in camp, no other mob is in camp or incoming, the current mob isn't named or on the puller, and the puller has under 50% aggro. Between checks the puller DPSes as normal. Other roles ignore this setting.
- **`ChainPullHP`** (Pull tab: **Chain Pull HP %**, shown when Chain Pull is on) — while chain pulling, the next mob is pulled once the current one is below this HP % (default `90`).
- **`PullLevel`** (Pull tab: **Pull Level**) — which mob levels to pull: `min|max` (fixed), `min|max|linked` (moves up one level each time you level), `auto` (your level -5 to +2, recalculated on level up), or `0|0` for any level (default). An invalid range resets to any level.
- **`PullPause`** (Pull tab: **Pull Pause**) — `X|Y`: pull for X minutes, then stop pulling for Y minutes (sitting to med if `MedOn`); the X-minute count restarts if nothing is pulled for Y minutes. Add `|condN` (e.g. `30|2|cond5`, or `0|0|cond5` for the condition alone) to hold pulls while condition N is true. `0` turns it off. The default is `30|2`, as in the `.mac`. The Pull tab counts down a rest.
- **`PullRoleToggle`** (Pull tab: **Group Puller Role**, pullerpettank only) — `1`: while you lead the group and have a merc in it, take the EQ group Puller role for a pull of a mob outside camp, and drop it again back in camp. If you aren't the group leader at startup, a warning is printed and the option is turned off.
- **Solo puller with a merc tank** (automatic, no setting) — a `puller` grouped only with its merc, started with the merc as main assist, takes the EQ group Puller role at the start of each pull so the merc stays in camp, and drops it when the mob reaches you (within `MeleeDistance`) so the merc tanks it.
- **`PullWait`** (Pull tab: **Pull Wait (s)**) — seconds to wait for respawns when nothing is left to pull (default `5`; `0` = keep looking). The puller sits to med during the wait if `MedOn` is set; heals, buffs and combat keep running, and a mob aggroing ends the wait early. The Pull tab counts down the wait. A pull is only started once the `PullWith` spell/AA/disc/item (or ranged attack) is ready.
- **Low health** — a `puller`, `pullerpettank`, `hunter` or `hunterpettank` at or below 50% health stops pulling and prints "Medding to 100% health". With ReturnToCamp it goes back to camp first, then sits until its health reaches `MedStop` (needs `MedOn`). The Pull tab shows "medding (HP x% -> 100%)". A mob attacking ends it.
- **Pull ranking** (`/kactl set PullRanking on`, Pull tab: **Pull Ranking**) — pull the zone's `MobsToPull` entries marked with `:` first (e.g. `MobsToPull=:a gnoll shaman,a gnoll pup`; the **first** checkbox in [Zone lists](#zone-lists) sets the mark). A marked mob anywhere in `MaxRadius` is pulled before closer unmarked ones; the unmarked entries are pulled after them, or any mob if every entry is marked. Ranking is per session and always starts off, as in the `.mac`; with it off the `:` marks are ignored. It won't turn on if no entry is marked.
- **`PullArcWidth`** — only pull mobs inside an arc of this many degrees around the camp (`0` = all directions). Puller roles aim the arc the way the character faces at startup; `/kactl pullarc` or the Pull tab's **Aim Here** button re-aims it. The Pull tab shows the arc's current edges.

| Command | Action |
|---|---|
| `/kactl pullhold on\|off\|toggle` | Pause or resume pulling. Only stops the next pull; one under way finishes. Same switch as the Pull tab's **Pull** checkbox and the status row's **Pause Pulls** / **Resume Pulls** button; not saved. |
| `/kactl pullarc <width> [dir]` | Limit pulling to an arc centred on `dir` (degrees or `n`/`ne`/`e`/…); no `dir` = the way you face. `0` turns it off. |
| `/kactl set PullRanking on\|off` | Pull `:`-marked `MobsToPull` entries first. Puller roles only; not saved. |
| `/kactl list pull add [mob]` | Add a mob (or your target) to the zone pull list. |
| `/kactl list ignore add [mob]` | Add a mob (or your target) to the zone ignore list. `/kactl ignore <spawnID>` ignores one spawn for this session. |
| `/kactl list burn add [mob]` | Add a mob (or your target) to the zone burn list. |
| `/kactl list <list> remove <mob>` | Take a mob off a zone list (`pull`, `ignore`, `burn`, `mezimmune`, `charmimmune`). |
| `/kactl list pull first <mob> on\|off` | Mark or unmark a pull list entry to be pulled first (the `:` mark Pull Ranking uses). |
| `/kactl info zone` | Show the current zone's pull/ignore/burn lists. |

### Zone lists

Each zone has five mob lists in its section of `KissAssist_Info.ini`, shared by every character (and `.mac` character) in the zone: `MobsToPull`, `MobsToIgnore`, `MezImmune`, `MobsToBurn` and `CharmImmune`. Names are separated by commas; matching ignores case.

Each list is a collapsible section on the tab it belongs to: **Pull List** and **Ignore List** on the Pull tab, **Mez Immune List** on CC → Mez, **Charm Immune List** on CC → Charm, and **Burn List** on Combat → Burn (under **Burn Named**). Each list has:

- an **x** next to every entry: click it, then **Remove?**, to take the mob off the list. The `.mac` has no way to remove one; here it's `/kactl list <list> remove <mob>`.
- **Add Target**, plus a name box and **Add** for the pull, ignore and burn lists.
- on the pull list, a **first** checkbox per mob: the `:` mark that **Pull ranking** (above) pulls first.
- on the ignore list, the spawn IDs ignored for this session (`/kactl ignore <spawnID>`) with a **Clear** button.
- on the charm immune list, the spawn IDs found immune this session as well as the saved names; removing a name also clears its IDs.

Changes are saved to `KissAssist_Info.ini` at once and take effect without a restart. A list left empty is written as `all` (pull) or `null` (the others).

The `.mac` fills a new zone's lists with a help sentence ("List up to 25 mobs. Use full names i.e. a green snake,... or NULL"). kissassist-lua doesn't read it as mob names: when it loads a zone it replaces the sentence with any names added after it, or with `NULL` (`all` for the pull list). The `.mac` only writes the sentence when the key is missing, so it doesn't come back.

### Map circles

With the **MQ2Map** plugin loaded, a puller draws its radii on the map the first time it is in camp: **PullRadius** and **SpellRadius** show `MaxRadius` (the search area), **CampRadius** the camp radius, and **CastRadius** (which moves with you) the pull range. `/kactl mode camp here group` redraws them around the new camp. MQ2Map saves these filters, so to hide one set it to 0, e.g. `/mapfilter PullRadius 0`.

With a pull arc set (`PullArcWidth` above 0), a puller also marks the arc's two edges on the map: a dotted line of four small orange markers from the camp out to `MaxRadius` along each edge, the outer ones labelled **Pull arc L** and **Pull arc R**. With the PullRadius circle they outline the area mobs are pulled from. They're redrawn when you re-aim the arc (`/kactl pullarc`, **Aim Here**, the Arc Width setting) or set a new camp, and removed when the arc is turned off or KissAssist stops. Only these markers are removed; other `/maploc` markers are left alone.

### No-pull areas

Each zone can have up to five spots where mobs are never pulled. This is handy for a guard post, a named's spawn point, or a spot that always links. They're stored per zone in `KissAssist_Info.ini` as `PullLocs1`–`PullLocs5`, each written `Y,X|Range`. A mob within `Range` of `Y,X` is skipped. For example, `120,-450|60` skips mobs within 60 of loc 120, -450.

Turn them on with the Pull tab's **No-Pull Areas** checkbox (`[PullAdvanced] PullLocsOn`, a per-character setting). Set them in the Pull tab's **No-Pull Areas** section, which has five slots:
- type an entry into a slot; it's checked and saved when you click away
- **My Loc** centres that slot on where you're standing, keeping its range (50 if the slot was empty)
- **Clear** empties the slot

The section warns you if you're standing inside an area. The areas reload when you zone, and configs written for the `.mac` work as they are.

## Zone-scoped lists

Pull/ignore/named lists are stored per-zone in `KissAssist_Info.ini` (kept as `.ini`, written at runtime — see **[[Configuration]]**).

- Each zone's section is named like the `.mac` names it: the long zone name, or the short name if the long one has a comma or apostrophe, with `_I` added in instances. Lists written by `.mac` characters are shared.
- The lists are reloaded whenever you zone.

## Related

- **[[Roles]]** · **[[Crowd Control]]** (mez incoming pulls) · **[[Configuration Reference]]**
