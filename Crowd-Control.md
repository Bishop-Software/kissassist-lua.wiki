# Crowd Control

Mez, AE mez, and charm. These systems are **class-gated** — they only activate for the appropriate classes.

## Mez

- **Classes:** Bard, Enchanter, Necromancer.
- **`[Mez]`** config: `MezOn` (0–3), level range to mez, stop-HP, and the mez spell list.
- **`[AE]`** config: `AEOn`, `AERadius`, and the AE-mez rotation for handling multiple adds.

KissAssist mezzes incoming adds so the group can focus the kill target. Use it together with **[[Pulling and Camp]]** when chain-pulling.

### Mez immune list

Some mobs can't be mezzed. Mark the current NPC target immune with:

```
/addimmune
```

## Charm

- **Classes:** Druid, Enchanter, Necromancer, Bard.
- **`[Charm]`** config controls charm targets and behavior.

| Command | Action |
|---|---|
| `/charmon` | Toggle the charm system. |
| `/charmkeep` | Toggle charm-keep mode (re-charm when it breaks). |
| `/setcharmed` | Record the current pet as the tracked charmed pet. |
| `/resetcharmed` | Clear the recorded charmed pet. |
| `/addcimmune` | Add the current NPC target to the charm-immune list. |

The **CC → Charm** tab has **Charm On** and **Charm Keep** toggles, which are saved to `[Charm] CharmOn` / `CharmKeep`; `/charmon` and `/charmkeep` change them for the session only. The tab also sets the charm radius, level range and charm spell.

The charmed pet's name shows in the UI status panel.

## Related

- **[[Pet]]** · **[[Debuffing]]** · **[[Configuration Reference]]**
