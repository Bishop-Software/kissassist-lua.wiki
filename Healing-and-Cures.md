# Healing and Cures

Triage healing, cures, auto-rez, and corpse recovery.

## Heals

Configured under `[Heals]`:

- **`HealsOn`** — integer **1–4** selecting how aggressive/wide healing is.
- **`AutoRezOn`** — accept and handle resurrections (needs MQ2Rez).
- **`XTarHeal`** — also heal extended-target entries (e.g. an off-group tank).

Heal entries use the **[[Slot Entry Formats]]** heal syntax: `SpellName|HP%|TargetTag|condNNN`. KissAssist heals the most-hurt valid target whose HP has dropped to an entry's `HP%`.

Med thresholds (when to sit and recover mana) are exposed in the UI as **Med Start %** / **Med Stop %**.

## Cures

Configured under `[Cures]`:

- **`CuresOn`** — integer **0–3** selecting cure scope.
- Cure entries clear detrimental effects (poison, disease, curse, corruption) from group members.

## Auto-rez & corpse recovery

- With `AutoRezOn`, KissAssist accepts incoming rezzes automatically.
- Corpse recovery runs in the main loop to help dead/returning members regroup.

## Tips

- Healers commonly run the **assist** or **manual** role with `HealsOn` set — they still benefit from assist/targeting logic while prioritizing heals.
- Gate emergency heals/AAs on conditions with `|condNNN` (see **[[Conditions]]**).

## Related

- **[[Slot Entry Formats]]** · **[[Buffs]]** · **[[Configuration Reference]]**
