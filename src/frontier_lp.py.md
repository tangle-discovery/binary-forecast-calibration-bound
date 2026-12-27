# src/frontier_lp.py

First computation of the small-(n, s) frontier, with exact certificates.

Needs Python 3 with numpy, scipy and mpmath; `spg.py` must sit in the same directory.

```python
"""Exact frontier of Definition 6.1 for small (n, s), first computation.

For n cells and s rounds, eps*(n, s) is the largest eps for which a no-reuse
oblivious strategy with worst-case preservation probability eps exists.

Method
------
Variables: P(q) for every sequence q of s distinct cells of {1..n}.
For a history h (a prefix of length i < s) write
    A+_h(q) = 1 if q extends h and every later cell of q is larger than h's last cell,
    A-_h(q) = 1 if q extends h and every later cell is smaller,
    B_h(q)  = 1 if q extends h.
Definition 6.1 with parameter eps holds iff  sum_q (A_h(q) - eps*B_h(q)) P(q) >= 0
for every h and both signs.  For fixed eps this is a linear feasibility problem;
we solve   t*(eps) = max_P min_h sum_q (A_h(q) - eps*B_h(q)) P(q)   (an LP) and
bisect on eps:  feasible iff t*(eps) >= 0.

Certificates (exact rational arithmetic, no floating point):
 * lower bound: the LP solution is rounded to rationals, renormalised, and its
   exact worst-case preservation probability is computed on every history;
 * upper bound: at eps_hi the LP dual gives weights lam_h >= 0, sum 1; exactly,
   t*(eps_hi) <= max_q sum_h lam_h (A_h(q) - eps_hi B_h(q)); if this is < 0 then
   eps*(n, s) < eps_hi.

Run:  python3 frontier_lp.py            (default grid)
      python3 frontier_lp.py n s        (one size)
"""
import sys, time, itertools, json
from fractions import Fraction as Fr
import numpy as np
import scipy.sparse as sp
from scipy.optimize import linprog


def build(n, s):
    seqs = list(itertools.permutations(range(1, n + 1), s))
    hist_index = {}
    rows_plus, rows_minus, rows_B = [], [], []   # (row, col)
    for col, q in enumerate(seqs):
        sufmin = [None] * s
        sufmax = [None] * s
        mn = mx = None
        for i in range(s - 1, -1, -1):
            sufmin[i], sufmax[i] = mn, mx
            mn = q[i] if mn is None else min(mn, q[i])
            mx = q[i] if mx is None else max(mx, q[i])
        for i in range(s - 1):
            h = q[: i + 1]
            r = hist_index.setdefault(h, len(hist_index))
            rows_B.append((r, col))
            if sufmin[i] > q[i]:
                rows_plus.append((r, col))
            if sufmax[i] < q[i]:
                rows_minus.append((r, col))
    H, Q = len(hist_index), len(seqs)

    def mat(pairs):
        if not pairs:
            return sp.csr_matrix((H, Q))
        r, c = zip(*pairs)
        return sp.csr_matrix((np.ones(len(pairs)), (r, c)), shape=(H, Q))

    return seqs, hist_index, mat(rows_plus), mat(rows_minus), mat(rows_B)


def solve_t(Ap, Am, B, eps, w):
    """max t  s.t.  (A_h - eps B_h) P >= t * w_h (both signs), sum P = 1, P >= 0.

    w_h > 0 are fixed row weights (10^-3 per level of depth).  Any positive weights
    give the same feasibility answer (feasible iff t* >= 0); weighting deep histories
    less keeps t* well away from rounding error when eps is slightly infeasible."""
    H, Q = B.shape
    M = sp.vstack([-(Ap - eps * B), -(Am - eps * B)]).tocsr()
    A_ub = sp.hstack([M, sp.csr_matrix(np.concatenate([w, w]).reshape(-1, 1))]).tocsr()
    c = np.zeros(Q + 1)
    c[-1] = -1.0
    A_eq = sp.csr_matrix(np.concatenate([np.ones(Q), [0.0]]).reshape(1, -1))
    res = linprog(c, A_ub=A_ub, b_ub=np.zeros(2 * H), A_eq=A_eq, b_eq=[1.0],
                  bounds=[(0, None)] * Q + [(None, None)], method="highs")
    if res.status != 0:
        raise RuntimeError(res.message)
    lam = -res.ineqlin.marginals
    return res.x[-1], res.x[:-1], lam


def depth_weights(hist_index, W=1000.0):
    w = np.zeros(len(hist_index))
    for h, r in hist_index.items():
        w[r] = W ** (-(len(h) - 1))
    return w


def exact_eps(n, s, seqs, P):
    """Exact worst-case preservation probability of the rational strategy P (dict seq->Fraction)."""
    tot, plus, minus = {}, {}, {}
    for q, p in P.items():
        mn = mx = None
        sufmin = [None] * s
        sufmax = [None] * s
        for i in range(s - 1, -1, -1):
            sufmin[i], sufmax[i] = mn, mx
            mn = q[i] if mn is None else min(mn, q[i])
            mx = q[i] if mx is None else max(mx, q[i])
        for i in range(s - 1):
            h = q[: i + 1]
            tot[h] = tot.get(h, 0) + p
            if sufmin[i] > q[i]:
                plus[h] = plus.get(h, 0) + p
            if sufmax[i] < q[i]:
                minus[h] = minus.get(h, 0) + p
    e = Fr(1)
    for h, t in tot.items():
        e = min(e, Fr(plus.get(h, 0)) / t, Fr(minus.get(h, 0)) / t)
    return e


def rationalise(seqs, x, den):
    """Round a float distribution to fractions with common denominator den, exact sum 1."""
    ints = [int(round(v * den)) if v > max(0.5 / den, 1e-10) else 0 for v in x]
    diff = den - sum(ints)
    j = max(range(len(ints)), key=lambda i: ints[i])
    ints[j] += diff
    return {q: Fr(v, den) for q, v in zip(seqs, ints) if v > 0}


def exact_upper(n, s, seqs, hist_index, lam, eps_hi):
    """Exact value of max_q sum_h lam_h (A_h(q) - eps_hi B_h(q)) for integer weights
    lam (rounded from the dual, both signs).  Returns the max as a Fraction
    (normalised by the weight total).  Negative => eps*(n,s) < eps_hi."""
    H = len(hist_index)
    scale = 10 ** 15 / max(lam)
    L = [max(0, int(round(v * scale))) for v in lam]
    total = sum(L)
    best = None
    for q in seqs:
        mn = mx = None
        sufmin = [None] * s
        sufmax = [None] * s
        for i in range(s - 1, -1, -1):
            sufmin[i], sufmax[i] = mn, mx
            mn = q[i] if mn is None else min(mn, q[i])
            mx = q[i] if mx is None else max(mx, q[i])
        v = Fr(0)
        for i in range(s - 1):
            r = hist_index[q[: i + 1]]
            lp, lm = L[r], L[H + r]
            v += (lp * (1 if sufmin[i] > q[i] else 0) + lm * (1 if sufmax[i] < q[i] else 0)) - eps_hi * (lp + lm)
        if best is None or v > best:
            best = v
    return best / total, L


def frontier(n, s, tol=1e-9, verbose=False):
    last = None
    for W in (1000.0, 100.0, 10.0, 1.0):   # fall back to milder row weights if the solver fails
        try:
            return frontier_with_weights(n, s, W, tol)
        except RuntimeError as err:
            last = err
    raise last


def frontier_with_weights(n, s, W, tol=1e-9):
    t0 = time.time()
    seqs, hist_index, Ap, Am, B = build(n, s)
    w = depth_weights(hist_index, W)
    lo, hi = 0.0, 0.5
    # eps = 1/2 feasible?
    t, x, lam = solve_t(Ap, Am, B, 0.5, w)
    if t >= -1e-10:
        lo = hi = 0.5
    else:
        t, x, lam = solve_t(Ap, Am, B, 1e-6, w)
        if t < -1e-12:
            lo = hi = 0.0
        else:
            lo = 1e-6
            while hi - lo > tol:
                mid = (lo + hi) / 2
                t, x, lam = solve_t(Ap, Am, B, mid, w)
                if t >= -1e-12:
                    lo = mid
                else:
                    hi = mid
    est = (lo + hi) / 2
    out = {"n": n, "s": s, "sequences": len(seqs), "histories": len(hist_index), "row_weight_base": W, "eps_float": est}
    # exact lower bound
    if est > 0:
        guess = Fr(est).limit_denominator(64)
        target = float(guess) if abs(float(guess) - est) < 5e-7 else est - 1e-6
        t, x, lam = solve_t(Ap, Am, B, target, w)
        best = Fr(0)
        for den in (2 ** 4 * 3 ** 3 * 5 * 7, 10 ** 12, 10 ** 15):
            P = rationalise(seqs, x, den)
            e = exact_eps(n, s, seqs, P)
            if e > best:
                best, bestP, bestden = e, P, den
            if abs(float(guess) - est) < 5e-7 and e >= guess:
                break
        out["lower_exact"] = str(best)
        out["lower_float"] = float(best)
        out["lower_support"] = len(bestP)
        out["strategy"] = {" ".join(map(str, q)): str(p) for q, p in sorted(bestP.items())}
        out["guess"] = str(guess) if abs(float(guess) - est) < 5e-7 else None
    else:
        out["lower_exact"] = "0"
        out["lower_float"] = 0.0
        out["guess"] = "0"
    # exact upper bound
    if est < 0.5:
        out["upper_exact"] = None
        for margin in (Fr(1, 10 ** 6), Fr(2, 10 ** 6), Fr(5, 10 ** 6), Fr(1, 10 ** 5), Fr(3, 10 ** 5), Fr(1, 10 ** 4), Fr(1, 10 ** 3)):
            eps_hi = Fr(est).limit_denominator(10 ** 7) + margin
            t, x, lam = solve_t(Ap, Am, B, float(eps_hi), w)
            val, L = exact_upper(n, s, seqs, hist_index, lam, eps_hi)
            if val < 0:
                out["upper_exact"] = str(eps_hi)
                out["upper_float"] = float(eps_hi)
                out["upper_certificate_value"] = float(val)
                H = len(hist_index)
                out["dual"] = {" ".join(map(str, h)): [L[r], L[H + r]] for h, r in hist_index.items() if L[r] or L[H + r]}
                break
    else:
        out["upper_exact"] = "1/2"
        out["upper_float"] = 0.5
    out["seconds"] = round(time.time() - t0, 1)
    return out


if __name__ == "__main__":
    if len(sys.argv) == 3:
        grid = [(int(sys.argv[1]), int(sys.argv[2]))]
    else:
        grid = ([(n, 2) for n in range(2, 6)] + [(n, 3) for n in range(3, 10)] + [(n, 4) for n in range(4, 17)]
                + [(n, 5) for n in range(5, 14)])
    for n, s in grid:
        r = frontier(n, s)
        strat = r.pop("strategy", None)
        dual = r.pop("dual", None)
        print(json.dumps(r), flush=True)
        with open(f"cert_n{n}_s{s}.json", "w") as f:
            json.dump({"n": n, "s": s, "eps_float": r["eps_float"], "lower_exact": r["lower_exact"],
                       "upper_exact": r["upper_exact"], "strategy": strat, "dual": dual}, f)
```
