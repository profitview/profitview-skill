---
name: pvtest-03
description: Test part 03 of the ProfitView alert syntax skill.
---

## 3. Default lines

A line **without any action** sets defaults for **all following lines**:

```pv
ex=bybit sym=ethusdt a=main lev=5 q=10%
long
```

- **Only these keys work as defaults:** `a e s l q p pr qr d bc pc jd err retries retryall timeout y pm since iso mt ismargin lr minb maxb minp maxp minq maxq sv`.
- **Not:** `t` (order type), `sl`, `tp`, `b`/side, `u`, `id`, `cm`. Put those on the action line.
- A line that also contains `n=`, `setvar=`, `skip=`, `enable=` ... sets **no** defaults. Keep default lines pure.
- A later default line overrides earlier defaults. A value on the action line always wins.
- Built-in defaults: `q=100% t=limit p=0 u=contracts y=balance a=*`.
