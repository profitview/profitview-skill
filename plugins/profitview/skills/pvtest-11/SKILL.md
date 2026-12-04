---
name: pvtest-11
description: Test part 11 of the ProfitView alert syntax skill.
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
