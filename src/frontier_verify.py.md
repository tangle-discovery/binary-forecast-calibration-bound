# src/frontier_verify.py

Independent exact check of the frontier certificates.

Needs Python 3 with numpy, scipy and mpmath; `spg.py` must sit in the same directory.

```python
"""Independent exact check of the frontier certificates written by frontier_lp.py.

It shares no code with frontier_lp.py.  For each certificate file cert_n<n>_s<s>.json:
 * lower bound: the printed strategy (exact rationals) is checked with spg.check on
   every history; its exact worst-case preservation probability must equal the stored
   lower bound;
 * upper bound: with the stored non-negative integer weights L+_h, L-_h on histories,
       V(q) = sum over proper prefixes h of q of
              L+_h * [all later cells of q exceed last(h)]
            + L-_h * [all later cells of q are below last(h)]
            - eps_hi * (L+_h + L-_h)
   is computed for EVERY sequence q of s distinct cells.  If V(q) < 0 for all q, no
   strategy has worst-case preservation probability >= eps_hi (multiply the survival
   inequalities by the weights and sum: the result is sum_q P(q) V(q) >= 0, impossible).

Run:  python3 frontier_verify.py DIR
"""
import sys, json, glob, itertools, os
from fractions import Fraction as Fr
from spg import Strategy, check

d = sys.argv[1] if len(sys.argv) > 1 else "."
allok = True
files = sorted(glob.glob(os.path.join(d, "cert_n*_s*.json")), key=lambda f: (json.load(open(f))["s"], json.load(open(f))["n"]))
print(" s  n  lower bound (exact, checked)        upper bound (exact, checked)       width")
for f in files:
    c = json.load(open(f))
    n, s = c["n"], c["s"]
    # ---- lower bound
    if c["strategy"]:
        dist = {tuple(int(x) for x in k.split()): Fr(v) for k, v in c["strategy"].items()}
        st = Strategy(n, s, dist)
        r = check(st)
        low = min(r["eps_plus"], r["eps_minus"])
        ok_low = r["ok_distinct"] and r["total"] == 1 and low == Fr(c["lower_exact"])
    else:
        low = Fr(0)
        ok_low = Fr(c["lower_exact"]) == 0
    # ---- upper bound
    if c["upper_exact"] == "1/2" and not c["dual"]:
        # every strategy has eps <= 1/2 when s >= 2: the two survival events of round 1 are disjoint
        up, ok_up = Fr(1, 2), s >= 2
        strict = False
    else:
        up = Fr(c["upper_exact"])
        L = {tuple(int(x) for x in k.split()): v for k, v in c["dual"].items()}
        ok_up = all(a >= 0 and b >= 0 for a, b in L.values()) and any(a or b for a, b in L.values())
        worst = None
        for q in itertools.permutations(range(1, n + 1), s):
            v = Fr(0)
            for i in range(s - 1):
                w = L.get(q[: i + 1])
                if w is None:
                    continue
                later = q[i + 1:]
                v += w[0] * (1 if min(later) > q[i] else 0) + w[1] * (1 if max(later) < q[i] else 0) - up * (w[0] + w[1])
            if worst is None or v > worst:
                worst = v
        ok_up = ok_up and worst < 0
        strict = True
    ok = ok_low and ok_up and low <= up
    allok = allok and ok
    print(f"{s:2d} {n:2d}  {float(low):.9f} {'ok ' if ok_low else 'BAD'}  eps* {'<' if strict else '<='} {float(up):.9f} {'ok ' if ok_up else 'BAD'}  {float(up - low):.2e}", flush=True)
print("ALL CERTIFICATES VERIFIED" if allok else "SOME CERTIFICATE FAILED")
```
