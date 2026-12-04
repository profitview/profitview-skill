---
name: pvtest-1
description: Test part 0-3 of the ProfitView alert syntax skill.
---

# ProfitView alert syntax

ProfitView runs scripts of `key=value` commands when a TradingView alert fires. The language is much more capable than the "one order per line, repeat everything" style that other bots use and that is all over the internet. **Don't write that style.** It works, but it is long and fragile. Use the defaults, placeholders and control flow described here.

This version of the skill has no bundled checker. Have every script you write checked in ProfitView's alert editor (step 12), and treat its messages as the truth over this text.

## 1. Mental model

- **A script is a list of lines; each line is one command.** It consists of space-separated `key=value` pairs. A bare `key` means `key=` (true for flags, a default value for shorthands).
  - Keys are case-insensitive and have aliases (`q` = `quantity` = `amount` = `size`).
  - Values containing spaces or `=` go in `"double quotes"` or `(parentheses)`.
- **Comments and line breaks:** `#` or `;` start a comment up to the end of the line. `|` separates lines like a newline, which is handy in one-line TradingView messages.
- **One action per line:** an order (`long=`, `short=`, `buy=`, `sell=`, `b=`), a cancel/close (`cancel`, `close=`), a check (`check=`, `ifpos=` ...), a balance or price update (`ub`, `up`), or running another alert (`run=`, `trigger=`). Everything else in the line is an option of that action.
- **Lines without an action** are *default lines* (section 3) or *internal* lines: `setvar=`, `inc=`, `n=`/`echo=`, `skip=`/`exit`, `enable=`/`disable=`, `interval=`.
- **Order of execution:** top to bottom. Any line can jump to a label, repeat itself, or stop the alert (section 6).
- **Where scripts live:** a *legacy alert* is commands written directly in the TradingView message. A *preset* (PV Alert) is a named script stored in ProfitView; the TradingView message then only contains its name, optionally with parameters (`ENTRY(side=long,q=5)`). Presets are the normal way: the logic stays in one place.

## 2. Exchange, symbol and account usually come for free

- `ex=` (exchange, short `e=`) and `sym=` (symbol, short `s=`) default to the **chart the TradingView alert fired on**. The symbol is mapped automatically, e.g. `BYBIT:BTCUSDT.P` → Bybit linear BTCUSDT. If that's not set, the General Options defaults apply.
- `a=` (account) defaults to the account named `*`.
- **So a script for "the chart's market" needs no `ex=`/`sym=` at all.** Write them once (section 3) only when the script targets a different market.
- **Preset parameters** set them per call, without changing the script:
  - `ENTRY(ex=bybit,sym=btcusdt)` sets exchange and symbol;
  - `ENTRY(a=bybit:btcusdt:main)` sets `ex:sym:acc` in one value;
  - `ENTRY(ap="bybit:btcusdt:acc1,binanceft:btcusdt:acc2")` runs in parallel for several accounts;
  - `ENTRY(ap="[accs]")` runs for **all** accounts of the exchange, and `[accs grp*]` filters them by name.
- **Legacy form (older scripts):** wildcard preset names like `entry*`, fired as `entry_bybit_btcusdt`. The `[ex]`/`[sym]`/`[acc]` placeholders take the first exchange alias in the fired name and the parts after it.

## 3. Default lines

A line **without any action** sets defaults for **all following lines**:

```pv
ex=bybit sym=ethusdt a=main lev=5 q=10%
long
```

- **Only these keys work as defaults:** `a e s l q p pr qr d bc pc jd err retries retryall timeout y pm since iso mt ismargin lr minb maxb minp maxp minq maxq sv`.
- **Not:** `t` (order type), `sl`, `tp`, `b`/side, `u`, `id`, `cm`. Put those on the action line.
- A line that also contains `n=`, `setvar=`, `skip=`, `enable=` ... sets **no** defaults. Keep default lines pure.
- A later default line overrides earlier defaults. A value on the action line always wins.
- Built-in defaults: `q=100% t=limit p=0 u=contracts y=balance a=*`.
