---
name: pvtest-00
description: Test part 00 of the ProfitView alert syntax skill.
---

# ProfitView alert syntax

ProfitView runs scripts of `key=value` commands when a TradingView alert fires. The language is much more capable than the "one order per line, repeat everything" style that other bots use and that is all over the internet. **Don't write that style.** It works, but it is long and fragile. Use the defaults, placeholders and control flow described here.

This version of the skill has no bundled checker. Have every script you write checked in ProfitView's alert editor (step 12), and treat its messages as the truth over this text.
