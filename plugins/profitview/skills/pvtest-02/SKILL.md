---
name: pvtest-02
description: Test part 02 of the ProfitView alert syntax skill.
---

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
