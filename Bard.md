# Bard

Bard support is driven by the **MQ2Medley** plugin, which replaces the older MQ2Twist. KissAssist switches song sets based on context (out-of-combat, melee, burn, Gift-of-Mana) and queues one-shot songs on events.

## Requirements

- **MQ2Medley** must be loaded (Bard role only).
- Bards migrating from the old macro must move their `[MQ2Twist]` settings into `[MQ2Medley-*]` sections (see your server/medley docs).

## How it works

- KissAssist calls `/medley <setname>` when the situation changes — e.g. switching to a melee set when fighting, a burn set during `/kactl burn`, and an OOC set when idle.
- Event-driven one-shot songs are sent with `/medley queue`.
- It reads `Medley.Active` / `Medley.TTQE` to track what's playing.
- `/kactl spells mem` stops the medley while it mems your gems and starts it again afterwards.

## Song sets

Define your song lists on the top-level **Bard** UI tab (the tab only appears for Bards). It has four song-set sub-tabs — **OOC**, **Melee**, **Burn**, and **GoM** (Gift of Mana) — each with an editable song list and Start/Stop controls.

Songs use MQ2Medley's `name^dur^cond` format.

## Commands

| Command | Action |
|---|---|
| `/kactl medley quiet on\|off\|toggle` | Quiet-medley mode. |

Instant AAs and items are passed through, and out-of-combat vs. melee song switching is automatic.

## Related

- **[[Combat and DPS]]** (burn context) · **[[Installation]]** (plugins)
