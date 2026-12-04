---
name: pvtest-08
description: Test part 08 of the ProfitView alert syntax skill.
---

## 8. Variables, expressions, preprocessor

- **Local variables** `_name` live for one run and come from preset parameters, attached plot data, `setvar=` / `set=` or `save`. **Global variables** `$name` persist and are shared by all alerts.
  - Set them with `set=_n:5,$count:($count+1),_txt:"hello {sym}"`, or with `inc=` / `dec=` / `mul=` / `div=`.
- **Variables in parameters:**
  - `q=_qty`, `q=_qty*2`, `q=_risk%`;
  - `p=_entry+10`, `sl=_sl-0.5`; with a variable, `p`/`sl`/`tp` only allow `+` and `-`, while `q` and `l` only allow `*` and `/`;
  - `pr=_myplot` uses a plot as the price reference.
- **Expressions in brackets** are calculated *before* the run: `q=[_risk / _lev]%`, `p=[close - 2*_atr]`. Operators: `+ - * / % ^` and parentheses.
- **Fallbacks with `??`** (since 1.3.110): `q=[_myRisk ?? $defaultRisk ?? 1]%` takes the first variable that is set (not empty), otherwise the last value. Only the last value may be a number, expression or quoted text: `t=[_type ?? "limit"]`, `b=[side ?? "long"]`.
- **Preprocessor blocks:** `[if hour >= 22 or weekend]exit[end]` or `[if _x > 0]...[else]...[end]`. These are evaluated *before* the run and can span lines or sit inside a value (`q=[if long]10%[else]5%[end]`). Conditions:
  - comparisons with `< <= = == != <> >= >`;
  - for text, `=` / `!=` / `*=` (starts with), with comma lists, `*` wildcards, and `"quotes"` for exact text;
  - combined with `and` / `or` / `not`;
  - the left side must be a single variable.
- **Data attached to a TradingView message:**
  - a last line like `#{{open}},{{high}},{{low}},{{close}},{{volume}},sl:{{plot_0}}` provides `open`/`close`/... and `_sl`;
  - a preset's first line `#risk:2,lev:10` sets defaults for its variables, and `!` overwrites received values.
- **Live values** for `if=` and parameters (after a `save` or with `pr=`): `last`, `bid`, `ask`, `mark`, `pos` (entry price), `liq`, `lastqty`, `lastprice`, `lastavg`, `filled`, `left`, `lastpnl` ...
