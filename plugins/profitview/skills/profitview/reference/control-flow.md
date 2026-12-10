# Execution semantics

How ProfitView runs a script, taken from the extension's code. Read this when a script branches, loops, handles errors, or runs for several accounts. Keys are named by their short internal name here (`ifl`, `ws`, `ret` …); in scripts write the readable aliases (`iflong`, `wrongside`, `expect` …, see SKILL.md section 10).

## From TradingView message to script

1. The message arrives. The chart symbol is mapped to the exchange's naming (`BYBIT:BTCUSDT.P` → Bybit linear `BTCUSDT`).
2. `[...]` placeholders in the message itself are resolved.
3. If the **last line** looks like data (`#…` or `(…)`, comma/semicolon separated), it becomes OHLC/plot variables:
   - 4+ leading numbers are `open,high,low,close,vol`;
   - `name:value` / `name=value` pairs become `_name` variables;
   - `side:` sets the unified side.
4. **Preset matching:** the first non-empty, non-comment line is taken as a preset name, `NAME` or `NAME(params)`.
   - Every enabled PV Alert with that name runs. Names are case-insensitive, and with "wildcard names" on, `*` works.
   - Each run passes that alert's filters: bar position, once per bar, no repeat, locks, schedule.
   - Then the next line is tried as a name, and so on, until a line matches no preset.
5. The remaining lines run as one **legacy** alert, unless legacy alerts are disabled.

**Preset parameters** `NAME(a=1,b="x,y")`:
- Values are numbers or strings; quote strings that contain commas.
- They become `_a`, `_b`, except names of built-in variables.
- `side` sets the unified side.
- `e`/`ex`, `s`/`sym` override the market; `a`/`acc` set the account (also `ex:sym:acc`).
- `ap`/`par` with 2+ accounts starts parallel runs from line 1.

## Inside one run

1. **Preprocessing** (before anything runs):
   - all `[placeholder]`, `[expression]` and `[accs …]` are replaced;
   - `[if …]…[else]…[end]` blocks are resolved;
   - the first script line `#name:value,…` sets variable defaults; `!name` overwrites received values.
2. **Parsing:**
   - Lines are split on newlines and `|`.
   - `#` / `;` comments are removed.
   - `:label` lines register labels that point to the next command.
   - Unknown keys are warnings. Bad values, unknown labels and unknown alert names are errors, and an error stops the alert before anything runs.
3. **Line by line,** for each command:
   1. Overrides are merged in: preset parameters, `ap=` account, inherited defaults from `run=`, and defaults from earlier default lines. They only fill keys the line doesn't set itself.
   2. `delay=` waits; a retry waits `timeout=`.
   3. `cha=` (check alert) or `if=` decide whether the line runs (see below).
   4. **A line with no action:**
      - its default-able keys become defaults for the following lines (if it has no internal key);
      - `ap=` starts the parallel children;
      - `n=` notifies, then `enable/disable/toggle/interval/setvar/unset` run, and `goto=` / `do=` jumps.
   5. **A line with an action:**
      - `max=` is checked (an error after N iterations of this line, unless the line jumps);
      - then `lockcheck=` and the CMC price change checks;
      - then `time=` (too late → error, or the `ift…` jump);
      - then the action: `run=`/`trigger=`, or the exchange command.
   6. Conditional jumps are evaluated on the result (table below).
   7. After success: `enable/disable/toggle/interval`, `setvar/unset`, `lock`, `exitall/pauseall/resumeall` and `restart` run.
4. **End:** "Executed N commands – DONE!".

## Default lines

- **What makes a default line:** no action key (`b c ch ub up tb loan repay convert query lock lockcheck time max min1h…max7d trigger triggeren run runen exitall pauseall resumeall restart`) and no internal key (`n enable disable toggle interval setvar unset skip`).
- **What it copies into the defaults:** only `a e s d l lr p pr q qr slref tpref soref tsref trref minsr maxsr minspref maxspref retries retryall timeout minb maxb minp maxp minq maxq bc pc jd err sv y pm since iso mt ismargin`. The account is not taken in parallel runs.
- **Ignored there:** other keys (`t`, `sl`, `tp`, `b`, `u`, `id`, `cm` …). The alert editor does not warn about them.

## Conditionals and jumps

