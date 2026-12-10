# Command reference

Generated from the command data of ProfitView 1.3.111. Keys are case-insensitive, every alias works the same.
**Cmd**: is a command by itself (runs an action). **Def**: may stand in a line of its own to set the default for all following lines.

## Exchange, symbol, account

### `a=` (`acc`, `account`): Account

Def, default `*`, values: Account Name(s) / (no special characters!)

The account to use for this command (as defined under  Accounts on the left)
Multiple account names can be specified as comma separated list: a=acc1,acc2,acc3
For different exchanges/symbols per account use: a=ex1:sym1:acc1,ex2:sym2:acc2
If 'ex' or 'sym' is left empty the current defaults (first local, then General Options) are used, alternatively a=ex1:acc1,ex2:acc2 is possible!
Example:
ex=bybit-demo sym=btcusdt acc=bybit:acc1,acc2,acc3
(equals acc=bybit:btcusdt:acc1,bybit-demo:btcusdt:acc2,bybit-demo:btcusdt:acc3)
Note: When multiple accounts are specified, each command is repeated per account sequentially which introduces time slippage between the accounts, thus for all time critical operations the alternative option ap= should be used! (see below)
Note: Besides time slippage also conditional options (ifnone/iffound/iferror etc.) work different over multiple accounts – for "success" the command has to be successfully completed for all accounts, for "failure" just one error within all accounts is enough, thus again the alternative option ap= should be used in these cases as the control flow will be completely individual for each account!
The jump is taken after the last account of the list; the cancel/close modes of err= (err=cancelall etc.) run right away for each failed account.
Note: Empty account names are ignored (eg. ap=def,[accs bybit:*strat1],[$myAccVar] could resolve to ap=def,,)

> With a list (`a=acc1,acc2`) every line runs once per account, sequentially. Jumps are decided after the last account, and one account is enough: one failed account takes the error jump, one matching account a conditional jump (`iflong=`, `wrongside=`, `iftimeout=` …); cancel/close targets run right away on that account. Success jumps need all accounts to succeed. Prefer `ap=` for trading.

### `ap=` (`par`, `parallel`): Account Parallel

Cmd, values: Account Name(s) / (no special characters!)

Similar to a= above, but everything after the ap= line branches out, almost like separate alerts: one independent run per entry (an account name, or ex:sym:acc with its own exchange and symbol).
The first entry continues in the current run, the others start in parallel (the log shows the branch after the alert name, eg. ENTRY_LONG-2:4 @ sub1 = branch 2, line 4).
Example: ap=bybit:btcusdt:main,binanceft:btcusdt:sub1 in the first line, followed by the normal script
Consequences:
lines before ap= run only once;
defaults and local _vars set before it are copied into every branch, after that each branch changes only its own copy, while global $vars stay shared;
each branch has its own jumps, conditionals, retries and err= handling, so one branch aborting doesn't stop the others (unlike a=, where one account decides the jump for all);
list values follow the entries (ap=a1,a2 with q=5%,10%);
only in a line without an action (alone or with new defaults like ex=, sym=), once per alert, and not together with a= – the syntax check warns about all three;
keep loops below the ap= line: a jump back above it re-runs the earlier lines in every branch and only logs an error at the ap= line.
Note: [accs] lists all accounts of the exchange, eg. ap=[accs] (see Unified Alerts)

### `e=` (`ex`, `exchange`): Exchange

Def, default `Exchange Name from Alert`, values: <exchange>

The receiving exchange for this command
Available: binance, binanceus, binanceft, binanceft-testnet, bitfinex, bybit, bybit-demo, bybit-testnet, coinbase, coinbase-sandbox, deribit, deribit-testnet, gemini, gemini-sandbox, kraken, krakenft, krakenft-demo, kucoin, kucoinft, oanda, oanda-sandbox, okx, okx-demo, phemex, phemex-testnet, poloniex, simplefx, simplefx-demo
Note: When targeting multiple accounts via comma separated list in a= or ap= the exchange can be specified per account in the same way! (and in the same order as for a= / ap=)
Note: It is highly recommended to use the  Symbol button (found in the alert editor and under the account options) to insert exchange and symbol options conveniently and safely!

### `s=` (`sym`, `symbol`): Symbol

Def, default `Chart Symbol from Alert`, values: <symbol> (BTCUSDT / ETHEUR / ...)

Market on the receiving exchange to be targeted by this command – on margin exchanges specify sym=* with check=pos or close=pos to target all markets on the selected exchange!
Note: When targeting multiple accounts via comma separated list in a= or ap= the symbol can be specified per account in the same way! (and in the same order as for a= / ap=)
Note: It is highly recommended to use the  Symbol button (found in the alert editor and under the account options) to insert exchange and symbol options conveniently and safely!


## Placing orders

### `b=` (`book`, `side`): Book

Cmd, values: buy / long ; sell / short

The side of the market this order should be placed on (for limit/market opening orders) or side to filter by (for c/ch=order and c/ch=pos)
Supported shorthands: long=50% for side=long q=50% // sell=10$ for side=sell q=10 unit=currency // marketlong=50% for side=long q=50% type=market, the same with marketshort=, marketbuy= and marketsell=
Note: Use buy/sell for spot markets and long/short for margin – especially important when an exchange/market supports both!

> `long`/`short` = margin/derivatives, `buy`/`sell` = spot. A line with `p=`/`q=` but no side is an error.

### `buy=`: New Buy Order

Shorthand for side=buy quantity=... (default 100%)

> Not in the in-app reference table (doc review B2).

### `cbrate=`: Callback Rate

values: <number>

Binance Futures / OKX only: Callback rate (distance) for trailing stops (Binance: min 0.1, max 5 – where 5 = 5%)
Note: This value can be automatically calculated if you specify both so=123 (activation price) and ts=1% (trailing distance) instead!

### `crossed=` (`cross`): Margin Type Crossed

Shorthand for margintype=crossed

> Not in the in-app reference table (doc review B2).

### `fifo=`: FIFO

default `1`, values: 0 / off / false ; 1 / on / true

SimpleFX only: Set FIFO order flag (true by default)
Note: If specified without a value it defaults to on/true, eg. fifo equals fifo=1!

### `fp=` (`fixed`, `fixedp`, `fixedprice`, `eq`): Fixed Price

values: Static: <number> / Random: <min>-<max>

Fixed price for which to place an order or filter by it (if used with cancel/check orders/positions command – more info in our guide! )
Note: When targeting multiple accounts via comma separated list in a= or ap= the quantity can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)

### `gsl=` (`guaranteed`): Guaranteed Stop-Loss

default `0`, values: 0 / off / false ; 1 / on / true

OANDA only: Used together with sl/stoploss (see further below) to place a guaranteed stop loss (for higher fees)
Note: If specified without a value it defaults to on/true, eg. gsl equals gsl=1!

### `h=` (`hidden`, `iceberg`): Hidden/Iceberg

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Binance / Binance US: Portion of the order to be invisible
Bitfinex: Whether the order should be hidden (eg. h=1 = whole order invisible)
Deribit / KuCoin Futures: Portion of the order to be visible, rest will be hidden (eg. h=0 = whole order invisible)

### `id=` (`custom`, `name`): Order ID

values: Anything (excluding special characters)

Give the order a custom ID (if used with an order placing command) or filter by it (if used with cancel/check orders command) – for c/ch=order a comma separated list can be specified to check for any matches!
Note: When used with a cancel/check orders command the app checks if an order ID starts with any of the listed IDs – also supports wildcards eg. id=1H*SL,*TP
Native support: Binance, Binance Futures, Bybit, Deribit, Gemini, KuCoin, KuCoin Futures, OANDA, OKX, Phemex, SimpleFX
Using ID Cache: Bitfinex, Coinbase Pro, Kraken, Kraken Futures, Poloniex
Note: If you are using IDs with exchanges that rely on the ID Cache please make sure to check the Custom Order ID Cache Time option under General Options!
Note: As most exchanges require every order ID to be unique over a certain timeframe, clever mechanisms have been built in that "uniquify" every ID with a combination of alert/event id, command number and current timestamp etc. – if despite all of this you still receive an error about a duplicate order ID this usually points to a problem of running multiple app instances in parallel that try to place orders at the same time!

### `ismargin=` (`margin`): Is Margin Trade

Def, default `0`, values: 0 / off / false ; 1 / on / true

Place as margin order instead of spot; alternative to b=long/short
Note: If specified without a value it defaults to on/true, eg. margin equals margin=1!

### `iso=` (`isolated`): Isolated

Def, values: 0 / off / false ; 1 / on / true

Binance / KuCoin Margin: Use isolated margin (instead of crossed) with spot margin order or transfer command (see transfer below)
Note: If specified without a value it defaults to on/true, eg. iso equals iso=1!

### `l=` (`lev`, `leverage`): Leverage

Def, values: <number> (>= 0)

Leverage, multiplying the available balance while increasing risk (!)
For cross margin – see mt=crossed further below!
Where leverage can be changed: Binance Futures, Bitfinex, Bybit, Kraken, Kraken Flex Futures, KuCoin Futures, OANDA, OKX, Phemex
Where leverage is queried (when not given): Binance Futures, Bybit, Kraken Flex Futures, OANDA, OKX, Phemex
Note: When targeting multiple accounts via comma separated list in a= or ap= the leverage can be specified per account in the same way! (and in the same order as for a= / ap=)
NOTE: Only acts as a filter when used with c/ch=pos! That includes a lev= from a default line, so put it on the order line when the script also closes or checks positions.

> With a variable only `*` and `/` are allowed (`lev=_lev`, `lev=lastlev*2`). In scripts prefer the alias `lev=`.

### `lc=` (`levcalc`): Leverage for Calculation

default `1`, values: <number> (>= 1)

