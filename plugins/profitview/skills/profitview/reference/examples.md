# Example scripts

Every block here passes the extension's parser for both sides (a test in the ProfitView repo checks that). `<!-- name: X -->` shows the PV Alert name a unified example is meant for. Replace the account names, percentages and offsets with your own.

## Entries

### Market entry with stops on the order (Bybit and other stops-on-fill exchanges)

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% lev=5 market err=abort sl=[-]1% tp=[+]2%
```

### Limit entry below/above the price, stops measured from the order price

`p` in `sl=p[-]1%` is the order price (same as `slref=price`). Without it the stops would be measured from bid/ask, and `sl` would land on the entry price.

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% lev=5 p=[-]0.2% sl=p[-]1% tp=p[+]2% id=[id]-ENTRY err=abort
```

### Close with a stop limit, triggered relative to the limit price

On a close, `stop=` is measured from the position entry price. `stop=p+0.1%` measures it from the limit price `p=` instead (same as `stop=0.1% soref=price`). For a long position:

```pv
close p=2% stop=p+0.1% id=TP
```

### Post-only entry that keeps re-posting for 3 minutes, then cancels the rest

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% lev=5 p=[-]0.05% postrep=3m id=[id]-ENTRY save err=abort
iforder=retry id=[id]-ENTRY retrydelay=5s maxtime=4m iftimeout=cancel
```

### Flip: close the opposite side first, never add to the same side

The OCC idiom:
- `nopos` (nothing open) jumps straight to the entry;
- `wrongside` (a position on the same side is already open) stops the alert;
- otherwise the opposite position is closed at market and the entry follows.

Don't flip with one non-reduce order of double size (`close=[!side] q=200% reduce=0`, older guides show it). Not every exchange supports that order. Closing first and then entering, as here, works everywhere.

<!-- name: ENTRY_LONG -->
```pv
marketclose=[!side] nopos=entry wrongside=abort
delay=1s
:entry
cancel
[side]=10% lev=5 market err=abort retries=2 sl=[-]1% tp=[+]2%
```

### Flip whatever is open (no side from the signal)

When the script doesn't know the side (a "flip" button, a scheduled run, one alert for any position), close without a side filter and branch on the closed position. The close reads the position once and `ifshort=` jumps after it, so no separate `ifpos=` check (and its extra request) is needed. `save` + `@lastqty` reopen exactly the closed size; `err=abort` stops before a reopen if the close failed. This is the Flip All of the positions page.

<!-- name: FLIP -->
```pv
cancel
marketclose save ifshort=goLong nopos=abort err=abort
short=@lastqty market
exit
:goLong
long=@lastqty market
```

With `a=acc1,acc2` instead of `ap=`, don't branch like this: a conditional jump is decided for all accounts of the line together (SKILL.md section 9, "Several accounts"). Use `ap=`, or one block per side with the accounts of that side.

### Flip only positions this strategy opened (by order id), for several layers

The first line, key by key:
- `marketclose=[!side]` closes the position on the side opposite to the entry, at market;
- `nopos=entry`: nothing open **at all** → straight to the entry. `nopos` looks before any filter; `iffound` / `ifnone` would judge the filtered result;
- `wrongside=abort`: the open position is on the other side than the filter `[!side]`, i.e. already on the entry side → stop, don't add;
- `checkid=[id]`: before closing, open orders whose id starts with `[id]` must exist. Every order of this strategy is named after the alert (`[id]-ENTRY`, `[id]-TP`, `[id]-SL` …), so that tells whether the position is this strategy's;
- `wrongid=abort`: no such order → stop, a position of another strategy is never flipped.

`checkid` only works on closing commands, a check (`ifpos=`) ignores it. It needs real orders with ids: an SL/TP set on the entry order (stops-on-fill) has none. So place the TP/SL as separate orders with `id=[id]-TP` / `id=[id]-SL` when using this. Any side counts.

<!-- name: ENTRY_LONG -->
```pv
marketclose=[!side] nopos=entry wrongside=abort checkid=[id] wrongid=abort
delay=1s
:entry
cancel id=[id]
[side]=10% lev=5 market id=[id]-ENTRY err=abort
```

### Only enter when flat

<!-- name: ENTRY_LONG -->
```pv
ifpos=abort
[side]=10% lev=5 market err=abort sl=[-]1% tp=[+]2%
```

### Risk-based size: lose at most `_risk` % of the account at the stop

The TradingView message sends the stop price and leverage, e.g. `ENTRY(side=long,sl=61500,lev=10)` plus the OHLC line (for `close`). The first line gives defaults for the variables. Brackets don't nest, so the sign placeholder goes in front: `[-][…]`. For a long, `_sl/close-1` is negative, so the line resolves to `q=--5.06%`, and a double minus reads as plus. For a short both signs flip, giving `q=+5.06%`.

<!-- name: ENTRY_LONG -->
```pv
#risk:2,lev:10
[side] q=[-][_risk / (_sl/close-1) / _lev]% lev=_lev market err=abort sl=_sl
```

`sl=_sl` reads the stop price from the variable when the order is placed. The quantity needs the brackets, because its formula has to be calculated first.

## Exits

### Separate stops after a market entry (exchanges without stops on the entry order)

On a closing order, `sl`/`tp` (the trigger) and `p` (the limit price) are measured from the position's entry price. A limit TP therefore needs its own `p=`, here trigger at +1.9% and limit at +2%. Without `p=` the limit would sit at the entry price and fill as a taker. Alternatively use `market`.

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% lev=5 market err=abort
delay=0.5s
close sl=[-]1% market id=[id]-SL expect
close tp=[+]1.9% p=[+]2% id=[id]-TP expect
```

