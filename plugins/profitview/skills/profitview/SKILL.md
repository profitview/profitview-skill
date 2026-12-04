---
name: profitview
description: Write, review, convert and explain ProfitView (PV) alert scripts, the "syntax" of PV Alerts and of TradingView alert messages sent to ProfitView (lines like `long=10% sl=-1% tp=2%`, `close=short`, presets like `ENTRY(side=long)`, `[side]` placeholders, labels and jumps, `if=`, variables). Use it whenever someone asks for a ProfitView alert, preset, syntax or TradingView message for ProfitView, or wants an existing script checked, shortened or converted from another bot's syntax, or asks why a ProfitView alert didn't run.
---

# ProfitView alert syntax

ProfitView runs scripts of `key=value` commands when a TradingView alert fires. The language is much more capable than the "one order per line, repeat everything" style that other bots use and that is all over the internet. **Don't write that style.** It works, but it is long and fragile. Use the defaults, placeholders and control flow described here.

Check every script you write with `scripts/check.js` (step 12), and treat its errors as the truth over this text.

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

## 6. Control flow

- **Labels:** a line `:entry` (alone on its line) marks a jump target; `:a,b` gives several names.
  - Jumping to a label that doesn't exist is an error unless the line also has `fb=` (a fallback target).
  - Reserved names (not usable as labels): `abort back this retry continue repeat skip do cancel cancelall cancelside closemarket closeall closeside`.
- **Jump and conditional keys** take a target: a label, a number of lines to skip, or one of the words below.

  Write the long form (first column); the short key in brackets is what logs and the reference use.

  | key | jumps when |
  |---|---|
  | `skip=` / `goto=` / `jump=` | always (after the line succeeded) |
  | `iffound=` (`ifo`) | the cancel/close/check found something |
  | `ifnone=` (`ifn`) | it found nothing |
  | `nopos=` / `noorder=` (`nr`) | there's nothing open at all, regardless of filters |
  | `wrongside=` (`ws`) | something is open, but on the other side than `b=` |
  | `wrongid=` (`wid`) | a closing command with `checkid=` (`cid`) found no open order with that id |
  | `iflong=` / `ifshort=` (`ifl`, `ifs`) | the found position or order is long / short |
  | `ifpartial=` (`ifp`) | the found order is partially filled |
  | `ifbigger=` / `ifsmaller=` (`ifbg`, `ifsm`) | the size is bigger / smaller than the saved `lastqty` |
  | `ifrejected=` (`ifr`) | a post-only order was rejected |
  | `iftimeout=` (`ift`) | more than `maxtime=` has passed (`iftimefill` / `iftimenofill`: and the order was partly / not filled; `iftimepos` / `iftimenopos`: and a position exists / doesn't) |
  | `ifslip=` (`ifsl`) | slippage exceeded `maxslip=` |
  | `ifnomatchpos=` / `ifnomatchnopos=` (`ifnp`, `ifnnp`) | nothing matched, and a position exists / doesn't |
  | `err=` | the line failed (after its retries) |
  | `else=` | the `if=` condition of the line is false |
  | `ifenabled=` / `ifdisabled=` (`ife`, `ifd`) | with `cha=NAME`: that alert is enabled / disabled |

- **Target words:**
  - `abort` stops the alert. The bare keys `exit` / `abort` / `quit` are the same as `skip=abort`.
  - `continue` goes on with the next line.
  - `retry` / `repeat` run the same line again. **For `err=` this is different:** `err=continue` means "no retries, go on".
  - `loop` (`this`) jumps back to the last label, and `back` (bare key `end`) returns to the line after the last jump, like a subroutine return.
  - `cancel`, `cancelall`, `cancelside`, `closemarket`, `closeall`, `closeside` first cancel orders or close positions, then stop the alert (`cancel` continues).
- **Errors:**
  - A failed line is retried per the exchange settings (`retries=`, `timeout=` override that).
  - **By default the alert then continues with the next line.** Use `err=abort` on lines where later lines must not run without them, typically the entry.
- **Loop limits:** `max=N` stops a loop or repeat after N rounds; `retrydelay=3s` waits before a repeat or back jump; `maxtime=30s` (`time=`) limits by time since the alert fired.
- **Waiting:** `delay=0.5s` (`wait=`, also `m`/`h`, or `%` of the bar time).
- **Wait-until patterns:**
  - `iforder=retry id=ENTRY retrydelay=3s maxtime=1m iftimeout=cancelall` repeats the check while the order is open and cancels everything after one minute;
  - `ifpos=retry retrydelay=1s maxtime=5s iftimeout=timeout` waits until the position is closed.
- **Runtime conditions:** `if=(_rsi > 70) else=skipShort`. Without `else=`, a false condition just skips that one line. The operators are the same as in `[if]` (section 8).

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
3. **Check it** with the bundled checker, the extension's own parser (Node 18+; nothing is executed):

   ```
   node scripts/check.js script.txt --name "ENTRY LONG" [--side short] [--accounts "BYBIT:main,sub1"] [--presets "EXITS"]
   ```

   It prints `line N: error|warning: text` and exits with code 1 on errors. Check unified scripts with `--side long` and `--side short`. Warnings also flag what only goes wrong at runtime: keys that a line without an action drops, `ap=` misuse, `p=`/`q=` without a side, and the `sl`/`tp` reference price pitfalls of sections 4 and 5.
4. **Fix every error.** Explain or remove every warning.
5. **In the ProfitView repo only:** also run `node _tests/syntax.js script.txt --run --side long` to dry-run against a mocked Bybit Demo account and see the exact order requests.
6. **When you hand the script over,** state which TradingView message triggers it and what each part does, in one or two sentences.

## 13. When an alert doesn't run

The script is often fine. Check the ProfitView log (each alert has an id like `[R12]`) for these first:

- **"Too much time between firing and running of alert!"**: the most common cause of a missed signal. *Maximum time since alert fired* (General Options, default **60 s**) is a safety feature: a signal that reaches ProfitView more than that many seconds after TradingView fired it is dropped, so a stale signal can't open a position at a price that moved on. TradingView sometimes delivers late, and so do an unstable connection or a busy computer. The log line "Received Alert ... (Ns slippage)" shows the delay of every alert. Raise the limit to what the strategy can tolerate; `0` turns the check off, which isn't recommended for live trading.
- **"No matching PV alert found" / "Running of legacy alerts disabled!"**: the message didn't name a preset (check the spelling and the parameters, `ENTRY(side=long)`), so ProfitView tried to run it as a legacy alert. With *Disable legacy alerts* switched on (General Options), it is then ignored.
- **A `FILTER:` / `LEGACY FILTER:` warning:** a bar, repeat or lock filter of the preset or the General Options held the alert back.

## Reference files (read when needed)

- `reference/commands.md`: every key with aliases, values, defaults and notes.
- `reference/control-flow.md`: exact execution semantics (jumps, errors, retries, multi-account, parallel runs, presets).
- `reference/examples.md`: checked example scripts for common strategies.
