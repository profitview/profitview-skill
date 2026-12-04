---
name: pvtest-p04
description: Test part 4 of the ProfitView alert syntax skill.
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

## 4. Orders

- **Side shorthands:** `long=10%` (= `b=long q=10%`), `short=`, `buy=`/`sell=` (spot), `marketlong=`, `marketshort=`, `marketbuy=`, `marketsell=`. Use `long`/`short` on margin and derivatives markets and `buy`/`sell` on spot.
- **Quantity `q=`:**
  - **Percentages** are of the free balance; `q=10%e` is of equity, `q=50%p` of the position. The suffix also works with a variable, `q=_q%e/3`;
  - **absolute** values are in contracts or coins; `q=100$` (or `u=currency`) is in the margin currency: the quote currency on linear and spot markets, the coin on inverse markets, the account currency on OANDA. Where the leverage applies, it is the margin, not the position value. Per exchange: profitview.app/syntax/units;
  - the leverage (`lev=5`) multiplies a percentage quantity, and on some exchanges (Binance Futures, Bitfinex margin, Kraken Futures, KuCoin Futures, OKX, Phemex) also an absolute one, on Bybit, Deribit and OANDA only `u=currency`;
  - **`@` makes a quantity exact** by turning that leverage calculation off (`lc=1` / `levcalc=1`): `q=@0.05` for a number, and for a variable the `@` goes **after** it, `q=lastqty@` (`q=@lastqty` works too since 1.3.110). Without the `@`, `q=lastqty` becomes lastqty × leverage on those exchanges;
  - **reuse a saved quantity** (after `save`) with `lastqty@`, or a share of it with the `%l` suffix: `q=50%l` = half of lastqty (= `q=lastqty@*0.5`), `q=100%l` = all of it. `%l` includes the `@`. Before 1.3.110, `%l` took the balance as its base and only then multiplied by lastqty, so use `lastqty@` for older versions.
- **Type:** `t=limit` (default), `market`, `post`, `postrep=3m` (post-only, re-placed while rejected, for up to 3 min), `ioc`, `fok`. The bare keys `market` / `limit` / `post` work too.
- **Price `p=`:** an offset from the reference price, which is bid for buys and ask for sells (`pr=` changes it: `last`, `mid`, `mark`, `pos`, `close`, `_myplot` ...). `p=-0.1%` is 0.1% below, `p=-25` is 25 below, `p=@62000` is absolute, `fp=62000` is a fixed price. `p=-1%p` is 1% below the position entry price (= `pr=pos`).
- **Stop loss / take profit on the entry order** only works on exchanges with stops-on-fill: Bybit, OANDA, OKX, Phemex, SimpleFX. There the SL/TP becomes an attribute of the position. **On other exchanges `sl=`/`tp=` turn that order itself into a stop / take-profit order** (e.g. Binance Futures: `long=10% sl=-1% tp=2%` is one take-profit order, not an entry with exits). There, place the entry first and the exits as separate lines (`close sl=…`, `close tp=…`, section 5). Two rules for stops on the entry order:
  1. **The offsets are signed price offsets.** For a long: `sl=-1% tp=2%`. For a short: `sl=1% tp=-2%`. `sl=1%` on a long would put the stop *above* the price. In unified scripts use `sl=[-]1% tp=[+]2%`. Absolute prices need no sign: `sl=@61500 tp=@66000`. From a preset parameter or plot use the variable itself, `sl=_sl` (the absolute value, read when the order is placed, so earlier lines can still change it; `sl=_sl-10` for an offset from it). `[_sl]` would instead be replaced as text before the script runs, so keep brackets for calculations (section 8).
  2. **They are measured from the reference price, not from the order price.** With an entry offset (`p=-1%`) write them from the order price, `sl=p-1% tp=p+2%` (`p` = order price, same as `slref=price tpref=price`), otherwise `sl=-1%` lands exactly on the entry price. `sl=-1%p` measures from the position entry price instead (= `slref=pos`).
- **Other order options:**
  - `id=ENTRY` gives the order a custom id, used later to cancel or check it;
  - `reduce` (`r`) makes it reduce-only;
  - `lev=` (`l=`) sets the leverage;
  - `mt=isolated|crossed` sets the margin mode;
  - `stop=` (`so=`) is a stop/trigger price;
  - `ts=` is a trailing stop. No exchange accepts it as an attribute of an opening order, so place it separately on the open position: `close ts=1% stop=[+]1%`. On Bybit `ts=` is the trailing distance (the sign doesn't matter, % of the entry price) and `stop=` the optional activation price; both are set as an attribute of the position. Binance Futures and OKX also take `ts=<activation> cbrate=<distance %>`. Support differs per exchange, see `ts` in `reference/commands.md`;
  - `save` stores the result in `last*` variables (`lastqty`, `lastprice` ...) for the next lines. As a quantity, write `lastqty@` (exact, see "Quantity" above).
