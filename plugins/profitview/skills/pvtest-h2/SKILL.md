---
name: pvtest-h2
description: Test part h2 of the ProfitView alert syntax skill.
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

## 9. Presets, parameters, several accounts

- **The message names the preset:** `ENTRY` or `ENTRY(side=long,q=5,sl=61500)`.
  - Parameters become `_q`, `_sl` ...; `side` sets the unified side, and `ex`/`sym`/`a`/`ap` set the market and account (section 2).
  - Put values containing commas in quotes.
- **Several lines in one message** fire several presets in turn. Lines that match no preset run as legacy commands.
- **Presets are building blocks, like functions.** Few other bots have this, and it's what makes advanced setups possible: build small presets (entry, exits, trailing, cleanup, risk checks) and combine them instead of writing one long script.
  - `run=EXITS` calls another preset and waits, like an include or a function call. `trigger=EXITS` starts it in parallel and goes on immediately.
  - The called alert inherits the caller's market, account and defaults. `ex`/`sym`/`a`/`b` can be overridden on the `run=` line.
  - Its own filters and locks are ignored, and it runs even when disabled. The `…en` variants (`runen=`, `triggeren=`) only run enabled alerts, so `enable=`/`disable=` from other alerts can switch parts of a setup on and off.
- **Scheduled runs, no TradingView signal needed:** each preset can run on its own schedule in crontab format.
  - In the editor: *Run in Intervals* plus the *Edit* button, which builds the crontab expression.
  - From a script: `interval=NAME,<crontab>` sets it, `interval=NAME,+30m` runs it once in 30 minutes (stored as the date `minute hour day month * year`, switched off after the run; a date with the year can also be given directly, `30 14 24 12 * 2026`), and `interval=NAME,0` switches it off. Without a name it applies to the running alert itself.
  - A scheduled run has no chart, so the market comes from `ex=`/`sym=` in the script, its default lines, or the General Options. The side comes from the open position if the preset has *Detect Side* on.
  - Typical uses: periodic checks (move stops, close stale positions, trim at a PnL), timeouts (`interval=TIMEOUT,+2h` after an entry, where the `TIMEOUT` preset closes what is still open), and start/stop routines.
  - *Schedule* (the other option) works the other way round: it doesn't start the alert, it only permits TradingView signals within the schedule.
- **Several accounts:**
  - `a=acc1,acc2` runs each line once per account, **one after another**. Jumps are decided after the last account, and one account is enough: one failed account takes the `err=` jump, one matching account a conditional jump (`iflong=`, `wrongside=` …). Success jumps (`iffound=`, `skip=`) need all accounts to succeed.
  - `ap=acc1,acc2` in its own (default) line runs **everything after it in parallel**: the rest of the script branches out almost like separate alerts, one independent run per account (or `ex:sym:acc`), each with its own jumps and error handling. Lines before it run once; `_vars` and defaults set before it are copied into every branch. It's allowed once per alert; keep loops below it. **Prefer `ap=`** for trading.
  - Per-account values follow the account list: `ap=a1,a2` with `q=5%,10%`.

## 10. Style rules

1. No redundancy: no `ex=`/`sym=`/`a=` unless the target differs from the chart. If needed, put them **once** in a default line.
2. One script for both sides: unified placeholders instead of two copies.
3. Repeated logic goes into a preset that is called with parameters or via `run=`, not copied into every alert.
4. **Short where it's common, readable where it's not.** Few lines, but not the cryptic short keys:
   - keep the short everyday forms: `long=10%`, `close=50%`, `marketclose`, `cancel`, `ifpos=abort`, `q= p= sl= tp= ts= id=`, `market`;
   - write conditionals in their long form: `iflong=` / `ifshort=` / `iffound=` / `ifnone=` / `wrongside=` / `nopos=` / `iftimeout=` / `ifpartial=` / `ifrejected=` / `ifslip=`, not `ifl=` / `ifs=` / `ifo=` / `ifn=` / `ws=` / `nr=` / `ift=` …;
   - also long: `lev=` (not `l=`), `stop=` (not `so=`), `expect` (not `ret=1`), `maxslip=` (not `msl=`), `jumpdelay=` (not `jd=`), `wrongid=` (not `wid=`), `ex=` / `sym=` (not `e=` / `s=`), `maximum=` / `order=` (not `cm=` / `cmo=`);
   - flags bare, since a bare flag is 1: `reverse` (not `cr=1`), `reduce` (not `r=1`), and `reduce=0` to turn it off.