Override the amount of leverage used for internal quantity calculation for this order, ignoring what was auto detected (if supported) or specified via l= (see above)
lc=1 makes a quantity exact. Without it several exchanges (eg. Binance Futures, Kraken Futures, OKX) multiply even an absolute quantity by the leverage, so reuse a saved quantity always with the @: q=lastqty@ (or q=@lastqty since 1.3.110), or a share of it with q=100%l (see q)
Supported shorthands: q=_var@ or q=@_var for q=_var levcalc=1 // q=@123 for q=123 levcalc=1 // q=50%l for q=lastqty@*0.5
Which exchange applies the leverage to what, in our guide

### `limit=`: Order Type Limit

Shorthand for type=limit

> Not in the in-app reference table (doc review B2).

### `long=`: New Long Order

Shorthand for side=long quantity=... (default 100%) (margin trade!)

> Not in the in-app reference table (doc review B2).

### `lq=` (`leftover`): Leftover Quantity

default `0`, values: 0 / off / false ; 1 / on / true

If set to 1 will use previously saved "leftover" quantity from an unfilled or only partially filled order – see option save= below for more information (useful for trailing limit entry loops, optionally in conjunction with max slippage)
Note: If specified without a value it defaults to on/true, eg. leftover equals leftover=1!

### `lr=` (`lref`): Leverage Reference

Def, values: custom<number> / _name / $name

Specifies from which custom plot data to take an optional multiplier by which the given leverage (see leverage= above) is multiplied
Note: Since version 1.3 instead of using the reference options you can specify custom plot variables directly in the original parameters – in this case l=_someplot, optionally with a multiplier (*) or divider (/) eg. l=_someplot*3
See Price Reference below for info on custom plot names!

### `market=`: Order Type Market

Shorthand for type=market

> Not in the in-app reference table (doc review B2).

### `marketbuy=`: New Buy Order (Order Type Market)

Shorthand for side=buy type=market

> Not in the in-app reference table (doc review B2).

### `marketlong=`: New Long Order (Order Type Market)

Shorthand for side=long type=market

> Not in the in-app reference table (doc review B2).

### `marketsell=`: New Sell Order (Order Type Market)

Shorthand for side=sell type=market

> Not in the in-app reference table (doc review B2).

### `marketshort=`: New Short Order (Order Type Market)

Shorthand for side=short type=market

> Not in the in-app reference table (doc review B2).

### `maxp=` (`maxprice`): Max Price

Def, values: <number>

Set absolute minimum and/or maximum limits for relative price calculations
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `maxq=` (`maxquantity`): Max Quantity

Def, values: <number>

Set absolute minimum and/or maximum limits for relative quantity calculations
(specified in contracts or the markets native "currency")
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `minp=` (`minprice`): Min Price

Def, values: <number>

Set absolute minimum and/or maximum limits for relative price calculations
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `minq=` (`minquantity`): Min Quantity

Def, values: <number>

Same values as `maxq=`.

### `msle=` (`maxslipex`): Max Slippage Exchange

values: Static: <percent>% / Random: <min>%-<max>%

Bybit only: Maximum price slippage to be allowed for market order to be filled at (allowed range 0.05% to 2.0%)

### `mt=` (`margintype`): Margin Type

Def, values: isolated / iso ; crossed / cross ; borrow / repay

Binance Futures / Bybit / Kraken Flex Futures / OKX / Phemex: Switch symbol margin type to specified type when placing this order
Binance / KuCoin Margin: borrow = auto borrow margin order, repay = auto repayment after order filled
Note: Only Bybit and Phemex currently support auto detection of the margin type if this option is NOT supplied!
Note: Kraken Futures cross margin does not support custom leverage!

### `p=` (`price`): Price

Def, default `0`, values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Amount to undercut or overcut the top order in the book – either by percentage or absolute price!
The sign is the direction: negative = below, positive = above the reference price, which is the bid for buys and the ask for sells (pr= changes it): p=-0.1% is 0.1% below the bid, p=@62000 an absolute price. Unified: p=[-]0.1%
On a closing order with sl= / tp= the reference is the position entry price (or an own pr= of the line), so a limit TP needs its own p=: close tp=[+]1.9% p=[+]2%
Note: When targeting multiple accounts via comma separated list in a= or ap= the price can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: For relative ranges both values have to be specified in % eg. q=2%-5%!
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)
Supported shorthands: p=-1%p for p=-1% pr=pos // p=-1%l for p=-1% pr=lastprice

> With a variable only `+`/`-` (`p=_entry+10`). On a close with sl/tp, `p=_var` sets the own `pr=` of the line, a `pr=` of a default line does not.

### `pb=` (`bound`): Price Bound

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

OANDA only: Worst market price allowed for an order to be filled at
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)

### `pm=` (`posmode`): Position Mode

Def, default `auto`, values: normal / oneway ; hedge / hedged ; auto

Binance Futures / Bybit / OKX Futures & Swap / Phemex only: Position mode for order or to filter by (for c/ch=pos; Binance only)
Note: Will switch hedge mode on or off if necessary – auto (default!) will place the order according to current state!

### `post=`: Order Type Post

Shorthand for type=post

> Not in the in-app reference table (doc review B2).

### `postrep=` (`postrepeat`, `postretry`): Order Type Post and Repeat/Retry

Shorthand for type=post ifreject=repeat (optionally maxtime=#)

> Not in the in-app reference table (doc review B2).

### `pp=` (`protect`): Price Protect

values: 0 / off / false ; 1 / on / true

Binance Futures (stop order) only: When price reaches the stop price, the difference between mark and contract price cannot be larger than the "trigger protect" of the symbol
Note: If specified without a value it defaults to on/true, eg. pp equals pp=1!

### `pr=` (`priceref`): Price Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.

### `q=` (`amount`, `quantity`, `size`): Quantity

Def, default `100%`, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Portion of the balance or position (for c=pos) that should be used for the order
(based on available balance, use y=equity to base on total account equity or y=pos to base on position size – see yield option below!)
For absolute values see unit option below and find more info in our guide!
Supported shorthands: q=50%p for q=50% yield=pos // q=50%e for q=50% yield=equity // q=50$ for q=50 unit=currency //
q=_var@ or q=@_var for q=_var levcalc=1 // q=@123 for q=123 levcalc=1 // q=50%l for q=lastqty@*0.5
(the suffixes also work with variables and lists, eg. q=_risk%e/3 or q=10%e,20%e)
Reusing a saved quantity (see save): write it with the @, q=lastqty@ (or q=@lastqty since 1.3.110), or a share of it with %l (q=100%l, q=50%l).
The @ means the exact quantity: it turns the leverage calculation off (lc=1). Without it several exchanges (eg. Binance Futures, Kraken Futures, OKX) multiply even an absolute quantity by the leverage.
Note: Before 1.3.110 %l took the balance as its base, use lastqty@ there.
Note: When targeting multiple accounts via comma separated list in a= or ap= the quantity can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: For relative ranges both values have to be specified in % eg. q=2%-5%!

> With a variable only `*` and `/` are allowed (`q=_qty*2`, `q=_risk%`).

### `qr=` (`qref`, `sizeref`): Quantity Reference

Def, values: custom<number> / _name / $name

Specifies from which custom plot data to take an optional quantity multiplier
Note: Is applied after the regular quantity parameter is resolved – eg. q=50% qref=_someplot will first calculate the quantity for half the available balance and if the custom plot data contains the value 0.2 for example, the final quantity would be 0.2 times (20%) of that 50% available balance = 10%
Note: Since version 1.3 instead of using the reference options you can specify custom plot variables directly in the original parameters – in this case q=_someplot, optionally with a multiplier (*) or divider (/) eg. q=_someplot*3 or as percentage q=_someplot%*3
See Price Reference above for info on custom plot names! (in addition you can use lastqty to reference the leftover quantity or filled to reference the filled quantity from a previous order saved with the save command)

### `r=` (`reduce`): Reduce

default `0 ; 1 (for c=pos!)`, values: 0 / off / false ; 1 / on / true

Binance Futures / Bybit / Deribit / Kraken / Kraken Futures / KuCoin Futures / OANDA / OKX / Phemex: Place order with reduce only flag so it cannot increase or flip position
(or filter by it if used with cancel/check orders command – more info in our guide! )
Note: Enabled by default for position closing orders, so for c=pos there is no need to specify reduce!
As a cancel/check filter: cancel reduce picks the reduce-only (closing) orders, cancel reduce=0 the others (entries)
Note: Where supported special position closing orders are used automatically for c=pos which are usually exempt from load shedding while "reduce only" orders can fail!
Note: If specified without a value it defaults to on/true, eg. reduce equals reduce=1!
Warning: OKX Portfolio margin has no native reduce-only support: the exchange ignores the flag (also on SL/TP attached to the entry), so a resting closing order or stop opens the other side if the position was closed otherwise before – cancel exits whenever you close!

### `sell=`: New Sell Order

Shorthand for side=sell quantity=... (default 100%)

> Not in the in-app reference table (doc review B2).

### `short=`: New Short Order

Shorthand for side=short quantity=... (default 100%) (margin trade!)

> Not in the in-app reference table (doc review B2).

### `t=` (`type`): Order Type

default `limit`, values: limit / market / fok / ioc / post / day / settle / open / close

Limit: Place order on the books waiting to be filled for price p
Market: Fill order immediately for whatever prices are available (p is ignored – slippage and taker fees!)
FOK: Fill Or Kill orders will be cancelled if they cannot be filled immediately completely
IOC: Immediate Or Cancel orders can be partially filled – any remaining portion is cancelled
Post: If any part of the order would be filled immediately (for price p) the whole order will be cancelled (forces maker rebate)
Day (OANDA): "Good For Day", will be cancelled at 5pm EDT (New York)
Settle (Kraken): Settle position(s) at the original order price Click here for more info from Kraken!
Supported shorthands: limit for type=limit // market for type=market // post for type=post // postrep/postrepeat/postretry for type=post ifreject=retry
Open / Close: Can be used together with c=order for specific order types – open targets limit/opening orders, close targets stops/closing orders

> Not a default key: `t=market` in a default line is ignored, put it on the action line.

### `u=` (`unit`): Unit

default `contracts`, values: contracts / ct ; currency / ccy

Unit to be used for absolute values in the provided quantity (q) and min/max position size (mins/maxs) parameters (ignored for percentages!)

### `y=` (`equity`, `yield`): Yield

Def, default `free ; pos (for c=pos)`, values: free / balance ; total / equity ; pos / possize

Which part of equity to use as base for relative quantity calculations – default for c=pos is pos, otherwise free!
free / balance: Available free balance excluding open positions
total / equity: Total account equity including all profit and loss
pos / possize: Size of current open position (default for c=pos)

### `yp=` (`addpos`, `usepos`, `yieldpos`): Yield / Add Position

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Portion of an open position (specified as percent) you want to add to the calculated order size – if an absolute amount is specified it will be added directly to the raw order quantity
Note: If no open position is found for the same symbol a warning is logged and the order is placed with the originally calculated amount!


## Stops, take profit, trailing

### `sl=` (`stoploss`): Stop Loss

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Bybit / OANDA / OKX / Phemex / SimpleFX: Can be used as option with opening order to set TP/SL on-fill (managed by the exchange)!
On other exchanges sl= / tp= on an opening order turn that order itself into a stop / take profit order (eg. Binance Futures), so place the entry first and the exits as separate close sl=… / close tp=… lines there (stops-on-fill per exchange )
Binance spot/margin: sl= and tp= together place an OCO exit order on the opposite side, so after a buy buy=100% sl=-2% tp=2% sells the bought coin
The sign is the direction: for a long sl=-1% tp=2%, for a short sl=1% tp=-2%, unified sl=[-]1% tp=[+]2% – sl=1% on a long puts the stop above the price
On an opening order the offset is measured from the bid/ask (or pr=), not from the order price. With a p= offset measure from the order price with the p prefix: long=10% p=-1% sl=p-1% tp=p+2% (unified sl=p[-]1% tp=p[+]2%), otherwise sl=-1% lands exactly on the entry price. The longer slref=price tpref=price does the same
On a closing order (close sl=) it is measured from the position entry price, or from an own pr= of the line (close sl=_sl p=_sl); sl=0 = break-even
Absolute: sl=@61500 needs no sign
All Spot: Place stop loss option with main buy/sell
All Margin: Place buy/sell order when price hits stop price (or close position with c=pos, also see pr above)
(or filter by it if used with cancel/check orders command – more info in our guide )
Note: When targeting multiple accounts via comma separated list in a= or ap= the stop loss can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)
Supported shorthands: sl=p-1% for sl=-1% slref=price (p = order price, eg. with an entry offset p=-1%) // sl=mark-1% for sl=-1% slref=mark (any price reference) // sl=-1%p for sl=-1% slref=pos (same for tp / so / ts)

