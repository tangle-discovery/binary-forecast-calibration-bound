# src/frontier_second.py

Second, independent floating-point computation of the frontier.

Needs Python 3 with numpy, scipy and mpmath; `spg.py` must sit in the same directory.

```python
"""Second, independent floating-point computation of eps*(n, s).

Differences from frontier_lp.py (no shared code):
 * variables are flows x_h on the whole prefix tree (h = every prefix of every
   sequence, including the empty prefix and full sequences), not only leaf
   probabilities;
 * the survival sums are built by a tree recursion (plus_h = sum over children),
   not by scanning each sequence;
 * feasibility at a given eps is decided by a phase-one problem
       minimise  sum_h v_h / w_h   s.t.  plus_h - eps*x_h + v_h >= 0,
                                         minus_h - eps*x_h + v'_h >= 0, flow conservation,
   and eps is feasible iff the minimum is (numerically) zero;
 * the solver is the HiGHS interior-point method.

Run:  python3 frontier_second.py n s [n s ...]
"""
import sys, itertools, time
import numpy as np
import scipy.sparse as sp
from scipy.optimize import linprog


def tree(n, s):
    """Prefix tree as lists: node 0 is the empty prefix."""
    prefix = [()]
    parent = [-1]
    children = [[]]
    index = {(): 0}
    frontier = [0]
    for depth in range(s):
        new = []
        for v in frontier:
            p = prefix[v]
            used = set(p)
            for c in range(1, n + 1):
                if c in used:
                    continue
                q = p + (c,)
                index[q] = len(prefix)
                prefix.append(q)
                parent.append(v)
                children.append([])
                children[v].append(index[q])
                new.append(index[q])
        frontier = new
    return prefix, parent, children


def leaves_below(prefix, children, s):
    """For every internal history h (1 <= |h| < s): leaves below h whose later cells
    are all above / all below the last cell of h."""
    plus, minus = {}, {}

    def rec(v, lo_ok_nodes):
        # lo_ok_nodes: list of (ancestor node, last cell, still_plus, still_minus)
        p = prefix[v]
        if len(p) == s:
            for (a, cell, okp, okm) in lo_ok_nodes:
                if okp:
                    plus.setdefault(a, []).append(v)
                if okm:
                    minus.setdefault(a, []).append(v)
            return
        for c in children[v]:
            cc = prefix[c][-1]
            nxt = [(a, cell, okp and cc > cell, okm and cc < cell) for (a, cell, okp, okm) in lo_ok_nodes]
            nxt = [t for t in nxt if t[2] or t[3]]
            if len(prefix[c]) < s:
                nxt.append((c, cc, True, True))
            rec(c, nxt)

    rec(0, [])
    return plus, minus


def phase_one(n, s, eps, cache={}):
    key = (n, s)
    if key not in cache:
        prefix, parent, children = tree(n, s)
        plus, minus = leaves_below(prefix, children, s)
        internal = [v for v in range(1, len(prefix)) if len(prefix[v]) < s]
        cache[key] = (prefix, parent, children, plus, minus, internal)
    prefix, parent, children, plus, minus, internal = cache[key]
    N = len(prefix)
    H = len(internal)
    # variables: x_0..x_{N-1}, then v_plus (H), v_minus (H)
    rows, cols, vals = [], [], []
    r = 0
    # flow conservation: x_v - sum_children x_c = 0 for internal v (including root)
    eq_r, eq_c, eq_v = [], [], []
    er = 0
    for v in range(N):
        if children[v]:
            eq_r.append(er); eq_c.append(v); eq_v.append(1.0)
            for c in children[v]:
                eq_r.append(er); eq_c.append(c); eq_v.append(-1.0)
            er += 1
    eq_r.append(er); eq_c.append(0); eq_v.append(1.0)
    b_eq = np.zeros(er + 1)
    b_eq[er] = 1.0
    A_eq = sp.csr_matrix((eq_v, (eq_r, eq_c)), shape=(er + 1, N + 2 * H))
    # survival: -(sum plus leaves) + eps x_h - v_h <= 0
    for i, v in enumerate(internal):
        for leaf in plus.get(v, []):
            rows.append(r); cols.append(leaf); vals.append(-1.0)
        rows.append(r); cols.append(v); vals.append(eps)
        rows.append(r); cols.append(N + i); vals.append(-1.0)
        r += 1
        for leaf in minus.get(v, []):
            rows.append(r); cols.append(leaf); vals.append(-1.0)
        rows.append(r); cols.append(v); vals.append(eps)
        rows.append(r); cols.append(N + H + i); vals.append(-1.0)
        r += 1
    A_ub = sp.csr_matrix((vals, (rows, cols)), shape=(r, N + 2 * H))
    c = np.zeros(N + 2 * H)
    for i, v in enumerate(internal):
        wt = 1000.0 ** (len(prefix[v]) - 1)
        c[N + i] = wt
        c[N + H + i] = wt
    res = linprog(c, A_ub=A_ub, b_ub=np.zeros(r), A_eq=A_eq, b_eq=b_eq,
                  bounds=[(0, None)] * (N + 2 * H), method="highs-ipm")
    if res.status != 0:
        raise RuntimeError(res.message)
    return res.fun


def second(n, s, tol=2e-8):
    t0 = time.time()
    if phase_one(n, s, 0.5) < 1e-9:
        return 0.5, time.time() - t0
    if phase_one(n, s, 1e-6) > 1e-9:
        return 0.0, time.time() - t0
    lo, hi = 1e-6, 0.5
    while hi - lo > tol:
        mid = (lo + hi) / 2
        if phase_one(n, s, mid) < 1e-9:
            lo = mid
        else:
            hi = mid
    return (lo + hi) / 2, time.time() - t0


if __name__ == "__main__":
    args = list(map(int, sys.argv[1:]))
    for n, s in zip(args[0::2], args[1::2]):
        e, sec = second(n, s)
        print(f"s={s} n={n} eps_second={e:.8f} seconds={sec:.1f}", flush=True)
```
