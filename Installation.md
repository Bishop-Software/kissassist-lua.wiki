# Installation

## Requirements

- A working **MacroQuest** install for your EverQuest server.
- The **MQ2Lua** plugin loaded (`/plugin lua load`). KissAssist Lua runs through MQ2Lua.
- The following MacroQuest plugins (KissAssist tries to auto-load any that are missing at startup and warns if it can't):

| Plugin | Purpose |
|---|---|
| **MQ2MoveUtils** | Movement, sticking, camp return |
| **MQ2Exchange** | Item swapping (e.g. clickies, bandolier) |
| **MQ2Rez** | Accepting/handling resurrections |
| **MQ2Posse** | Friend/posse tracking for pulls and targeting |

Bards additionally need **MQ2Medley** (see **[[Bard]]**).

> If a required plugin can't be loaded, KissAssist warns but still starts. Some features tied to that plugin won't work until it's loaded.

## Install the script

1. Locate your MacroQuest Lua scripts folder. This is the `lua` directory under your MacroQuest install (the same place other `/lua run` scripts live).
2. Place the project so the folder is named **`kissassist-lua`** and contains `init.lua` at its top level:

   ```
   <MacroQuest>/lua/kissassist-lua/
     init.lua
     modules/
     ...
   ```

   You can clone it directly:

   ```
   git clone https://github.com/Bishop-Software/kissassist-lua.git
   ```

   Make sure the resulting folder is named `kissassist-lua`.

## Verify

In-game, run:

```
/lua run kissassist-lua
```

You should see startup output similar to:

```
KissAssist 1.0.0 starting... Role: assist
KissAssist ready. Entering main loop.
```

The EverQuest window title also changes to `Name (Lvl:N zone)` so you can tell your boxes apart. Change or turn this off in `[StartupCommands]`; see **[[Configuration Reference]]**.

To stop it at any time:

```
/kactl stop
```

(`/lua stop kissassist-lua` also works.)

## Next steps

- **[[Quick Start]]** — get a character assisting in a few minutes.
- **[[Configuration]]** — how per-character config and the INI → Lua migration work.