### `slref=`: Stop Loss Price Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.

> `slref=price` (or `slref=p`) = measure the stop from the final order price (needed when the entry has a `p=` offset). Shorter: `sl=p-1%`. Also works in a default line.

### `so=` (`stop`): Stop Order

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Bybit / OKX / Phemex: Place buy/sell order when price hits stop price, can be used with normal orders to place as stop instead of SL/TP attributes with main order or OCO
Binance / Binance Futures / Bybit Inverse Futures & Inverse Perpetual / OKX / Phemex: Same as above, can be used in conjunction with trailing stop (ts=123) to specify activation price
Coinbase / Gemini / KuCoin / KrakenFT / OANDA / Phemex: Place buy/sell order when price hits stop price (plain stop/conditional order; often same as SL stop)
Note: When targeting multiple accounts via comma separated list in a= or ap= the stop can be specified per account in the same way! (and in the same order as for a= / ap=)
Note: For custom OHLC/variable stop price reference see soref above!
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)
Supported shorthands: so=p+0.1% for so=0.1% soref=price (eg. close=pos p=2% so=p+0.1% triggers relative to the close order price instead of the position entry price) // so=1%p for so=1% soref=pos

### `soref=`: Stop order Price Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.

### `sr=` (`stopref`): Stop Reference

default `last`, values: last / mark / index

Bybit / Deribit / Kraken Futures / KuCoin Futures / OKX / Phemex: Which contract reference price type should be used to trigger this stop (default: last)
Binance Futures: "mark" or "contract" (default: contract)
Note: For custom OHLC/variable stop price reference see soref above!

### `tp=` (`takeprofit`): Take Profit

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Bybit / OANDA / OKX / Phemex / SimpleFX: Can be used as option with opening order to set TP/SL on-fill (managed by the exchange)! On other exchanges place it as a separate close tp=… line, see sl above.
The sign is the direction: for a long tp=2%, for a short tp=-2%, unified tp=[+]2%
On an opening order measured from the bid/ask (or pr=), with a p= offset write it from the order price: tp=p+2% (unified tp=p[+]2%, same as tpref=price)
On a closing order (close tp=) the trigger is measured from the position entry price, and so is the limit price p: a limit TP needs its own p=, otherwise the limit sits at the entry price and fills as a taker – close tp=[+]1.9% p=[+]2%, or use market
Absolute: tp=@66000 needs no sign
All Spot: Place take profit with main buy/sell
All Margin: Place buy/sell when price hits stop price (or close position with c=pos, also see pr above)
(or filter by it if used with cancel/check orders command – more info in our guide! )
Note: When targeting multiple accounts via comma separated list in a= or ap= the take profit can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)

### `tpref=`: Take Profit Price Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.

> `tpref=price` (or `tpref=p`) = measure the TP from the final order price. Shorter: `tp=p+2%`. Also works in a default line.

### `ts=` (`trailing`): Trailing Stop

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Binance / Binance Futures / Bitfinex / Bybit / Deribit / Kraken / Kraken Futures / OANDA / OKX / Phemex: Trailing stop offset (trailing starts immediately when placed!)
Binance / Binance Futures / Bybit Inverse Futures & Inverse Perpetual / OKX / Phemex: Optionally specify activation price via so=123!
(usually used with close position c=pos, also see pr above)
Note: Never an attribute of an opening order on any exchange – place it on the open position: close ts=1% stop=[+]1%. On Bybit ts= is the trailing distance (the sign doesn't matter) plus an optional activation price stop= (so=), both set on the position
Note: When targeting multiple accounts via comma separated list in a= or ap= the trailing stop can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)

> Binance Futures / OKX also: `ts=<activation> cbrate=<distance %>`.

### `tsref=`: Trailing Stop Price Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.


## Cancel, close, check and filters

### `c=` (`close`, `closepos`, `cancel`): Cancel / Close

Cmd, default `order (for cancel=) ; pos (for close=)`, values: order / position / pos / takeprofit / tp ; stoploss / sl ; ts ; so ; open / limit ; close / stops / long / short ; buy / sell

Cancel open orders (c=order) or close open positions by placing a closing order (c=pos) according to other specified parameters (see below)
Can be combined with filtering options like b, id, minpl, mins etc. – closing orders are reduce-only automatically.
Order filters as value: cancel=tp / cancel=sl / cancel=ts / cancel=so only the take profit / stop loss / trailing stop / stop orders // cancel=open (or limit) only the opening (limit, non-stop) orders // cancel=close (or stops) only the stops and closing orders // cancel=buy only buy orders
Note: A plain cancel cancels the open orders and separate stop orders of the symbol, but not an SL/TP set on the entry order on exchanges with stops-on-fill (Bybit, OANDA, OKX, Phemex, SimpleFX): there it is an attribute of the position, not an order. On OKX they become separate TP/SL orders once the entry fills, which cancel removes.
Change it with a closing sl= / tp= instead, on Bybit eg. close sl=0 market moves it to break-even.
How each exchange handles it
Closing sl= / tp=, separate order or position attribute (Bybit as the example, other exchanges differ): with id=, a limit price (the default type) or so= without ts= the exit is a separate conditional order; with market and no id= it replaces the position's own SL/TP
Supported shorthands: check=sell for check=order side=sell (side optional) // checkpos=long for check=pos side=long (side optional) // close=50% for close=pos q=50% // close=short or closepos=short for close=pos side=short // marketclose=50% (mc, closemarket) for close=pos q=50% type=market (quantity optional) // closeall for close=pos sym=* // marketcloseall (mca) for close=pos sym=* type=market

> Flipping with one non-reduce order of double size (`close=[!side] q=200% reduce=0`) is not supported by every exchange: close first, then enter.

### `cancelall=`: Cancel All Orders

Cancel All Orders

> Work in progress: no exchange supports `sym=*` for orders yet, so it fails at runtime ("Unknown market symbol"). The jump target `err=cancelall` is a different thing and works.
>
> Not in the in-app reference table (doc review B2).

### `ch=` (`check`, `checkpos`, `checkorder`): Check

Cmd, values: order / position / pos / takeprofit / tp ; stoploss / sl ; open / limit ; close / stops

Similar to the cancel/close command but will only check if a matching order/position exists
Can be combined with filtering options like b, id, minpl, mins etc. – best used with ifn/ifo conditionals (see below) to jump to other commands or abort the alert if matching items found (or not found)!
Shortest form, check and jump in one key: ifpos=abort side=[side] stops the alert if a position on the signal's side is open, iforder=abort id=ENTRY if an order with an id starting with ENTRY is open (also ifnopos= / ifnoorder=, see ifn / ifo)

### `cid=` (`chid`, `checkid`, `cancelid`, `closeid`): Check Order ID (or Cancel/CLose ID)

values: Anything (excluding special characters)