### Stops from indicator plots (OCC style: limit SL, market SL as backup, TP)

`_sl`/`_tp` come from the alert's plot data (`#…,sl:{{plot_0}},tp:{{plot_1}}`).

<!-- name: ENTRY_LONG -->
```pv
close=[side] sl=_sl[-]0.5 p=@[_sl] id=[id]-LSL expect
close=[side] sl=_sl[-]0.06% market id=[id]-MSL expect
close=[side] tp=_tp[-]0.45% p=@[_tp] id=[id]-TP expect
```

### Exit signal: close the position and clear its orders

```pv
cancel
marketclose
```

### Take half off, then move the stop to break-even

`sl=0` on a closing order means "at the entry price" (`pr=pos` is the default there).

```pv
close=50% market err=abort
cancel=sl
close sl=0 market id=BE expect
```

### Close only if in profit

```pv
ifnopos=abort minpl=0
marketclose minpl=0
```

## Checks and branches

### Branch by the open position's side (unified)

<!-- name: SIGNAL_LONG -->
```pv
ifnopos=flat if[side]=same if[!side]=opposite
:flat
echo="no position"
exit
:same
echo="already [side]"
exit
:opposite
echo="position is [!side]"
```

### Wait until a position is gone, then continue (max 5 s)

```pv
marketclose
ifpos=retry retrydelay=1s maxtime=5s iftimeout=timeout
echo="closed"
exit
:timeout
echo="still open after 5s" n=telegram:"close failed on {sym}"
```

### No trading at the weekend or at night (preprocessor)

```pv
[if weekend or hour >= 22 or hour < 6]exit[end]
long=10% market
```

### Runtime condition on a variable

`if=` is evaluated when the line runs. Without `else=` a false condition only skips that line.

```pv
if=(_rsi > 70) else=done
short=5% market
:done
```

## Loops

### Limit entry loop with market fallback (wiki pattern)

<!-- name: ENTRY_LONG -->
```pv
update
cachedbalance
:limitLoop
[side]=10% lev=5 leftover id=entry post ifrejected=retry p=[-]0.25 maxslip=0.5% ifslip=badPrice maxtime=5m iftimepos=main iftimeout=tooLong
delay=10s
cancel id=entry save ifnone=main
loop jumpdelay=0 max=30
:badPrice
ifpos=main b=[side]
exit
:tooLong
[side]=10% lev=5 market leftover
delay=0.5s
:main
close sl=[-]1% market id=SL expect
```

### Counter / DCA with a global variable

```pv
ifpos=dca
set=$buyin:3
:dca
inc=$buyin:2
long q=1% qr=$buyin market
```

## Several accounts

### Same entry in parallel on several accounts

```pv
ap=main,scalp
cancel
long=10% lev=5 market err=abort sl=-1% tp=2%
```

### Different size per account

```pv
ap=main,scalp
long=5%,10% market err=abort
```

### All accounts of the exchange, from the TradingView message

The message is `ENTRY(ap="[accs]",side=long)`. Inside the preset nothing account-specific is needed:

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% market err=abort sl=[-]1% tp=[+]2%
```

## Presets that call each other

### Entry preset that reuses a shared exit preset

`run=` waits for the called preset; it inherits market, account and defaults. The name must belong to an existing PV Alert, which the checker reports otherwise (pass your preset names with `--presets`).

<!-- name: ENTRY_LONG -->
```pv
cancel
[side]=10% lev=5 market err=abort save
run=EXIT
```

## Positions page forms (what ProfitView itself generates)

### Open with limit, post-only, entry id and stops on fill

```pv
acc=bybit-demo:BTCUSDT:main
long=10% lev=5 price=-0.1% postrep=1m id=ENTRY sl=p-1% tp=p+2%
```

### Close 50% with a limit at the best price

```pv
acc=bybit-demo:BTCUSDT:main
close=long price=0.1% pr=ask postrep=1m quantity=50%
```

### Market close everything listed on several accounts

```pv
ap=bybit-demo:BTCUSDT:main,bybit-demo:BTCUSDT:scalp
cancel
marketclose
```
