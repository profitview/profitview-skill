---
name: profitview
description: Write, review, convert and explain ProfitView (PV) alert scripts, the "syntax" of PV Alerts and of TradingView alert messages sent to ProfitView (lines like `long=10% sl=-1% tp=2%`, `close=short`, presets like `ENTRY(side=long)`, `[side]` placeholders, labels and jumps, `if=`, variables). Use it whenever someone asks for a ProfitView alert, preset, syntax or TradingView message for ProfitView, or wants an existing script checked, shortened or converted from another bot's syntax, or asks why a ProfitView alert didn't run.
---

# ProfitView alert syntax

ProfitView runs scripts of `key=value` commands when a TradingView alert fires. The language is much more capable than the "one order per line, repeat everything" style that other bots use and that is all over the internet. **Don't write that style.** It works, but it is long and fragile. Use the defaults, placeholders and control flow described here.

This version of the skill has no bundled checker. Have every script you write checked in ProfitView's alert editor (section 12 of the guide), and treat its messages as the truth over this text.

**Before you write, review, convert or explain a script, read the guide: all 13 files below (they are short, read them in parallel).** They are the core of this skill, and the section numbers in this skill refer to them.

- `reference/guide-01-mental-model.md`: 1. Mental model
- `reference/guide-02-exchange-symbol-and-account.md`: 2. Exchange, symbol and account usually come for free
- `reference/guide-03-default-lines.md`: 3. Default lines
- `reference/guide-04-orders.md`: 4. Orders
- `reference/guide-05-cancel-close-check.md`: 5. Cancel, close, check
- `reference/guide-06-control-flow.md`: 6. Control flow
- `reference/guide-07-unified-alerts-one-script-for.md`: 7. Unified alerts: one script for long and short
- `reference/guide-08-variables-expressions.md`: 8. Variables, expressions, preprocessor
- `reference/guide-09-presets-parameters-several.md`: 9. Presets, parameters, several accounts
- `reference/guide-10-style-rules.md`: 10. Style rules
- `reference/guide-11-anti-patterns-rewrite-these.md`: 11. Anti-patterns (rewrite these)
- `reference/guide-12-workflow.md`: 12. Workflow
- `reference/guide-13-when-an-alert-doesn-t-run.md`: 13. When an alert doesn't run

## Reference files (read when needed)

- `reference/commands.md`: every key with aliases, values, defaults and notes.
- `reference/control-flow.md`: exact execution semantics (jumps, errors, retries, multi-account, parallel runs, presets).
- `reference/examples.md`: checked example scripts for common strategies.
