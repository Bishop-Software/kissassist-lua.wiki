# Command-Line Arguments

Arguments are passed after the script name:

```
/lua run kissassist-lua <args>
```

Arguments override the corresponding values in your INI/config for this session. Anything you don't pass falls back to the config, then to the built-in defaults.

## Flags

| Argument | Takes a value | Default | Description |
|---|---|---|---|
| `<role>` | — (positional) | `assist` | First token, if it matches a known role name, sets the role. See **[[Roles]]**. |
| `ma <name>` | yes | *(empty)* | Set the main assist by character name. |
| `assistat <n>` | yes | `95` | Start attacking when the MA's target reaches `n`% HP. |
| `ini <file>` | yes | auto | Use a specific INI/config file instead of the auto-resolved `KissAssist_<Character>.ini`. |
| `debug` | — | off | Enable general debug logging. |
| `debugall` | — | off | Enable debug logging for all subsystems. |
| `autoload` | — | off | Load full configuration from the INI on startup. |
| `paused` | — | off | Start paused: nothing runs until `/kactl pause off` (see **[[Slash Commands]]**). |
| `forcealias` | — | on | Accepted for `.mac` compatibility. Aliases are checked on every start anyway; see the Aliases section of **[[Slash Commands]]**. |

## Positional shorthand

After the role, KissAssist also accepts bare tokens:

- A **bare number 1–100** is treated as `assistat`.
- A **bare word** that isn't a known role or number is treated as the **main assist name**.

So these are equivalent:

```
/lua run kissassist-lua assist ma Tankname assistat 90
/lua run kissassist-lua assist Tankname 90
```

## Examples

| Command | Result |
|---|---|
| `/lua run kissassist-lua tank` | Tank role; is its own MA. |
| `/lua run kissassist-lua assist Tankname` | Assist role, MA = Tankname, assist-at 95%. |
| `/lua run kissassist-lua puller Tankname 85` | Puller role, MA = Tankname, assist-at 85%. |
| `/lua run kissassist-lua assist ma Tank assistat 70 debug` | Explicit flags + debug logging. |
| `/lua run kissassist-lua assist ini KissAssist_Alt.ini` | Use a specific config file. |
| `/lua run kissassist-lua assist Tankname paused` | Assist Tankname, but start paused until `/kactl pause off`. |

## Related

- **[[Roles]]** — every role name.
- **[[Configuration]]** — where settings come from when not passed on the command line.