One key with two uses:
1. On closing commands (close, marketclose) only: before placing the closing order, open orders matching the given custom order ID(s) (same format as id= below, prefix match) must exist, otherwise wrongid= jumps (see wid further down).
Any open order with a matching id counts, on either side; an SL/TP set on the entry order (stops-on-fill) has no id. A check (ifpos= … checkid=) ignores it.
Example, only flip positions of this strategy (its orders are named [id]-TP, [id]-SL …): marketclose=[!side] nopos=entry wrongside=abort checkid=[id] wrongid=abort
2. cancelid= / closeid=: the id for the cancel… / close… jump targets of the line, ie. the filter of the orders to cancel or the id of the close order (eg. ifnopos=cancelall cancelid=ENTRY)

### `closeall=`: Close All Positions

Shorthand for close=position symbol=* quantity=... (default 100%)

> Not in the in-app reference table (doc review B2).

### `cm=` (`maximum`): Cancel / Close Maximum

default `100%`, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Specify how many open orders or positions should be canceled/closed (see cmo for ordering)

### `cmo=` (`order`): Cancel / Close Maximum Order

default `oldest`, values: newest / oldest; lowest / highest; smallest / biggest; random

Sort order for orders to be canceled (c=order) or positions to be closed (c=pos)
newest / oldest: By timestamp of when the order was submitted or changed (not supported on Bitfinex, Deribit, Phemex, Poloniex!)
lowest / highest: By order or average position price
smallest / biggest: By total order amount or position size

### `cr=` (`nonmatch`, `reverse`): Cancel / Close Reverse Match

default `0`, values: 0 / off / false ; 1 / on / true

Inverse the filtering of orders (for close/check=order) or positions (for close/check=pos)
For example when using cancel id=foo to only cancel orders with a custom id starting with "foo", when adding reverse all orders not starting with "foo" will be canceled!
Note: If specified without a value it defaults to on/true, eg. reverse equals reverse=1!

### `eid=` (`errid`, `errorid`): Error Handling Cancel/Close ID

Only cancel orders with matching custom ID(s) (comma separated) for err=cancel/cancelall/cancelside or to use for closing orders err=closesall/closeside

> Not in the in-app reference table (doc review B2).

### `ft=` (`filtertrades`): Filter Trades

default `0`, values: 0 / off / false ; 1 / on / true

OANDA only: Apply cm/maximum and cmo/order filtering options per trade making up a position for close=pos
Note: If specified without a value it defaults to on/true, eg. ft equals ft=1!

### `gt=` (`above`): Price Greater Than

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Filter open positions with c/ch=pos by their average entry price or open orders with c/ch=order by their limit or market stop price
For relative prices (eg. gt=+5%) the current or cached (with pc=1) ticker bid/ask is used as base for the calculation – alternatively a custom plot can be specified either via gtref=/gteref=/ltref=/lteref= options or directly via shorthand (eg. gt=_myplot+5%)!
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `gte=` (`aboveeq`): Price Greater Than Or Equal

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Same values as `gt=`.

### `lt=` (`below`): Price Less Than

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Same values as `gt=`.

### `lte=` (`beloweq`): Price Less Than Or Equal

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Same values as `gt=`.

### `maxpl=` (`maxpnl`): Max Profit Loss

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Filter open positions for c or ch commands by their current profit and loss
(use either absolute contracts/units or PnL %)
Note: Percentages are of the position PnL by default (since 1.3.110, before: the leveraged PnL). A suffix selects another one: %l the leveraged PnL (minpl=20%l, same as plref=lev), %e the PnL relative to the account (minpl=0.5%e, plref=total), %p the position PnL (see plref below)
Note: A variable works as well, minpl=_target% (stored as minplr / maxplr, minpnlref / maxpnlref, the reference of the min/max PnL)
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `maxplr=` (`maxpnlref`): Max Profit Loss Reference

Specifies from which custom plot data to take an optional maxpl multiplier (short: maxpl=_name%)

> Not in the in-app reference table (doc review B2).

### `maxs=` (`maxsize`): Max Position Size

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Filter open positions for c or ch commands by their current size – use either absolute contracts/units or % (based on available balance, use y=equity to base on total account equity)
Note: A percentage needs balance info. If none is cached yet (no order, ub or "Test API" before) the current balance is queried first, and if it still can't be determined the command fails with an error (err=) instead of matching.
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `maxsr=` (`maxsizeref`): Max Position Size Reference

Def, values: custom<number> / _name / $name

Specifies from which custom plot data to take an optional multiplier by which the given min / max position size (see mins= etc. above) is multiplied
Note: Since version 1.3 instead of using the reference options you can specify custom plot variables directly in the original parameters – in this case mins=_someplot, optionally with a multiplier (*) or divider (/) eg. mins=_someplot*3
See Price Reference below for info on custom plot names!

### `mc=` (`marketclose`, `closemarket`): Market Close Positions

Shorthand for close=position type=market quantity=... (default 100%) (optionally specify side to close eg. mc=long)

> Not in the in-app reference table (doc review B2).

### `mca=` (`marketcloseall`): Market Close All Positions

Shorthand for close=position symbol=* type=market quantity=... (default 100%) (optionally specify side to close eg. mca=long)

> Not in the in-app reference table (doc review B2).

### `minpl=` (`minpnl`): Min Profit Loss

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Same values as `maxpl=`.

### `minplr=` (`minpnlref`): Min Profit Loss Reference

Specifies from which custom plot data to take an optional minpl multiplier (short: minpl=_name%)

> Not in the in-app reference table (doc review B2).

### `mins=` (`minsize`): Min Position Size

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Same values as `maxs=`.

### `minsr=` (`minsizeref`): Min Position Size Reference

Def, values: custom<number> / _name / $name

Same values as `maxsr=`.

### `plref=` (`pnlref`): Profit Loss Reference

default `pos`, values: pos / lev / total

Specify which position relative profit/loss value (%) to use for min/max PnL checks – the default is pos (since 1.3.110, before: lev), the suffixes %p / %l / %e on minpl= / maxpl= set it:
pos: PnL relative to the unleveraged margin used by the position
lev: Same as pos but taking position leverage into account (multiplied by leverage)
total: Current PnL in relation to total account equity (use y=balance for relation to available equity)
(all three values are printed in this order for position info output in the log)

### `ret=` (`return`, `expect`): Return Expected

default `1`, values: <number>

Command is expected to return an order / at least number of orders (minimum) or none (ret=0), otherwise treat as error (retry etc.); also checks the number of matching positions for check=pos
(negative number = skip retries!)
Note: A bare expect (= ret=1, the value defaults to 1) makes an empty result – nothing placed, cancelled, closed or found – an error, so retries and err= apply: close=[side] tp=[+]1.9% p=[+]2% expect err=abort


## Control flow: jumps, conditionals, errors, timing

### `cha=` (`checkalert`, `alertcheck`): Check Alert

Cmd, values: <alert>

Checks if the given alert (by alert id or name) exists and is enabled.
If ife= or ifd= are specified as well those are processed according to the state of the alert (enabled or disabled) – otherwise the rest of the line is skipped if the alert is not found or disabled!

### `delay=` (`sleep`, `wait`): Delay

Cmd, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Pauses execution between this and the previous command for the specified time in seconds (eg. delay=7.5) – supports different time units eg. 1.5m for 90 seconds, 2.5h for 150 minutes etc.
Note: Percentages are based on the bar time (chart resolution) of the alert!

> Seconds, or with s/m/h/d/w suffix, or % of the bar time; ranges are random.

### `else=`: If Expression False Handling

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See if below – specify what action to take when the if-conditon evaluated to false or zero! (instead of executing the rest of the current command line)

### `end=` (`back`): Jump Back

Shorthand for do=back

### `err=` (`error`, `iferror`, `onerror`): Error Handling

Def, default `0`, values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / retry / continue / <number> / <label>

Determines what to do when the current command encounters an error – use either the listed values, their aliases or specify a custom jump label.
By default (0) the alert continues with the next line after the retries, use err=abort to stop it, typically on the entry line or in a default line. err=continue skips the retries and goes on.
cancel (-7): Cancel all orders, continue alert (use eid= to target orders)
cancelall (-6): Cancel all orders, skip rest of alert (use eid= to target orders)
cancelside (-5): Cancel orders matching commands side (b=), skip rest of alert (use eid= to target orders)
closemarket (-4): Cancel orders, close all positions at market, skip rest of alert
closeall (-3): Cancel orders, close all positions, skip rest of alert
closeside (-2): Cancel orders, close all positions matching commands side (b=), skip rest of alert
abort (-1): Don't process any more commands in this alert
back (-0.5): Resume execution after the command that initiated the last jump
this (-0.2): Resume execution at the command right after the last jump mark (loop)
retry (0): Default – retry and/or continue with the next command (according to Exchange or local retry options)
continue (0.5): Continue with the next command (no retries / same as retries=0)
<number> / <label>: Skip over the next given number of commands or jump to given label
Note: If ep= is also specified, positions are closed via limit order (otherwise market)

### `exit=` (`abort`, `quit`): Stop Alert

Shorthand for do=abort (stops the alert)

### `fb=` (`fallback`): Fallback Action

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / retry / continue / <number> / <label>

Fallback action or jump mark (label) to be used in case a non existing label has been specified for another conditional option – useful if placeholders like [id] or [sym] are used for jump marks and not all possible values can be defined!

### `if=`: If Expression Evaluates True-ish

Cmd, values: (<condition>)

