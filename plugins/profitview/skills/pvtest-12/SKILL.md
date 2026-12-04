---
name: pvtest-12
description: Test part 12 of the ProfitView alert syntax skill.
---

## 12. Workflow

1. **Clarify:** exchange and market type (spot/linear/inverse), preset or legacy, one or both sides, which accounts, stops on the entry or as separate orders.
2. **Write a short, readable script** following sections 2–10.
3. **Have it checked:** ask the user to paste the script into ProfitView's alert editor (a PV Alert, or the alert message). It marks errors and warnings per line with the extension's own parser, warnings also flag what only goes wrong at runtime (keys that a line without an action drops, `ap=` misuse, `p=`/`q=` without a side, the `sl`/`tp` reference price pitfalls of sections 4 and 5). The skill from https://profitview.app also bundles that parser as a script, so Claude can run the check itself.
4. **Fix every error.** Explain or remove every warning.
5. **When you hand the script over,** state which TradingView message triggers it and what each part does, in one or two sentences.
