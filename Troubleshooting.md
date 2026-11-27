# Troubleshooting

## The script won't start

- Make sure MQ2Lua is loaded: `/plugin lua load`.
- Confirm the folder is named exactly `kissassist-lua` and `init.lua` is at its top level. Run with `/lua run kissassist-lua`.
- Check for a Lua error in the MQ console right after the run command.

## "Plugin not loaded" warnings at startup

KissAssist tries to auto-load **MQ2MoveUtils, MQ2Exchange, MQ2Rez, MQ2Posse** (and **MQ2Medley** for Bards). If one can't load, the related feature won't work. Load it manually with `/plugin <name> load` and restart. See **[[Installation]]**.

## It won't attack

- Confirm the **role** is right (`/kisscheck`). `manual` never auto-engages.
- Confirm the **main assist** is set and is actually targeting a mob (`/aggroinfo`).
- Check **assist-at** — if it's low (say 50), DPS won't start until the mob is at 50% HP.
- Make sure DPS isn't backed off (`/backoff`) and that `MeleeOn`/your `[DPS]` list is populated.

## My spell/ability never fires

- Verify it's spelled exactly as in-game and is memorized/known.
- Check its **HP threshold** in the entry — it may be waiting for the target to drop.
- Check any `|condN` — test the expression with `/parse`. See **[[Conditions]]**.
- Remember `[DPS]` entries with threshold **≥ 101** are treated as debuffs. See **[[Debuffing]]**.

## Pulling does nothing

- Puller roles need a **camp**: run `/makecamphere`.
- Check `[Pull]` `PullWith`, `PullRange`/`MaxRadius`, and the zone's pull/ignore lists (`/zoneinfo`). See **[[Pulling and Camp]]**.

## Config changes don't take effect

- If you edited the **`.ini`** after first run, KissAssist is using the migrated **`.lua`** file. Delete/rename the migrated file under `<MacroQuest config dir>/kissassist-lua/` (or restore the `.ini.bak`) to force a fresh migration. See **[[Configuration]]**.
- Or edit the migrated `.lua` directly, or use the UI (`/kactl ui on`).

## Bard songs don't play

- **MQ2Medley** must be loaded.
- Migrate old `[MQ2Twist]` settings to `[MQ2Medley-*]`. See **[[Bard]]**.

## Getting more detail

- Turn on debug for a subsystem: `/debug combat on`, `/debug pull on`, etc. (or `/debug all on`).
- Inspect state: `/kisscheck`, `/aggroinfo`, `/zoneinfo`.

## Related

- **[[FAQ]]** · **[[Slash Commands]]** · **[[Configuration]]**