The specified condition is evaluated before the rest of the current command line is processed but while the syntax is running – any other commands in the same line are only executed when the condition resolves to true or a non-zero value
Uses the same format for condition as the preprocessor version of IF / ELSE described below!
Note: If the condition contains any spaces it has to be enclosed in brackets, eg. if=(close
Note: All pre-defined variables listed under Unified Alerts can also be used freely in the condition!
Note: The values of the current line can be checked as well: _count (how often this line has run in the current alert run, 1 on the first run, loops and repeats count up), _time (timestamp in ms when this line started running), _line (line number of this command in the script), eg. if=(_count > 3) abort to leave a loop – they only exist while the line runs, not in [if ...] or other [...] placeholders

> Evaluated when the line runs. False without `else=` skips only this line. Same comparison syntax as `[if]`; the left side is one variable.
>
> `_count` / `_time` / `_line` of the line itself work here (and in `set=`, `{…}` of notifications), not in `[if]`.

### `ifbg=` (`ifbigger`): If Bigger

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when the current commands returned position size (for close/check=pos) or order quantity (for cancel/check=order or opening orders) is bigger or smaller than the last saved order quantity (in the variable lastqty; see save= below)
Note: In a line without c= / ch= they imply ch=position, eg. ifbigger=grown alone checks the position

### `ifd=` (`ifdisabled`): If Disabled

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn below – specify what action to take when the alert(s) matching the checkalert command are enabled (ife=) or disabled (ifd=)!

### `ife=` (`ifenabled`): If Enabled

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn below – specify what action to take when the alert(s) matching the checkalert command are enabled (ife=) or disabled (ifd=)!

### `ifl=` (`iflong`, `ifbuy`): If Long

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – will trigger if an order (for cancel/check=order) or position (for close/check=pos) for the specified side is found!
Note: In a line without c= / ch= they imply ch=position: ifnopos=abort iflong=isLong ifshort=isShort
Tip: On a close or check without a side filter they branch on what was found, with one exchange request: marketclose save ifshort=goLong nopos=abort

### `ifmaxsp=` (`ifmaxspread`): If Spread Too High

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when the spread between bid and ask price is lower (ifminsp) than the minimum or higher (ifmaxsp) than the maximum set with the min and max spread options (see minsp and maxsp below for more info!)

### `ifminsp=` (`ifminspread`): If Spread Too Low

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when the spread between bid and ask price is lower (ifminsp) than the minimum or higher (ifmaxsp) than the maximum set with the min and max spread options (see minsp and maxsp below for more info!)

### `ifn=` (`ifnot`, `ifnone`, `ifnomatch`): If None

default `0`, values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Determines what to do IF the current command does NOT match (if used with ch), cancel/close (if used with c) or place at least one order/position – use either the listed values, their aliases or specify a custom jump label:
cancel (-7): Cancel all orders, continue alert (use cid= to target orders)
cancelall (-6): Cancel all orders, skip rest of alert (use cid= to target orders)
cancelside (-5): Cancel orders matching commands side (b=), skip rest of alert (use cid= to target orders)
closemarket (-4): Cancel orders, close all positions at market, skip rest of alert
closeall (-3): Cancel orders, close all positions, skip rest of alert
closeside (-2): Cancel orders, close all positions matching commands side (b=), skip rest of alert
abort (-1): Don't process any more commands in this alert
back (-0.5): Resume execution after the command that initiated the last jump
this (-0.2): Resume execution at the command right after the last or closest jump mark (loop)
continue (0): Default – Continue with the next command
retry / repeat (0.5): Run the command again (same as jumping to a label right before the current command)
<number> / <label>: Skip over the next given number of commands or jump to given label
Note: For all jump keys except err= (the if…= keys, nopos=, wrongside=, skip= …) continue means go on with the next line and retry / repeat run the line again. For err= it's the other way round: err=continue skips the retries and goes on.
Note: ifnone= / iffound= judge the result after the filters (side=, id=, minpl= …), nopos= / noorder= whether anything at all is open. Next to nopos=, write the filtered case as ifnomatch=: close minpl=5% nopos=flat ifnomatch=notYet
Supported shorthands: ifnoorder=... for check=order ifnone=... // ifnopos=... for check=pos ifnone=...

### `ifnnp=` (`ifnonenopos`, `ifnomatchnopos`): If No Match And No Position

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Like ifn, but split by whether a position is open: ifnomatchpos= when nothing matched and a position is open, ifnomatchnopos= when nothing matched and no position is open – eg. for an order check: the entry order is gone, was it filled or cancelled?
Note: They only apply to a line that also has expect (or ifnone= / iffound=), and then take precedence over ifnone=. The position check costs one exchange request and looks at either side.
Example: check=order id=ENTRY expect ifnomatchpos=filled ifnomatchnopos=cancelled

### `ifnoorder=`: If No Order Matches

If No Order Matches

> Not in the in-app reference table (doc review B2).

### `ifnopos=`: If No Position Matches

Shorthand for check=pos ifnone=... | cancel, cancelall, cancelside, closeall, closeside, abort or skip # cmnds / jump to <label>

> Not in the in-app reference table (doc review B2).

### `ifnp=` (`ifnonepos`, `ifnomatchpos`): If No Match And Position

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Same values as `ifnnp=`.

### `ifo=` (`ifopen`, `iffound`, `ifmatch`): If Open

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Supported shorthands: iforder=... for check=order iffound=... // ifpos=... for check=pos iffound=...
See ifn above – works in the "opposite" way, specifying what action to take IF the conditions ARE met!

### `iforder=`: If Order Matches

Shorthand for check=order iffound=... | cancel, cancelall, cancelside, closeall, closeside, abort or skip # cmnds / jump to <label>

> Not in the in-app reference table (doc review B2).

### `ifp=` (`ifpartial`): If Partial

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – will trigger if an order (for cancel/check=order) was found and partially filled!
Note: In a line without c= / ch= it implies ch=order, eg. ifpartial=wait id=ENTRY

### `ifpos=`: If Position Matches

Shorthand for check=pos iffound=... | cancel, cancelall, cancelside, closeall, closeside, abort or skip # cmnds / jump to <label>

> Not in the in-app reference table (doc review B2).

### `ifr=` (`ifreject`, `ifrejected`): If Rejected

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when the limit post-only order (type=post) placed by this command is rejected because it would be filled immediately (taker instead of maker)!
Currently supported on: Binance Futures / Deribit / Kraken Futures (native), Bybit / OKX / Phemex (additional API call)
Supported shorthands: postrep/postrepeat/postretry for type=post ifreject=retry
(optionally with maximum time elapsed eg. postrep=3m for type=post ifreject=retry maxtime=3m)

### `ifs=` (`ifshort`, `ifsell`): If Short

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Same values as `ifl=`.

### `ifsl=` (`ifslip`): If Slippage

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when slippage is higher than the maximum set with the max slippage option (see msl below for more info!)

### `ifslnp=` (`ifslipnopos`): If Slippage And No Position

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Like ifsl, but split by whether a position is open: ifslp= when the slippage is too high and a position is open (eg. from an earlier partial fill), ifslnp= when no position is open.
The extra position check costs one exchange request and looks at either side.

### `ifslp=` (`ifslippos`): If Slippage And Position

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Like ifsl, but split by whether a position is open: ifslp= when the slippage is too high and a position is open (eg. from an earlier partial fill), ifslnp= when no position is open.
The extra position check costs one exchange request and looks at either side.

### `ifsm=` (`ifsmaller`): If Smaller

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

Same values as `ifbg=`.

### `ift=` (`iftime`, `iftimeout`): If Timeout (Maxtime)

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when more time than specified with time= has elapsed! (see time below)

### `iftf=` (`iftimefill`): If Timeout And Fill (Partial)

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – will trigger if maximum time elapsed AND an order was found afterwards and partially filled (iftf) or not filled at all (iftnf)!

### `iftnf=` (`iftimenofill`): If Timeout And No Fill

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – will trigger if maximum time elapsed AND an order was found afterwards and partially filled (iftf) or not filled at all (iftnf)!

### `iftnp=` (`iftimenopos`): If Timeout And No Position

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – will trigger if maximum time elapsed AND a position was found afterwards (iftp) or not (iftnp)!

### `iftp=` (`iftimepos`): If Timeout And Position

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – will trigger if maximum time elapsed AND a position was found afterwards (iftp) or not (iftnp)!

### `jd=` (`jumpdelay`): Jump Delay

Def, default `-3`, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Pauses execution between this and the next command for the specified time in seconds IF a conditional jump is made (eg. jd=7.5)
Note: Use a negative value to delay only if execution jumps backwards – percentages are based on the bar time (chart resolution) of the alert!

> Default -3: wait 3 s only on backward jumps. Positive = on every jump.

### `max=` (`maxcount`): Maximum Count

Cmd, values: <number>

Maximum number of iterations for a command – without a jump on the line it is an error after N iterations of that line, with do/goto/jump/loop/skip or a retry jump it limits the number of iterations for the current jump or loop! (see skip= further below)
Note: Iterations are always checked before a command line containing this option is executed – thus if the number of iterations has passed the maximum when reaching this line the rest of the line will be ignored!

### `nr=` (`noorder`, `nopos`, `noresult`): No Result

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when no position (for c/ch=pos) or order (for c/ch=order) at all is open; to be used with filtering options to distinguish between "no filter match" and "nothing at all" conditions!

> Nothing open at all (before any filter). `iffound`/`ifnone` judge the result after the filters.

### `rd=` (`retrydelay`): Retry (Back Jump) Delay

Def, default `3`, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Shorthand for jumpdelay (see above) with negative value (delay only backward jumps)

### `retries=`: Retries

Def, default `Exchange Option`, values: <number>

Number of times the command is repeated in case of an error (overriding Exchange specific global options)

### `retryall=`: Retry All Errors

Def, values: 0 / off / false ; 1 / on / true

If set to 1 / on will force to ignore the built-in list of errors that are usually exempt from the default retry-on-error options (eg. no balance available, internal errors etc.)
Note: To just enable retries also for "not enough balance" errors see the corresponding option under General Options!

### `since=`: Time/Count Reference

Def, default `fired`, values: fired / bar / candle / cbar / eod / eodutc

Specify which time / count reference to use for maximum time/count elapsed checks (see time= below) or PnL query (see query= above)
fired: Default, time since the alert was fired and started to execute
bar / candle: Time since the current alerts bar started (depends on the alerts bar resolution used; note that for alerts set to Per Bar Close in TV this will be >= 100% or longer than the total bar time since the alert is sent only after the whole bar time has elapsed! – see bar time % info in the log for received events)
cbar: Same like the bar option with the difference that PV ensures it is always calculated relative to the bar that is current when the alert commands actually start processing (mainly only affects Per Bar Close TV alerts)
eod / eodutc: Time since last midnight, either local time or UTC based (only for PnL query)

### `skip=` (`goto`, `do`, `jump`, `go`, `loop`): Skip Commands

Cmd, default `continue / 0 ; this / -0.2 (for loop)`, values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / retry / continue / <number> / <label>

Skip over the next given number of commands (rounded; skip=-1 is the same as abort) or jump to given label, unless error
Recommended forms: goto=label to jump to a label, do=action for the pre-defined actions (do=abort, do=cancelall, do=closeall, do=back …), skip=number to skip lines – all of them are the same command
Labels: :name alone on a line marks a jump target, :a,b gives it several names (see Script Structure for the reserved names); a jump to an unknown label is an error, unless the line has fb=
Note: See err= above for all available options!
Supported shorthands: abort or exit or quit for do=abort (-1, stops the alert, eg. if=(_count > 3) abort) // back or end for do=back (-0.5) // loop alone for do=this (-0.2)

> Write `goto=<label>` for labels, `do=<action>` for the pre-defined words (`do=abort`, `do=cancelall` …), `skip=<n>` for a number of lines; `abort` / `exit` alone = `do=abort`.

### `time=` (`maxtime`): Maximum Time

Cmd, values: Static: <number> / <percent>% (of bar time) / Random: <min>-<max> / <min>%-<max>%

Maximum time allowed to have passed since the initial firing of an alert (or since the beginning of the current bar if since=bar is specified) in either seconds or as % of bar time – will be treated as a warning if more time has passed, unless ift= is specified (see further above)
Note: Time is always checked before a command line containing this option is executed – thus if too much time already passed when reaching this line the rest of the line will be ignored!

### `timeout=`: Timeout

Def, default `Exchange Option`, values: <number> (> 0)

Timeout in seconds between command retries in case of an error (overriding Exchange specific global options)

### `wid=` (`wrongid`): Wrong Order ID

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when no order was found matching the given ID or list of IDs (see cid above for more info!)

### `ws=` (`wrongside`): Wrong Side

values: cancel / cancelall / cancelside / closemarket / closeall / closeside / abort / back / this / continue / retry / <number> / <label>

See ifn above – specify what action to take when an open position (for c/ch=pos) or order (for c/ch=order) was found but it is on the opposite side of the given book parameter (b=/side=, see above)

> Something is open, but on the other side than the side filter (`b=` / `close=[!side]`).


## Guards: slippage, spread, balance, market checks, locks

### `cmcid=`: CMC Ticker ID

default `BTC`, values: <symbol>

Specifies the CoinMarketCap ticker symbol  to query for min/max price change checks (see min1h etc. below)
Note: When using this command the returned data is saved as local variables: price, volume_24h, volume_change_24h, percent_change_1h, percent_change_24h, percent_change_7d, percent_change_30d, market_cap, market_cap_dominance, fully_diluted_market_cap

### `d=` (`debug`, `disabled`): Disabled

Def, default `0`, values: 0 / off / false ; 1 / on / true

Disables placement or cancelation/closing of orders/positions (read-only mode)
This is helpful for debugging by outputting the calculated parameters to be used (or to check for open orders/positions, although ch and ifn/ifo is now recommended for this!)
Note: If specified without a value it defaults to on/true, eg. disabled equals disabled=1!

### `lock=`: Lock / Unlock Symbol

Cmd, values: 1 / -<number> / 0, <ex:sym> / <name>, <timeframe>

1: Lock symbol to ignore all consecutive alerts (same as alert filter options)
-<number> (negative number): Same as above, but set lock expiration time to given number of minutes
0: Remove lock from symbol / alert (Unlock)
Optionally specify symbol (in the form of exchange:symbol) and timeframe (in minutes)
Note: Expiration and timeframe support different time units eg. 1.5m for 90 seconds, 2.5h for 150 minutes etc.
Note: Instead of exchange:symbol a custom lock name can be specified as well – more info in our guide!

### `lockcheck=` (`checklock`): Check Symbol Lock

Cmd, values: 1 / 2, <ex:sym> / <name>, <timeframe>

1: Check for lock from same timeframe, treat as error if lock found
2: Same as above (check for lock) but ignores timeframe
Optionally specify symbol (in the form of exchange:symbol) and timeframe (in minutes)
Note: Instead of exchange:symbol a custom lock name can be specified as well – more info in our guide!

### `max1h=`: Maximum 1h Price Change

Cmd, values: <number>

Check CoinMarketCap price ticker  for minimum and/or maximum hourly (1h), daily (24h) or weekly (7d) price change percentage – if under or over treat as error

### `max24h=`: Maximum 24h Price Change

Cmd, values: <number>

Check CoinMarketCap price ticker  for minimum and/or maximum hourly (1h), daily (24h) or weekly (7d) price change percentage – if under or over treat as error

### `max7d=`: Maximum 7d Price Change

Cmd, values: <number>

Check CoinMarketCap price ticker  for minimum and/or maximum hourly (1h), daily (24h) or weekly (7d) price change percentage – if under or over treat as error

### `maxb=` (`maxbalance`): Max Balance

Def, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Check for minimum and maximum balance, if below (or above for maxb) treat as error
Note: Percentages are resolved based on the account equity (total balance incl. profit/loss)
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as specified for a= / ap=)

