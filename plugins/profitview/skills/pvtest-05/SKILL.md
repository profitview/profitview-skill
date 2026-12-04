---
name: pvtest-05
description: Test part 05 of the ProfitView alert syntax skill.
---

## 5. Cancel, close, check

- **Cancel orders:** `cancel` cancels all open orders of the symbol, including separate stop orders. It does **not** remove an SL/TP that was set on the entry order (stops-on-fill): that is an attribute of the position, not an order (on OKX they become separate TP/SL orders once the entry fills, which `cancel` removes). Change it with `close sl=… market` (below). Filters narrow `cancel` down: `cancel id=ENTRY`, `cancel=sl` / `=tp` / `=stops` / `=limit`, `cancel=buy`.
- **Close positions:**
  - `close` closes the position with a limit order at the best price;
  - `close=50%` closes half;
  - `close=short` closes only a short;
  - `marketclose` (= `mc`) closes at market;
  - `closeall` closes all symbols, `marketcloseall` does the same at market.
  - Closing orders are reduce-only automatically.
- **Exits as separate orders after the entry:** `close sl=-1% market id=SL` and `close tp=1.9% p=2% id=TP`.
  - Here `sl`/`tp` (the trigger) **and `p` (the limit price)** are relative to the **position entry price**. The signs are the same as in section 4. An own `pr=` of the line replaces the entry price as that base, so `close sl=_sl p=_sl id=SL` triggers and limits at the plot `_sl` (`p=_sl` = `p=0 pr=_sl`; a `pr=` of a default line doesn't count).
  - A limit TP without `p=` would sit at the entry price and fill as a taker. Give it a `p=` or use `market`.
  - `sl=0` is break-even.
  - **Separate order or position attribute (Bybit):** with `id=`, with a limit (the default type), or with `stop=` without `ts=`, the exit is a separate conditional order. With `market` and no `id=` it sets the position's own SL/TP instead, replacing the one from the entry order: `close sl=0 market` moves that stop to break-even. Other exchanges may differ.
- **Checks don't trade:** `check=pos` / `check=order`, used with a conditional (section 6). The shortcuts `ifpos=X`, `ifnopos=X`, `iforder=X` and `ifnoorder=X` check and jump in one key. Without `b=` a check matches either side; add `b=long` (or `b=[side]`) to check one side. Prefer the shortcut: `ifpos=inProfit minpl=0.5%`, not `check=pos iffound=inProfit minpl=0.5%`.
- **Found at all, or after filtering:** `iffound=` / `ifnone=` (and the `ifpos=` … shortcuts) judge the result **after** the filters (`b=`, `id=`, `minpl=` …). `nopos=` / `noorder=` judge whether **anything at all** is open, `wrongside=` whether it's open on the other side than the side filter. Next to `nopos=` write the filtered case as `ifnomatch=` (alias of `ifnone=`): `close minpl=5% nopos=flat ifnomatch=notYet`.
- **Ownership with `checkid=`** (on closing commands only): before closing, open orders with this id must exist (prefix match), otherwise `wrongid=` jumps and nothing is closed. Name all of a strategy's orders after it (`id=[id]-TP` …) to make "only my own position" possible, see "Flip only positions this strategy opened" in `reference/examples.md`. Any side counts, and SL/TP set on the entry order have no id. A check (`ifpos= … checkid=`) ignores it: there `cancelid=` / `closeid=` (same key) only set the id for a `cancel…` / `close…` jump target.
- **PnL filters** `minpl=` / `maxpl=`: a percentage is of the position PnL (unleveraged). `%l` uses the leveraged PnL (`minpl=20%l`), `%e` the PnL relative to the account. Before 1.3.110 the default was the leveraged PnL.
- **`expect`** (bare, = `expect=1`, short `ret=`): an empty result (nothing placed, cancelled or found) counts as an error, so retries and `err=` apply. That's why the exit examples write it. `expect=2` needs at least two items, `expect=0` makes any item an error.
- **Choosing between equivalent forms:** `close=50% market` and `marketclose=50%` are the same; use either.
- **Filters** for cancel/close/check: `b=`, `id=` (prefix match, `*` wildcards, comma list), `minpl=` / `maxpl=` (PnL), `mins=` / `maxs=` (size; a percentage needs balance info: if none is cached the balance is queried first, and if it still can't be determined the command fails with an error, `err=`), `gt=` / `lt=` (price), `reduce` / `reduce=0` (reduce-only orders or the others), `maximum=` (`cm=`, how many) plus `order=` (`cmo=`, which first: `oldest`, `newest`, `lowest`, `highest`, `smallest`, `biggest`, `random`), and `reverse` (`cr`) to invert the filter.
