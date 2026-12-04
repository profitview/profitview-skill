---
name: pvtest-13
description: Test part 13 of the ProfitView alert syntax skill.
---

## 13. When an alert doesn't run

The script is often fine. Check the ProfitView log (each alert has an id like `[R12]`) for these first:

- **"Too much time between firing and running of alert!"**: the most common cause of a missed signal. *Maximum time since alert fired* (General Options, default **60 s**) is a safety feature: a signal that reaches ProfitView more than that many seconds after TradingView fired it is dropped, so a stale signal can't open a position at a price that moved on. TradingView sometimes delivers late, and so do an unstable connection or a busy computer. The log line "Received Alert ... (Ns slippage)" shows the delay of every alert. Raise the limit to what the strategy can tolerate; `0` turns the check off, which isn't recommended for live trading.
- **"No matching PV alert found" / "Running of legacy alerts disabled!"**: the message didn't name a preset (check the spelling and the parameters, `ENTRY(side=long)`), so ProfitView tried to run it as a legacy alert. With *Disable legacy alerts* switched on (General Options), it is then ignored.
- **A `FILTER:` / `LEGACY FILTER:` warning:** a bar, repeat or lock filter of the preset or the General Options held the alert back.