### `maxhvd=` (`maxdailyvola`): Max Daily Volatility

**no effect**

Max Daily Volatility

> No effect: check commented out in the runner, it relied on the Bitmex volatility indices (doc review A6).

### `maxhvm=` (`maxmonthlyvola`): Max Monthly Volatility

**no effect**

Max Monthly Volatility

> No effect: check commented out in the runner, it relied on the Bitmex volatility indices (doc review A6).

### `maxhvw=` (`maxweeklyvola`): Max Weekly Volatility

**no effect**

Max Weekly Volatility

> No effect: check commented out in the runner, it relied on the Bitmex volatility indices (doc review A6).

### `maxsp=` (`maxspread`): Max Spread

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Optional parameter to be used with a market or limit (opening) order command – calculates the bid-ask spread of the price ticker and only places the order if the calculated spread is above the specified minimum and below specified maximum (see spa=/spb= below on how to use different price data for calculation)
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as for a= / ap=)

### `maxspref=` (`maxspr`): Max Spread Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

ask / bid: Force to use last ask or bid price as reference for p, tp, sl etc., no matter what side of the book
(bid is default for buy / long orders, ask for sell / short orders)
mid: Use the average (middle) of last ask and bid price as reference
last: Use the exchange's "last trade price" as price reference (not available on Deribit and OANDA)
price: Use the final calculated order price as stop price reference (only for tp, sl, so or ts!) – needed with slref= / tpref= when the entry order has a p= offset; shorter, write the stop from the order price: sl=p-1% (slref=p is short for slref=price)
lastprice: Price from a previous order or position saved with the save command (previous values as lastprice2 / lastprice3)
lastavg: Same like lastprice but averaged over all previously saved prices in the current alert
laststop: Stop price from a previous order saved with the save command (previous values as laststop2 / laststop3)
Binance Futures / Bitfinex / Bybit / Deribit / Kraken / Kraken Futures / KuCoin Futures / OANDA / OKX / Poloniex / Phemex:
pos: Use the average entry price of the position (default for c=pos with any of tp, sl, so or ts!)
Binance Futures / Bybit / Deribit / KuCoin Futures / OKX / Phemex:
liq: Use the estimated liquidation price of the position
Binance Futures / Bybit / Deribit / Kraken Futures / KuCoin Futures:
mark: Use the exchange's "mark price" as price reference (Binance FT and Bybit also offer pr=index in addition)
Optionally, if OHLCV data was sent from TradingView:
open, high, low, close: OHLCV data from the candle that triggered the alert
oc: Average price between open and close
hl: Average price between high and low
custom<number>: Custom data/plots added via ,{{plot_0}},{{plot_1}},...
_somename: Custom data/plots when given a name (see below)
Add the following as last line in a TradingView alert #{{open}},{{high}},{{low}},{{close}},{{volume}} – optionally add ,{{plot_0}} or ,somename:{{plot_0}} for custom plots to be referenced in syntax!
Note: The [side] placeholder for unified alerts can also be controlled this way (making a single entry alert possible for example!) – following variants are supported:
side:1:0 / side:0:1 (useful for two bool plots, one per side)
side:1 / side:-1
side:long / side:short
side:buy / side:sell (useful for strategy alerts)
Note: Since version 1.3 instead of using the reference options you can specify custom plot variables directly in the original parameters – eg. q=_someplot, optionally with a multiplier (*) or divider (/) eg. q=_someplot*3 or interpreted as percantages eg. q=_someplot% (allowed operators for q= and l= are * and /, for all other parameters + and -!)

### `min1h=`: Minimum 1h Price Change

Cmd, values: <number>

Check CoinMarketCap price ticker  for minimum and/or maximum hourly (1h), daily (24h) or weekly (7d) price change percentage – if under or over treat as error

### `min24h=`: Minimum 24h Price Change

Cmd, values: <number>

Check CoinMarketCap price ticker  for minimum and/or maximum hourly (1h), daily (24h) or weekly (7d) price change percentage – if under or over treat as error

