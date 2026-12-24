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

Define your song lists on the top-level **Bard** UI tab (the tab only appears for Bards). It has five song-set sub-tabs — **OOC**, **Melee**, **Burn**, **GoM** (Gift of Mana), and **Med** — each with an editable song list and Start/Stop controls.

Songs use MQ2Medley's `name^dur^cond` format.

## Songs while medding

With `MedOn`, a bard below `MedStart` stops its medley and sits until `MedStop`. To sing mana songs instead (the macro's `TwistMed`), add songs to the **Med** sub-tab. They are saved in `[MQ2Medley-med]` in your MQ2 character INI; `[General] MedMedley` changes the set name.

| Songs in the Med set | What the bard does |
| --- | --- |
| None | Sits in silence (the default). |
| One | Casts it, sits, and casts it again if it stops. It must be memorized; its duration and condition aren't used. |
| Two or more | Plays the set standing, because MQ2Medley doesn't sing while seated. |

At `MedStop` the OOC medley comes back; a mob ends the med and the melee medley takes over. The bard meds in silence while invisible, with `TwistHold` on, after the **Stop** button, or when medding its health. A set of two or more songs also waits during a PullPause rest or a GroupWatch wait, which keep the bard seated.

`TwistMed` isn't imported from a macro INI, so set the songs up again here.

## Commands

| Command | Action |
|---|---|
| `/kactl medley quiet on\|off\|toggle` | Quiet-medley mode. |

Instant AAs and items are passed through, and out-of-combat vs. melee song switching is automatic.

## Related

- **[[Combat and DPS]]** (burn context) · **[[Installation]]** (plugins)
