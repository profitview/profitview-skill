# ProfitView alert syntax skill

A skill for Claude that writes, checks, converts and explains alert scripts for [ProfitView](https://profitview.app), the Chrome extension that trades from TradingView alerts. It knows the ProfitView commands, and its checker (`scripts/check.js`, Node 18+) is built from the extension's own parser, so scripts are checked the way ProfitView reads them.

Version 1.3.110, built from ProfitView 1.3.110 (2026-11-31).

## Install

**Claude Code**

```
/plugin marketplace add profitview/profitview-skill
/plugin install profitview@profitview
```

Turn on auto-update for the `profitview` marketplace under `/plugin` > Marketplaces to get new versions with each ProfitView release.

**Claude apps (claude.ai, desktop):** Customize > Plugins > Add marketplace, then `https://github.com/profitview/profitview-skill`. Or download the skill zip from [profitview.app](https://profitview.app) and upload it under Customize > Skills.

Then just ask, e.g. "Write a ProfitView alert that opens a long with 10% of the balance, 1% stop loss and 2% take profit".

## Contents

- `plugins/profitview/skills/profitview/`: the skill (`SKILL.md`, `reference/`, `scripts/check.js`)

Generated from the ProfitView sources with each release, changes made here are overwritten.

## License

The documentation is MIT licensed. `scripts/check.js` is proprietary: it may only be used unmodified, as part of this skill, to check scripts for ProfitView. See [LICENSE](LICENSE).
