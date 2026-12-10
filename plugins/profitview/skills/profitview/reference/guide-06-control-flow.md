## 6. Control flow

- **Labels:** a line `:entry` (alone on its line) marks a jump target; `:a,b` gives several names.
  - Jumping to a label that doesn't exist is an error unless the line also has `fb=` (a fallback target).
  - Reserved names (not usable as labels): `abort back this retry continue repeat skip do cancel cancelall cancelside closemarket closeall closeside`.
- **Jump and conditional keys** take a target: a label, a number of lines to skip, or one of the words below.

  Write the long form (first column); the short key in brackets is what logs and the reference use.

  | key | jumps when |
  |---|---|
  | `goto=<label>` / `do=<action>` (`skip`) | always (after the line succeeded) |
  | `iffound=` (`ifo`) | the cancel/close/check found something |
  | `ifnone=` (`ifn`) | it found nothing |
  | `nopos=` / `noorder=` (`nr`) | there's nothing open at all, regardless of filters |
  | `wrongside=` (`ws`) | something is open, but on the other side than `b=` |
  | `wrongid=` (`wid`) | a closing command with `checkid=` (`cid`) found no open order with that id |
  | `iflong=` / `ifshort=` (`ifl`, `ifs`) | the found position or order is long / short |
  | `ifpartial=` (`ifp`) | the found order is partially filled |
  | `ifbigger=` / `ifsmaller=` (`ifbg`, `ifsm`) | the size is bigger / smaller than the saved `lastqty` |
  | `ifrejected=` (`ifr`) | a post-only order was rejected |
  | `iftimeout=` (`ift`) | more than `maxtime=` has passed (`iftimefill` / `iftimenofill`: and the order was partly / not filled; `iftimepos` / `iftimenopos`: and a position exists / doesn't) |
  | `ifslip=` (`ifsl`) | slippage exceeded `maxslip=` |
  | `ifnomatchpos=` / `ifnomatchnopos=` (`ifnp`, `ifnnp`) | nothing matched, and a position exists / doesn't |
  | `err=` | the line failed (after its retries) |
  | `else=` | the `if=` condition of the line is false |
  | `ifenabled=` / `ifdisabled=` (`ife`, `ifd`) | with `cha=NAME`: that alert is enabled / disabled |

- **Target words:** for the always-jump key write `goto=` with a label and `do=` with one of these words (`do=abort`, `do=cancelall`); `skip=` only with a number of lines.
  - `abort` stops the alert. The bare keys `exit` / `abort` / `quit` are the same as `do=abort`.
  - `continue` goes on with the next line.
  - `retry` / `repeat` run the same line again. **For `err=` this is different:** `err=continue` means "no retries, go on".
  - `loop` (`this`) jumps back to the last label, and `back` (bare key `end`) returns to the line after the last jump, like a subroutine return.
  - `cancel`, `cancelall`, `cancelside`, `closemarket`, `closeall`, `closeside` first cancel orders or close positions, then stop the alert (`cancel` continues).
- **Errors:**
  - A failed line is retried per the exchange options (`retries=`, `timeout=` override that).
  - **By default the alert then continues with the next line.** Use `err=abort` on lines where later lines must not run without them, typically the entry.
- **Loop limits:** `max=N` stops a loop or repeat after N rounds; `retrydelay=3s` waits before a repeat or back jump; `maxtime=30s` (`time=`) limits by time since the alert fired.
- **Waiting:** `delay=0.5s` (`wait=`, also `m`/`h`, or `%` of the bar time).
- **Wait-until patterns:**
  - `iforder=retry id=ENTRY retrydelay=3s maxtime=1m iftimeout=cancelall` repeats the check while the order is open and cancels everything after one minute;
  - `ifpos=retry retrydelay=1s maxtime=5s iftimeout=timeout` waits until the position is closed.
- **Runtime conditions:** `if=(_rsi > 70) else=skipShort`. Without `else=`, a false condition just skips that one line. The operators are the same as in `[if]` (section 8). The line's own `_count` (runs so far, 1 on the first), `_time` (start in ms) and `_line` work here, in `set=` and in `{…}` of notifications, e.g. `if=(_count > 3) abort` ends a loop.
