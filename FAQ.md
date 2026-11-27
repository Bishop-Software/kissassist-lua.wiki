# FAQ

**Is this the same as kissassist.mac?**
It's a from-scratch Lua port of the classic KissAssist macro, run through MQ2Lua. It keeps the familiar `KissAssist_<Character>.ini` config format and behavior, with an added in-game UI.

**Do I need to convert my old INI?**
No — KissAssist reads your existing `KissAssist_<Character>.ini` on first run and migrates it automatically (backing up the original as `.ini.bak`). See **[[Configuration]]**.

**How do I run it?**
`/lua run kissassist-lua <role> ...` — see **[[Quick Start]]** and **[[Command-Line Arguments]]**.

**How do I stop it?**
`/kactl stop` (or `/lua stop kissassist-lua`).

**One config for all my characters?**
Each character has its own config file (auto-named after the character, or set with `ini <file>`). Roles differ per character; the main assist ties the group together.

**Does the tank need a main assist?**
No. Tank-type roles are their own MA. Everyone else points at the tank/MA with `ma <name>` or `/kactl ma`.

**Where do I edit settings?**
Easiest is the in-game UI (`/kactl ui on`). You can also edit the migrated `.lua` config or the original `.ini`. See **[[Configuration]]**.

**How do I make a spell only fire in certain situations?**
Use conditions — `[KConditions]` expressions referenced with `|condN`. See **[[Conditions]]**.

**What plugins are required?**
MQ2MoveUtils, MQ2Exchange, MQ2Rez, MQ2Posse — plus MQ2Medley for Bards. See **[[Installation]]**.

**Why won't my caster mez/charm?**
Those systems are class-gated (mez: BRD/ENC/NEC; charm: DRU/ENC/NEC/BRD) and must be enabled. See **[[Crowd Control]]**.

**Something's not working — where do I start?**
**[[Troubleshooting]]**, then turn on `/kactl debug <system> on`.

## Related

- **[[Home]]** · **[[Quick Start]]** · **[[Troubleshooting]]**