**After the command ran successfully and returned items:**
- `ifl` / `ifs`: the side of the returned position or order;
- `ifbg` / `ifsm`: the quantity compared with `lastqty` (`lastqty2` with `save`);
- `ifp`: partially filled.

**When something else happened:**
- **no items returned, with `ws` + `b`:** `ws` (wrong side) fires;
- **the result is `false`** (nothing at all exists): `nr` fires;
- **too few items** (fewer than `ret=N` (`expect=N`, a bare `expect` is 1), default 1, with `ifn`/`ifo`/`ret` set): a *conditional failure* "Not enough …"; with `ret=0`, any item is a failure;
  - conditional failure + `ifnp`/`ifnnp`: positions are checked, then the jump `ifnp` (position exists) or `ifnnp` (none);
  - slippage failure (`msl=`) + `ifslp`/`ifslnp`: the same with positions;
- **failure:**
  1. retries first (unless `err=continue`, or the error type is never retried);
  2. then a conditional failure jumps by `ifn`, everything else by `err`;
  3. without either, the alert **continues with the next line**;
- **success:** `ifo` (wins) or `skip` jumps.

**`if=` false:** jumps by `else=`, or skips just this line. **`cha=NAME`:** with `ife`/`ifd` jumps by the alert state; without, the line only runs if all matching alerts exist and are enabled.

**`ifl`/`ifs`/`ifbg`/`ifsm` without `c=`/`ch=`** imply `ch=position`, `ifp` implies `ch=order`. So `ifl=x` alone is already a position check.

### Target values

| Value | Number | Effect |
|---|---|---|
| `<label>` | | Jump to the label. Repeated jumps to the same label count as loop iterations for `max=`. |
| `<n>` | n | Skip the next n lines. |
| `continue` (for `err=`: `retry`) | 0 | No jump, next line. |
| `repeat` / `retry` (for `err=`: `continue`) | 0.5 | Repeat this line (for `err=`: ignore the error, no retries). |
| `this` / `loop` | −0.2 | Back to the last jump target (or the nearest label above). The bare key `loop` = `do=this`. |
| `back` | −0.5 | Return to the line after the last jump (subroutine). The bare keys `back` / `end` = `do=back`. |
| `abort` | −1 | Stop the alert. The bare keys `exit`, `abort`, `quit` = `do=abort`. |
| `closeside` | −2 | Cancel orders, close the position on `b=`'s side, stop. |
| `closeall` | −3 | Cancel orders, close all positions (limit at `ep=` if set, else market), stop. |
| `closemarket` | −4 | Cancel orders, close all positions at market, stop. |
| `cancelside` | −5 | Cancel orders of `b=`'s side, stop. |
| `cancelall` | −6 | Cancel orders (filtered by `cid=` / `eid=`), stop. |
| `cancel` | −7 | Cancel orders (filtered by `cid=` / `eid=`), **continue**. |

**The swap:** for every jump key except `err`, the words `retry` and `continue` are swapped. `ifn=continue` = go on, `ifn=retry` = repeat the line, while `err=continue` = no retries, go on.

