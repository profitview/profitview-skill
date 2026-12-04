---
name: pvtest-09
description: Test part 09 of the ProfitView alert syntax skill.
---

## 9. Presets, parameters, several accounts

- **The message names the preset:** `ENTRY` or `ENTRY(side=long,q=5,sl=61500)`.
  - Parameters become `_q`, `_sl` ...; `side` sets the unified side, and `ex`/`sym`/`a`/`ap` set the market and account (section 2).
  - Put values containing commas in quotes.
- **Several lines in one message** fire several presets in turn. Lines that match no preset run as legacy commands.
- **Presets are building blocks, like functions.** Few other bots have this, and it's what makes advanced setups possible: build small presets (entry, exits, trailing, cleanup, risk checks) and combine them instead of writing one long script.
  - `run=EXITS` calls another preset and waits, like an include or a function call. `trigger=EXITS` starts it in parallel and goes on immediately.
  - The called alert inherits the caller's market, account and defaults. `ex`/`sym`/`a`/`b` can be overridden on the `run=` line.
  - Its own filters and locks are ignored, and it runs even when disabled. The `…en` variants (`runen=`, `triggeren=`) only run enabled alerts, so `enable=`/`disable=` from other alerts can switch parts of a setup on and off.
- **Scheduled runs, no TradingView signal needed:** each preset can run on its own schedule in crontab format.
  - In the editor: *Run in Intervals* plus the *Edit* button, which builds the crontab expression.
  - From a script: `interval=NAME,<crontab>` sets it, `interval=NAME,+30m` runs it once in 30 minutes (stored as the date `minute hour day month * year`, switched off after the run; a date with the year can also be given directly, `30 14 24 12 * 2026`), and `interval=NAME,0` switches it off. Without a name it applies to the running alert itself.
  - A scheduled run has no chart, so the market comes from `ex=`/`sym=` in the script, its default lines, or the General Options. The side comes from the open position if the preset has *Detect Side* on.
  - Typical uses: periodic checks (move stops, close stale positions, trim at a PnL), timeouts (`interval=TIMEOUT,+2h` after an entry, where the `TIMEOUT` preset closes what is still open), and start/stop routines.
  - *Schedule* (the other option) works the other way round: it doesn't start the alert, it only permits TradingView signals within the schedule.
- **Several accounts:**
  - `a=acc1,acc2` runs each line once per account, **one after another**. Jumps are decided after the last account, and one account is enough: one failed account takes the `err=` jump, one matching account a conditional jump (`iflong=`, `wrongside=` …). Success jumps (`iffound=`, `skip=`) need all accounts to succeed.
  - `ap=acc1,acc2` in its own (default) line runs **everything after it in parallel**: the rest of the script branches out almost like separate alerts, one independent run per account (or `ex:sym:acc`), each with its own jumps and error handling. Lines before it run once; `_vars` and defaults set before it are copied into every branch. It's allowed once per alert; keep loops below it. **Prefer `ap=`** for trading.
  - Per-account values follow the account list: `ap=a1,a2` with `q=5%,10%`.
