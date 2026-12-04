---
name: profitview
description: Write, review, convert and explain ProfitView (PV) alert scripts, the "syntax" of PV Alerts and of TradingView alert messages sent to ProfitView (lines like `long=10% sl=-1% tp=2%`, `close=short`, presets like `ENTRY(side=long)`, `[side]` placeholders, labels and jumps, `if=`, variables). Use it whenever someone asks for a ProfitView alert, preset, syntax or TradingView message for ProfitView, or wants an existing script checked, shortened or converted from another bot's syntax, or asks why a ProfitView alert didn't run.
---

# ProfitView alert syntax

ProfitView runs scripts of `key=value` commands when a TradingView alert fires. The language is much more capable than the "one order per line, repeat everything" style that other bots use and that is all over the internet. **Don't write that style.** It works, but it is long and fragile. Use the defaults, placeholders and control flow described here.

This version of the skill has no bundled checker. Have every script you write checked in ProfitView's alert editor (section 12 of the guide), and treat its messages as the truth over this text.

**Before you write, review, convert or explain a script, read `reference/guide.md`.** It is the core of this skill (sections 1-13: mental model, defaults, orders, control flow, unified alerts, variables, presets, style rules, anti-patterns, workflow, troubleshooting), and the section numbers in this skill refer to it.

## Reference files (read when needed)

- `reference/guide.md`: the guide, always read it first.
- `reference/commands.md`: every key with aliases, values, defaults and notes.
- `reference/control-flow.md`: exact execution semantics (jumps, errors, retries, multi-account, parallel runs, presets).
- `reference/examples.md`: checked example scripts for common strategies.