**Loop control:**
- `max=N` limits the iterations of a jump or repeat (it counts the line's `_count`);
- `jd=` (`jumpdelay`) waits before a jump. The default `-3` means 3 s only on backward jumps; a positive value waits on every jump. `retrydelay=3s` is the same as `jd=-3s`;
- `time=` / `maxtime=` limits the time since the alert fired (`since=bar|cbar` for the bar start);
- a jump to an unknown label is an error, unless the line has `fb=` (the fallback target replaces it).

## Errors and retries

- **When the exchange options apply:** they enable retries for orders and/or cancels with `retries` and `timeout`. `retries=` / `timeout=` override them per line or as defaults.
- **Errors that are never retried:** invalid parameters, no balance, permission problems, among others. `retryall=1` retries them anyway; "not enough balance" is retried with the General Options "retry balance".
- **Warnings instead of errors:** some errors (e.g. "no position") are only warnings and don't trigger `err=`.
- **The default is `err` = 0:** after giving up, the alert simply goes on. **Stop it with `err=abort`** on the entry, or make it a default with `err=abort` in a default line.

## Several accounts

**`a=acc1,acc2,…` (sequential):**
- Each line runs once per account, one after another.
- Every jump is decided after the last account, and **one matching account is enough**:
  - error jumps (`err`, `ifn`): one failed account;
  - conditional jumps (`iflong`, `wrongside`, `nopos`, `iftimeout` …): one account that matched. A timeout (`iftimeout` and its variants) skips the command on that account;
  - success jumps (`iffound`, `skip`): only if no account failed or matched a conditional.
- Cancel/close targets (`err=cancel`, `iflong=closeall` …) run right away on each failed or matching account; the jump itself comes once.
- With mixed results there's no jump and the alert continues.
- Per-account values come from lists in the same order: `q=5%,10%` `sl=-1%,-2%` `l=5,10` (also `e`, `s`, `p`, `tp`, `ts`, `so` …).

**`ap=acc1,acc2,…` (parallel):**
- **Model:** everything after the `ap=` line branches out, almost like separate alerts, one per entry.
- It stands in a line without an action, alone or with defaults.
- From the next line on, each account gets its own independent run (log ids `…-1`, `…-2` …). The first account continues in the current run.
- Lines before `ap=` run once. Defaults and local `_vars` set before it are copied into every branch; after that each branch changes only its own copy. Global `$vars` stay shared.
- Each branch has its own jumps, conditionals, retries and `err=` handling: one branch aborting doesn't stop the others.
- Keep loops below the `ap=` line. A jump back above it re-runs the earlier lines in every branch, starts no new branches and logs "can only be used ONCE per alert".
- It can't be combined with `a=` in the same line and is allowed only once per alert.
- Entries can be `ex:sym:acc` (exchange and symbol per account).
- `[accs]` / `[accs filter]` / `[accs ex:filter]` / `[accs ex:sym:filter]` fill in the saved accounts.

## Calling other alerts

- **`run=NAME[,NAME2]`:** runs the other PV Alert in the current run and waits, like an include. **`trigger=NAME`:** starts it in parallel and goes on immediately. The `…en` variants (`runen`, `triggeren`) skip disabled alerts.
- **What the called alert gets:**
  - the caller's exchange:symbol;
  - its default params and account;
  - its variables;
  - as side, the line's `b=`, else the caller's side.
- **Not applied:** the called alert's filters.
- **Placeholders:** `[caller]` is the calling alert's id, and `[internal]` / `[fork]` are 1 inside such runs.
- `enable=` / `disable=` / `toggle=` (alert names, or `APP` for the global pause) and `interval=[alert,]cron|+minutes` change alerts.

## Variables

- **Local `_name`:** valid for one run. Sources: data lines, preset parameters, `set=`, `#…` defaults in the first line. **Global `$name`:** persisted and shared by all alerts; removing one affects running alerts immediately.
- **`set=` / `setvar=`:** `name:value`, comma separated. A `"string"` may contain `{field}` placeholders; anything else is an expression. It runs **after** the line's action. `inc` / `dec` / `mul` / `div=name[:n]` are shortcuts.
- **`save` / `sv`:** after an order, cancel, check, price or balance update, it stores `lastqty`, `lastqtysum`, `lastprice`, `lastavg`, `laststop`, `lastid`, `lastside`, `lasttype`, `laststatus`, `filled`, `left`, `lastprofit`, `lastpnl`, `lastrelsize` … (previous values as `…2`, `…3`), plus `lastask` / `lastbid` / … with `up`, and `lastavail` / `lasttotal` with `ub`. As a quantity always exact: `q=lastqty@` (or `q=50%l` for half), see SKILL.md section 4. **`leftover` / `lq`:** uses the saved leftover quantity of a partly filled order.
- **Where variables can be used:**
  - in `[...]` before the run;
  - in `if=` and `set=` expressions while running;
  - in parameters (`q=_x`, `p=_x+10`, `pr=_x`);
  - in notifications (`{_x}`, `{lastprice.2}`, `{price-close:2}`).
- **Built-in values of the running line** (no `set=` needed): `_count` how often this line has run in the current alert run (1 on the first run, loops and repeats count up, once per line with `a=`), `_time` timestamp in ms when this line started, `_line` its line number in the script. They work in `if=`, `set=` and notifications (`if=(_count > 3) abort`, `set=$started:_time`, `echo="line {_line}, run {_count}"`), not in `[...]`, which is resolved before the run. A local variable of the same name is shadowed.