### `min7d=`: Minimum 7d Price Change

Cmd, values: <number>

Check CoinMarketCap price ticker  for minimum and/or maximum hourly (1h), daily (24h) or weekly (7d) price change percentage – if under or over treat as error

### `minb=` (`minbalance`): Min Balance

Def, values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Same values as `maxb=`.

### `minhvd=` (`mindailyvola`): Min Daily Volatility

**no effect**

Min Daily Volatility

> No effect: check commented out in the runner, it relied on the Bitmex volatility indices (doc review A6).

### `minhvm=` (`minmonthlyvola`): Min Monthly Volatility

**no effect**

Min Monthly Volatility

> No effect: check commented out in the runner, it relied on the Bitmex volatility indices (doc review A6).

### `minhvw=` (`minweeklyvola`): Min Weekly Volatility

**no effect**

Min Weekly Volatility

> No effect: check commented out in the runner, it relied on the Bitmex volatility indices (doc review A6).

### `minsp=` (`minspread`): Min Spread

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Same values as `maxsp=`.

### `minspref=` (`minspr`): Min Spread Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.

### `msl=` (`maxslip`): Max Slippage

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Optional parameter to be used with a market or limit (opening) order command – compares the current ticker price to the last cached price (use updateprice before in that case) or OHLC / custom plot data (see mslr= below) and only places the order if the price is not further against us than specified (a better entry price is always accepted!)
Note: The maximum can come from a variable too, maxslip=_slip or maxslip=_slip*2 (stored as mslv / maxslipvar, the variable reference of the max slippage)
Note: When targeting multiple accounts via comma separated list in a= or ap= this option can be specified per account in the same way! (and in the same order as for a= / ap=)

### `mslr=` (`maxslipref`): Max Slippage Reference

values: ask / bid / mid / last / pos / even / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Override the default price reference (cached price ticker, auto detected, depending on book side) for slippage comparison
Also see Price Reference below! (section about OHLCV data from TradingView)

### `mslv=` (`maxslipvar`): Max Slippage Variable

Specifies from which custom plot data to take an optional max slippage multiplier (short: maxslip=_name)

> Not in the in-app reference table (doc review B2).

### `spa=` (`spreadask`): Spread Check Ask

values: ask / bid / mid / last / pos / even / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Override the default price reference (bid ticker data for lower bid, ask ticker data for higher ask) for bid-ask spread calculation
Also see Price Reference below! (section about OHLCV data from TradingView)

### `spb=` (`spreadbid`): Spread Check Bid

values: ask / bid / mid / last / pos / even / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Override the default price reference (bid ticker data for lower bid, ask ticker data for higher ask) for bid-ask spread calculation
Also see Price Reference below! (section about OHLCV data from TradingView)


## Variables and saved data

### `dec=`: Decrement Variable

Shorthand for set=var:(var - val),... (val defaults to 1)

> Not in the in-app reference table (doc review B2).

### `div=`: Divide Variable

Shorthand for set=var:(var / val),... (val defaults to 1)

> Not in the in-app reference table (doc review B2).

### `inc=`: Increment Variable

Shorthand for set=var:(var + val),... (val defaults to 1)

> Not in the in-app reference table (doc review B2).

### `logvars=` (`dumpvars`): List all OHLC variables

Cmd, default `0`, values: 0 / off / false ; 1 / on / true

Prints a complete listing of all currently defined variables with their respective values to the log

### `mul=`: Multiply Variable

Shorthand for set=var:(var * val),... (val defaults to 1)

> Not in the in-app reference table (doc review B2).

### `savebalance=` (`getbalance`): Update and Save Balance

Shorthand for updatebalance=1 save=1

> Not in the in-app reference table (doc review B2).

### `saveorder=` (`getorder`): Query and Save Orders

Shorthand for check=order save=1

> Not in the in-app reference table (doc review B2).

### `savepos=` (`getpos`): Query and Save Positions

Shorthand for check=pos save=1

> Not in the in-app reference table (doc review B2).

### `saveprice=` (`getprice`): Update and Save Price

Shorthand for updateprice=1 save=1

> Not in the in-app reference table (doc review B2).

### `setvar=` (`set`): Set OHLC variables

Cmd, values: var:number / var:"text" / var:(expression), ... (list)

A list of comma separated variable assignments (either local via _name:... or global via $name:...) that is processed after the main command in the current command line was executed – supports expressions (calculations) in the same format as the preprocessor Placeholders described below!
The values of the current line work in expressions and "text {…}" as well: _count (runs of this line so far), _time (start of this line in ms), _line (line number), eg. set=$started:_time
Supported shorthands: inc=_var:1 or inc=_var for set=_var:(_var+1) // dec=_var:1 or dec=_var for set=_var:(_var-1) // mul=_var:1 or mul=_var for set=_var:(_var*1) // div=_var:1 or div=_var for set=_var:(_var/1)

> Runs AFTER the line's action. `"text {field}"` or an expression. `_name` local (this run), `$name` global (persistent, shared).

### `sv=` (`save`): Save Order Data

Def, default `0`, values: 0 / off / false ; 1 / on / true

Saves the following attributes from the first returned order (c/ch=order or opening order) or position (c/ch=pos) per account locally for the current running alert: filled, left, lastqty, lastqtysum, lastprice, lastavg, laststop, lastid, lastside, lasttype, laststatus, lastprofit, lastrelsize, lastrelsizesum, lastpnl, lastpnltotal, lastpnlsum, lastnum, lastnumsum; additionally lastask, lastbid, lastmid, lastlast, lastmark, lastindex when price ticker data was queried by the command (and lastavail, lasttotal for balance data)
Note: Previously saved values can be accessed via field2 / field3 – eg. lastprice2
(see lq=, pr=, n= etc. above – can be used in custom notification fields)
Note: If specified without a value it defaults to on/true, eg. save equals save=1!
Note: A variable name instead of 1 saves under that prefix, to keep two results apart: save=_e (or save savename=_e, short svn=) gives _eqty, _eprice, _efilled … instead of lastqty, lastprice, filled …
Note: To reuse a saved quantity write it with the @, q=lastqty@ (or q=@lastqty): the exact size, see q
Supported shorthands: saveprice or getprice for updateprice=1 save=1 // savebalance or getbalance for updatebalance=1 save=1 // saveorder or getorder for check=order save=1 // savepos or getpos for check=pos save=1

### `svn=` (`savename`): Save Order Data Name

Custom variable name prefix for the save= function

> Not in the in-app reference table (doc review B2).

### `tr=` (`transpose`): Transpose Plots

values: custom<number> / _name / $name, ... (list)

Transposes all specified custom plot points from OHLC close price as base to the current ticker price (according to either trref= or pr= option, see above) of the current command as base – by converting them first into relative offsets from OHLC close and then back into absolute prices from new base
Note: If an absolute value is present in the given list it is used as a factor for the following plot transpositions – eg. tr=_tp,0.7,_sl transposes the custom plot "tp" fully (for example 1%) but the custom plot "sl" is additionally multiplied by 0.7 (for example -1% turning into -0.7%)!
Note: Requires OHLC data from TradingView to be present in the alert message – see option pr= above!

### `trref=` (`transref`): Transpose Price Reference

Def, default `bid (for buy) ; ask (for sell) ; pos (for c=pos with tp sl so ts)`, values: ask / bid / mid / last / pos / even / liq / mark / index / price / (open / high / low / close / oc / hl / custom<number> / _name / $name)

Same values as `maxspref=`.

### `unset=` (`unsetvar`): Delete OHLC variables

Cmd, values: custom<number> / _name / $name, ... (list)

Comma separated list of local (_name) and/or global ($name) variables to remove – afterwards they will not be available anymore to the rest of the alert
Note: Removal of any global variable will affect all running alerts immediately!


## Balance, prices, transfers

### `bc=` (`cb`, `cachedbalance`): Balance Cached

Def, values: 0 / off / false ; 1 / on / true

Use last cached balance info for an account if possible, otherwise current balance is queried!
Supported shorthand: cached for cachedbalance=1 cachedprice=1
Note: If specified without a value it defaults to on/true, eg. cb equals cb=1!

### `cached=`: Price / Balance Cached

Shorthand for cachedprice=1 cachedbalance=1 (specify 0 to disable for this command)

> Not in the in-app reference table (doc review B2).

### `from=`: Query Starting Time

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Bybit only: Define starting/ending time window from which to query PnL records (see query further below)
Offset calculated from current time (see since below on how to change the reference) eg. from=-5m => starting from 5 minutes ago
Note: Percentages are based on the bar time (chart resolution) of the alert!

### `loan=`: Loan Margin

Cmd, values: <asset> (BTC / BNB / ...)

Binance / KuCoin: Apply for margin account loan of assets (comma separated list for multiple assets, use q to specify amount)
Note: When using relative quantities, upper/lower limits can be defined by using minq= / maxq= options!

### `pc=` (`cp`, `cachedprice`): Price Cached

Def, values: 0 / off / false ; 1 / on / true

Use last cached price data (ticker) for a symbol if possible, otherwise new ticker data is queried!
Supported shorthand: cached for cachedbalance=1 cachedprice=1
Note: If specified without a value it defaults to on/true, eg. cp equals cp=1!

### `query=`: Query Past Trades or PnL

Cmd, values: PNL

Bybit only: Query closed PnL records for the current symbol and print to log; limited to 100 by default
Use from= / to= and since= to specify a query time window (see from / to options above; since below)
Use maximum= / cm= to limit number of records and order= / cmo= to change sorting order
Results can be filtered via minpl/maxpl/mins/maxs/gt/gte/lt/lte, saved to variables via save and sent via notify option!

### `repay=`: Repay Margin

Cmd, values: <asset> (BTC / BNB / ...)

