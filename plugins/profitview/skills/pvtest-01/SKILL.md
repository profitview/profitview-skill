---
name: pvtest-01
description: Test part 01 of the ProfitView alert syntax skill.
---

## 1. Mental model

- **A script is a list of lines; each line is one command.** It consists of space-separated `key=value` pairs. A bare `key` means `key=` (true for flags, a default value for shorthands).
  - Keys are case-insensitive and have aliases (`q` = `quantity` = `amount` = `size`).
  - Values containing spaces or `=` go in `"double quotes"` or `(parentheses)`.
- **Comments and line breaks:** `#` or `;` start a comment up to the end of the line. `|` separates lines like a newline, which is handy in one-line TradingView messages.
- **One action per line:** an order (`long=`, `short=`, `buy=`, `sell=`, `b=`), a cancel/close (`cancel`, `close=`), a check (`check=`, `ifpos=` ...), a balance or price update (`ub`, `up`), or running another alert (`run=`, `trigger=`). Everything else in the line is an option of that action.
- **Lines without an action** are *default lines* (section 3) or *internal* lines: `setvar=`, `inc=`, `n=`/`echo=`, `skip=`/`exit`, `enable=`/`disable=`, `interval=`.
- **Order of execution:** top to bottom. Any line can jump to a label, repeat itself, or stop the alert (section 6).
- **Where scripts live:** a *legacy alert* is commands written directly in the TradingView message. A *preset* (PV Alert) is a named script stored in ProfitView; the TradingView message then only contains its name, optionally with parameters (`ENTRY(side=long,q=5)`). Presets are the normal way: the logic stays in one place.
