---
name: pvtest-07
description: Test part 07 of the ProfitView alert syntax skill.
---

## 7. Unified alerts: one script for long and short

Give the preset two names, comma separated in its name field, e.g. `ENTRY LONG, ENTRY SHORT` (or pass `ENTRY(side=long)`), and write the script with placeholders:

- `[side]` resolves to long/short (or buy/sell) and `[!side]` to the opposite side.
- `[+]` / `[-]` resolve to the sign "from the long's view": for a long `[+]` = `+` and `[-]` = `-`, for a short they swap.
- The side comes from (first match wins):
  1. `side=` in the preset parameters or in the attached plot data (`side:1` / `side:-1` / `side:long` ...);
  2. the open position, when the alert's "detect side" option is on;
  3. the alert name: it contains long/short/buy/sell, else a letter `l`/`s`/`b`.
- Further useful placeholders: `[id]` (first part of the name, good for order ids), `[name]`, `[tf]`, `[acc]`, `[accs]`, `[weekday]`, `[hour]`, `[time]` (HHMM), `[long]` / `[short]` (1/0).

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% lev=5 market err=abort sl=[-]1% tp=[+]2%
```
