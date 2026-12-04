---
name: pvtest-q4
description: Test part q4 of the ProfitView alert syntax skill.
---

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
