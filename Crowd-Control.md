# Crowd Control

Mez, AE mez, and charm. These systems are **class-gated** — they only activate for the appropriate classes.

## Mez

- **Classes:** Bard, Enchanter, Necromancer.
- **`[Mez]`** config: `MezOn` (0–3), level range to mez, stop-HP, and the mez spell list.
- **`[AE]`** config: `AEOn`, `AERadius`, and the AE-mez rotation for handling multiple adds.

KissAssist mezzes incoming adds so the group can focus the kill target. Use it together with **[[Pulling and Camp]]** when chain-pulling.

### Mez announcements

Mez results are announced to the group: every kissassist-lua box in your group or raid shows them as `[mezzer] message` (with `DanNetOn=1`, `.mac` boxes get them over DanNet too).

| Message | Meaning |
| --- | --- |
| `MEZZING-> <name> <- ID:<id>` | Starting a mez on a mob in this mez slot for the first time |
| `ReMEZZING-> <name> <- ID:<id>` | Mezzing the same mob again (the mez is wearing off) |
| `JUST MEZZED -> <spell> on <name>:<id>` / `JUST REMEZZED -> ...` | The mez landed (a necromancer doesn't announce this) |
| `MEZ Resisted -> <name> <- ID:<id>` | The mez was resisted; it's tried once more |
| `MEZ Debuffed -> <name> <- ID:<id>` | Enchanter with `MezDebuffOnResist`: the debuff landed after a resist |
| `MEZ Immune -> <name> <- ID:<id> Skipping.` | The mob is immune; it's skipped for the rest of the fight |
| `MEZ Immune Detected -> <name>` | The mob is on the zone's mez immune list (below), at most once a minute |
| `MEZZING-> AE Mezzing Now - <spell>` | Bard AE mez |
| `Casting AE Mez-> <spell>`, then `AE MEZ Complete-> <spell>` or `AE MEZ <spell> Failed -> <result>` | Enchanter AE mez |

Nothing is announced when the mob still has your mez on it and no cast is needed.

### Mez immune list

Some mobs can't be mezzed. Each zone has its own list, the `MezImmune` key in that zone's section of `KissAssist_Info.ini`: mob names separated by commas, e.g. `a fire snake,a lava crawler`. A name with `*` matches any mob whose name contains the rest, e.g. `*crawler*`. The list is loaded at startup and again after every zone.

- Listed mobs are **never mezzed**. You'll see `MEZ Immune Detected -> <name>` at most once a minute per mob.
- A **tank** facing several mobs picks a listed mob first, since it's the one that can't be put to sleep.
- Add the current NPC target to the list with:

  ```
  /addimmune
  ```

  It's saved to the zone's list and takes effect at once.
- Take a mob off the list with `/kactl list mezimmune remove <mob>`, or from the **Mez Immune List** section on CC → Mez ([Zone lists](Pulling-and-Camp#zone-lists)), which also has an **Add Target** button. The charm immune list is on CC → Charm.
- **`AAMezImmune=1`** (same zone section) adds a mob to the list automatically when your mez comes back immune.

The list is shared with `.mac` characters, who use the same file and keys.

## Charm

- **Classes:** Druid, Enchanter, Necromancer, Bard.
- **`[Charm]`** config controls charm targets and behavior.

| Command | Action |
|---|---|
| `/kactl charm on\|off\|toggle` | The charm system. |
| `/kactl charm keep on\|off\|toggle` | Charm-keep mode (re-charm when it breaks). |
| `/kactl charm set` | Record the current pet as the tracked charmed pet. |
| `/kactl charm reset` | Clear the recorded charmed pet. |
| `/kactl list charmimmune add` | Add the current NPC target to the charm-immune list: for this session, and to the zone's `CharmImmune` list in `KissAssist_Info.ini` when `AACharmImmune=1`. |
| `/kactl list charmimmune remove <mob>` | Take a mob off the charm-immune list (the saved name and this session's IDs). |

The **CC → Charm** tab has **Charm On** and **Charm Keep** toggles, which are saved to `[Charm] CharmOn` / `CharmKeep`; `/kactl charm on|off` and `/kactl charm keep on|off` change them for the session only (add `save` to keep the change). The tab also sets the charm radius, level range and charm spell.

The charmed pet's name shows in the UI status panel.

## Related

- **[[Pet]]** · **[[Debuffing]]** · **[[Configuration Reference]]**
