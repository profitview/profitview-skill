## 10. Style rules

1. No redundancy: no `ex=`/`sym=`/`a=` unless the target differs from the chart. If needed, put them **once** in a default line.
2. One script for both sides: unified placeholders instead of two copies.
3. Repeated logic goes into a preset that is called with parameters or via `run=`, not copied into every alert.
4. **Short where it's common, readable where it's not.** Few lines, but not the cryptic short keys:
   - keep the short everyday forms: `long=10%`, `close=50%`, `marketclose`, `cancel`, `ifpos=abort`, `q= p= sl= tp= ts= id=`, `market`;
   - write conditionals in their long form: `iflong=` / `ifshort=` / `iffound=` / `ifnone=` / `wrongside=` / `nopos=` / `iftimeout=` / `ifpartial=` / `ifrejected=` / `ifslip=`, not `ifl=` / `ifs=` / `ifo=` / `ifn=` / `ws=` / `nr=` / `ift=` …;
   - also long: `lev=` (not `l=`), `stop=` (not `so=`), `expect` (not `ret=1`), `maxslip=` (not `msl=`), `jumpdelay=` (not `jd=`), `wrongid=` (not `wid=`), `ex=` / `sym=` (not `e=` / `s=`), `maximum=` / `order=` (not `cm=` / `cmo=`);
   - jumps: `goto=label` for labels, `do=abort` / `do=cancelall` … for the pre-defined actions (not `skip=` / `jump=` / `go=`), and `abort` / `exit` alone to stop;
   - flags bare, since a bare flag is 1: `reverse` (not `cr=1`), `reduce` (not `r=1`), and `reduce=0` to turn it off.
5. Protect the entry: `err=abort` on the entry line, so the stops don't go out without a position. Use `cancel` before a new entry to clear old orders.
6. Give orders `id=`s (`id=[id]-SL`), so later lines and other alerts can target them.
7. Signed stops: `sl=[-]x tp=[+]y` (or explicit signs). With an entry offset measure from the order price: `sl=p[-]x tp=p[+]y` (not `slref=price tpref=price`). Same on a close with `p=`: `stop=p[+]0.1%`, not `stop=[+]0.1% soref=price`.
8. **Branch on the command that queries anyway.** Every check, close and cancel reads the current positions or orders from the exchange, one API request each. Rather than a separate check before it, put the branch on the command itself where the logic allows, often a close or check **without** a side filter plus `iflong=`/`ifshort=`: `marketclose save ifshort=goLong nopos=abort` closes whatever is open and jumps for a short, with one request instead of an `ifpos=isShort side=short` line plus a close (example "Flip whatever is open" in `reference/examples.md`). Fewer requests are faster and keep further from the exchange's rate limits.
9. Labels for branches, never a copied block. Keep jumps forward where possible, and use `max=` / `maxtime=` on every loop.
10. `#` comments for the intent of non-obvious lines, not for every line.
11. Read the check output: zero errors, and every warning understood.
