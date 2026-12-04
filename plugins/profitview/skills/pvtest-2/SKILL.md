---
name: pvtest-2
description: Test part 4,13 of the ProfitView alert syntax skill.
---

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

## 13. When an alert doesn't run

The script is often fine. Check the ProfitView log (each alert has an id like `[R12]`) for these first:

- **"Too much time between firing and running of alert!"**: the most common cause of a missed signal. *Maximum time since alert fired* (General Options, default **60 s**) is a safety feature: a signal that reaches ProfitView more than that many seconds after TradingView fired it is dropped, so a stale signal can't open a position at a price that moved on. TradingView sometimes delivers late, and so do an unstable connection or a busy computer. The log line "Received Alert ... (Ns slippage)" shows the delay of every alert. Raise the limit to what the strategy can tolerate; `0` turns the check off, which isn't recommended for live trading.
- **"No matching PV alert found" / "Running of legacy alerts disabled!"**: the message didn't name a preset (check the spelling and the parameters, `ENTRY(side=long)`), so ProfitView tried to run it as a legacy alert. With *Disable legacy alerts* switched on (General Options), it is then ignored.
- **A `FILTER:` / `LEGACY FILTER:` warning:** a bar, repeat or lock filter of the preset or the General Options held the alert back.
