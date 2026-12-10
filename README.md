# ProfitView alert syntax skill

A skill for Claude that writes, checks, converts and explains alert scripts for [ProfitView](https://profitview.app), the Chrome extension that trades from TradingView alerts. It knows the ProfitView commands and has scripts checked in ProfitView's alert editor. The skill zip on [profitview.app/skill](https://profitview.app/skill/) also bundles a checker built from the extension's own parser, so Claude can check scripts itself (Node 18+).

Version 1.3.111, built from ProfitView 1.3.111 (2026-12-09).

## Install

**Claude Code**

```
/plugin marketplace add profitview/profitview-skill
/plugin install profitview@profitview
```

Turn on auto-update for the `profitview` marketplace under `/plugin` > Marketplaces to get new versions with each ProfitView release.

**Claude apps (claude.ai, desktop):** Customize > Plugins > Add marketplace, then `https://github.com/profitview/profitview-skill`. Or download the skill zip with the checker from [profitview.app/skill](https://profitview.app/skill/) and upload it under Customize > Skills.

Then just ask, e.g. "Write a ProfitView alert that opens a long with 10% of the balance, 1% stop loss and 2% take profit".

## Contents

- `plugins/profitview/skills/profitview/`: the skill (`SKILL.md`, `reference/`)

Generated from the ProfitView sources with each release, changes made here are overwritten. MIT licensed, see [LICENSE](LICENSE).