Binance / KuCoin: Repay margin account loan for assets (comma separated list for multiple assets, use q to specify amount)
Note: When using relative quantities, upper/lower limits can be defined by using minq= / maxq= options!

### `tb=` (`transfer`): Transfer Balance

Cmd, values: <asset> (BTC / BNB / ...)

Binance: Transfer balance from spot to margin (y=spot) or margin to spot account (y=margin) for specified assets (comma separated list for multiple assets, use q to specify amount, use iso sym=symbol to target isolated instead of cross margin balance!)
Deribit: Transfer balance(s) to subaccount – comma separated list for multiple assets, use q to specify amount and y to specify id or alias of target subaccount
Note: When using relative quantities, upper/lower limits can be defined by using minq= / maxq= options!

### `to=`: Query Ending Time

values: Static: <number> / <percent>% / Random: <min>-<max> / <min>%-<max>%

Same values as `from=`.

### `ub=` (`updatebalance`): Update Balance

Cmd, values: 0 / off / false ; 1 / on / true

Update balance info – use to query the current account balance (eg. for notifications) without executing a trade
Supported shorthand: update for updatebalance=1 updateprice=1
Note: If specified without a value it defaults to on/true, eg. ub equals ub=1!

### `up=` (`updateprice`, `updateticker`): Update Price

Cmd, values: 0 / off / false ; 1 / on / true

Update and cache price data (ticker) for a symbol – use on its own or as a trade option
When used with the save option (see above) these additional variables are saved: lastask, lastbid, lastmid and if available lastlast, lastmark, lastindex
Supported shorthand: update for updatebalance=1 updateprice=1
Note: If specified without a value it defaults to on/true, eg. up equals up=1!

### `update=`: Update Price / Balance

Shorthand for updateprice=1 updatebalance=1

> Not in the in-app reference table (doc review B2).


## Alerts, notifications, app

### `disable=`: Disable Alert

Cmd, values: <alert> ; PV / APP

Disable given PV Alert or current running alert (if none is specified)
To disable running of any received alerts (global "pause" mode) use disable=app
Note: Alert can be specified by one of its names or by its unique ID (found under the name field of the expanded alert) – wildcards (*) supported for alert names!

### `echo=`: Print to log

Shorthand for notify=log:...

> Not in the in-app reference table (doc review B2).

### `enable=`: Enable Alert

Cmd, values: <alert> ; PV / APP

Enable given PV Alert or current running alert (if none is specified)
To enable running of any received alerts (resume from global "pause" mode) use enable=app
Note: Alert can be specified by one of its names or by its unique ID (found under the name field of the expanded alert) – wildcards (*) supported for alert names!

### `ep=` (`errorp`, `errorprice`): Error Handling Price

values: Offset: [+\|-]<number> / Relative: [+\|-]<percent>% / Absolute: @<number> / Random: <min>-<max> / <min>%-<max>%

Amount to undercut or overcut the top order in the book – either by percentage or absolute price in case positions are closed due to error handling! (see above)
Note: When targeting multiple accounts via comma separated list in a= or ap= the quantity can be specified per account in the same way! (and in the same order as specified for a= / ap=)
Note: Absolute prices can also be entered for all price parameters by prefixing them with @! (eg. p=@7500)

### `exitall=`: Stop Running Alerts

Cmd, values: n/a

Force-exit / pause or resume all running alerts
Note: Forcefully stopping running alerts can lead to unprotected positions!

### `interval=`: Set Alert Interval

Cmd, values: [<alert>,]interval

Configure given PV Alert or current running alert (if none is specified) to run automatically according to the given interval
(best use the Edit interval button in the PV Alert Editor to create the correct syntax or look up "crontab syntax"!)
Note: If interval is specified as +<number> the alert will be configured to run once in given number of minutes from now – supports different time units eg. 1.5m for 90 seconds, 2.5h for 150 minutes etc.
Example, a timeout after an entry: the entry ends with interval=TIMEOUT,+2h, two hours later the preset TIMEOUT closes what is left. +2h is stored as a date with the year (minute hour day month * year, eg. 30 14 24 12 * 2026, also usable directly), such a run-once interval switches itself off after its run
Note: A run missed while the app wasn't running is run once when it is back, up to 'Maximum delay of missed interval runs' late (General Options, default 60 minutes)
Note: Alert can be specified by one of its names or by its unique ID (found under the name field of the expanded alert) – wildcards (*) supported for alert names!

### `log=` (`loglevel`): Loglevel

Cmd, values: all / nosyntax / nodebug / cond / warn / err / debug / none

Log level to use for this command
all (15): Log everything
nosyntax (31): Log everything excluding raw syntax
nodebug (14): Log everything excluding debug information
cond (10): Only log conditionals and errors
warn (6): Only log warnings and errors
err (2): Only log errors
debug (1): Only log debug information
none (0): Nothing at all being logged
Note: The numbers are a bitmap and can be combined: 1 debug, 2 errors, 4 warnings, 8 conditionals, 16 excludes raw syntax (eg. log=12 logs conditionals and warnings)
Note: Only effective if less than the alert log level (add '!' in front to force a higher log level)

### `n=` (`notify`): Notify

Cmd, values: Target:"Message":"Subject":Recipient, ... / 0, 1, 2, 3

Send custom messages to the specified platforms or enable/disable notifications
target: any of...
d / discord = Discord (optionally with the address of another Discord channel),
e / email = Email (optionally with :subject & :recipients),
i / ifttt = IFTTT,
l / log = Log (optionally with :loglevel 0-6),
s / sms / twilio = Twilio (optionally with :recipient-nr),
t / telegram = Telegram (optionally with :chat-id)
0, 1: Disable/suppress or enable/force built-in notifications for this command
2: Force built-in notifications including balance info for this command
3: Force built-in notifications including balance and account info for this command
4: Force built-in notifications including balance, account and leverage info for this command
All syntax parameters (p, q etc.) can be used in custom messages via {fieldname} – and if an order was created or checked/canceled all returned order/position fields (check the log to see what a particular exchange sends!)
Optionally numbers in fields can be formatted via {field.x} eg. {price.3} outputting 123.456 – for text the same format will truncate it to the specified number of "subparts" eg. {lastid.2} will shorten an order ID like SOME-ENTRY-ALERT-12345 to SOME-ENTRY
Other pre-defined fields: alert, account, exchange, leverage, bartime, time, balance, available, total, price
Of the current line: _count (how often this line has run in the current alert run, 1 on the first run), _time (timestamp in ms when this line started running), _line (line number of this command in the script) – also usable in if= and set=
For positions: _date, _entry, _profit, _side, _size, _sizeCoin, _sizeUSD, _symbol, _symbols (multiple orders / positions), pnl, pnlLev, pnlTotal, relSize
With cached price (or up=1): ask, bid, mid, custom1.. etc.
Note: Since version 1.3.35 calculations (+ (addition), - (subtraction), / (division), * (multiplication), % (modulo) and ^ (power of)) are supported for numeric fields in placeholders – eg. {price-close} (use : to specify number of decimals eg. {price/2:3} produces 12345.123)
Supported shorthand: echo="price was {lastprice}!" for notify=log:"price was {lastprice}!"

### `pauseall=`: Pause Running Alerts

Cmd, values: n/a

Force-exit / pause or resume all running alerts
Note: Forcefully stopping running alerts can lead to unprotected positions!

### `restart=`: Restart App

Cmd, values: n/a

Restarts the app, like the restart button or /restart in the Telegram bot – use with caution: depending on the General Options it reloads the TradingView tabs and interrupts running commands!

### `resumeall=`: Resume All Alerts

Cmd, values: n/a

Force-exit / pause or resume all running alerts
Note: Forcefully stopping running alerts can lead to unprotected positions!

### `run=`: Run Alert

Cmd, values: <alert>

Run specified PV Alert using currently set exchange, symbol, account, OHLCV data and custom variables/plots (can be overridden within the alert) and wait for it to execute completely – similar to "including" the other alert!
The following parameters can be used with this command to specify different default values:
e (Exchange), s (Symbol), a (Account), b (Side)
All other defaults set before in the calling alert (eg. q, l, p, err) are inherited as well, and can be overridden within the alert being run.
Note: All filtering / locking etc. options of the "included" alert are ignored – use runen to only run enabled alerts (otherwise also disabled alerts are run)!
Note: Alert can be specified by one of its names or by its unique ID (found under the name field of the expanded alert) – wildcards (*) supported for alert names, but only first match will be run!

> Waits for the called alert (like an include). It inherits exchange:symbol, account, default params, variables; side = the line's b= or the caller's side. Its filters are not applied. The name must exist.

### `runen=`: Run Alert If Enabled

Cmd, values: <alert>

Same values as `run=`.

### `toggle=`: Toggle Alert

Cmd, values: <alert> ; PV / APP

Toggle given PV Alert or current running alert (if none is specified) between enabled/disabled
To toggle running of any received alerts (global "pause" mode) use toggle=app
Note: Alert can be specified by one of its names or by its unique ID (found under the name field of the expanded alert) – wildcards (*) supported for alert names!

### `trigger=`: Trigger Alert

Cmd, values: Anything (excluding special characters)

Trigger specified PV Alert using currently set exchange, symbol, account, OHLCV data and custom variables/plots (can be overridden within the alert) and immediately resuming running this alert in parallel – similar to triggering the other alert externally via an event!
Note: All filtering / locking etc. options of the triggered alert are ignored – use triggeren to only trigger enabled alerts (otherwise also disabled alerts are triggered)!
Note: Alert can be specified by one of its names or by its unique ID (found under the name field of the expanded alert) – wildcards (*) supported for alert names, but only first match will be triggered!

> Like run= but starts the alert in parallel and goes on immediately.

### `triggeren=`: Trigger Alert If Enabled

Cmd, values: Anything (excluding special characters)

Same values as `trigger=`.