5. Protect the entry: `err=abort` on the entry line, so the stops don't go out without a position. Use `cancel` before a new entry to clear old orders.
6. Give orders `id=`s (`id=[id]-SL`), so later lines and other alerts can target them.
7. Signed stops: `sl=[-]x tp=[+]y` (or explicit signs). With an entry offset measure from the order price: `sl=p[-]x tp=p[+]y` (not `slref=price tpref=price`). Same on a close with `p=`: `stop=p[+]0.1%`, not `stop=[+]0.1% soref=price`.
8. **Branch on the command that queries anyway.** Every check, close and cancel reads the current positions or orders from the exchange, one API request each. Rather than a separate check before it, put the branch on the command itself where the logic allows, often a close or check **without** a side filter plus `iflong=`/`ifshort=`: `marketclose save ifshort=goLong nopos=abort` closes whatever is open and jumps for a short, with one request instead of an `ifpos=isShort side=short` line plus a close (example "Flip whatever is open" in `reference/examples.md`). Fewer requests are faster and keep further from the exchange's rate limits.
9. Labels for branches, never a copied block. Keep jumps forward where possible, and use `max=` / `maxtime=` on every loop.
10. `#` comments for the intent of non-obvious lines, not for every line.
11. Read the check output: zero errors, and every warning understood.

## 11. Anti-patterns (rewrite these)

Copied competitor style, with everything repeated and no logic:

```pv
# AVOID: competitor style, e/s/a repeated, no protection (valid syntax, bad style)
e=bybit s=BTCUSDT a=main c=order
e=bybit s=BTCUSDT a=main b=long q=10% t=market lev=5
e=bybit s=BTCUSDT a=main c=position b=short
e=bybit s=BTCUSDT a=main b=sell sl=1% q=100%
```

The same in ProfitView style. It's unified, uses the chart's market, flips only when needed, stops on a failed entry, and has correctly signed stops:

<!-- name: ENTRY_LONG -->
```pv
marketclose=[!side] nopos=entry wrongside=abort
:entry
cancel
[side]=10% lev=5 market err=abort sl=[-]1% tp=[+]2%
```

**Typical mistakes:**
- `sl=1%` on a long (wrong sign);
- `t=market` in a default line (ignored);
- `a=acc1,acc2` with jumps, where each account should branch on its own (use `ap=`; with `a=` one account decides for all);
- cryptic short keys (`ifl=x l=5 ret=1`) where the long form reads better (`iflong=x lev=5 expect`);
- flipping with one non-reduce order of double size (`close=[!side] q=200% reduce=0`): not every exchange supports it. Close first, then enter, as above (`reference/examples.md`, "Flip");
- `buy`/`sell` on a futures market where `long`/`short` is meant;
- loops without `max=` or `maxtime=`;
- relying on errors to stop the alert (they don't, unless `err=abort`).

## 12. Workflow

1. **Clarify:** exchange and market type (spot/linear/inverse), preset or legacy, one or both sides, which accounts, stops on the entry or as separate orders.
2. **Write a short, readable script** following sections 2–10.
3. **Have it checked:** ask the user to paste the script into ProfitView's alert editor (a PV Alert, or the alert message). It marks errors and warnings per line with the extension's own parser, warnings also flag what only goes wrong at runtime (keys that a line without an action drops, `ap=` misuse, `p=`/`q=` without a side, the `sl`/`tp` reference price pitfalls of sections 4 and 5). The skill from https://profitview.app also bundles that parser as a script, so Claude can run the check itself.
4. **Fix every error.** Explain or remove every warning.
5. **When you hand the script over,** state which TradingView message triggers it and what each part does, in one or two sentences.

## 13. When an alert doesn't run

The script is often fine. Check the ProfitView log (each alert has an id like `[R12]`) for these first:

- **"Too much time between firing and running of alert!"**: the most common cause of a missed signal. *Maximum time since alert fired* (General Options, default **60 s**) is a safety feature: a signal that reaches ProfitView more than that many seconds after TradingView fired it is dropped, so a stale signal can't open a position at a price that moved on. TradingView sometimes delivers late, and so do an unstable connection or a busy computer. The log line "Received Alert ... (Ns slippage)" shows the delay of every alert. Raise the limit to what the strategy can tolerate; `0` turns the check off, which isn't recommended for live trading.
- **"No matching PV alert found" / "Running of legacy alerts disabled!"**: the message didn't name a preset (check the spelling and the parameters, `ENTRY(side=long)`), so ProfitView tried to run it as a legacy alert. With *Disable legacy alerts* switched on (General Options), it is then ignored.
- **A `FILTER:` / `LEGACY FILTER:` warning:** a bar, repeat or lock filter of the preset or the General Options held the alert back.

## Reference files (read when needed)

- `reference/commands.md`: every key with aliases, values, defaults and notes.
- `reference/control-flow.md`: exact execution semantics (jumps, errors, retries, multi-account, parallel runs, presets).
- `reference/examples.md`: checked example scripts for common strategies.
