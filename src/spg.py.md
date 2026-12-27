# src/spg.py

Exact strategy tools: brute-force checker of Definition 6.1, composition, the family S(k), the scheme Sigma(rho, J), and Lemma 7.1's strategy.

Needs Python 3 with numpy, scipy and mpmath; `spg.py` must sit in the same directory.

```python
"""Sign-preservation game: exact tools for oblivious no-reuse Player-P strategies.

A strategy (Definition 6.1 of arXiv 2406.13668 v4) is a probability distribution
over sequences (k_1, ..., k_s) of distinct cells in {1, ..., n}.  Everything here
is exact: probabilities are fractions.Fraction.

Conventions
-----------
plus survival  at round i, history h:  P[ k_j > k_i for all j > i | k_1..k_i = h ]
minus survival at round i, history h:  P[ k_j < k_i for all j > i | k_1..k_i = h ]
For i = s both are 1 (nothing comes later).
"""
from fractions import Fraction as Fr
from itertools import product
from math import comb


class Strategy:
    """n cells, s rounds, dist: dict mapping a tuple of s cells to its probability."""

    def __init__(self, n, s, dist):
        self.n, self.s = n, s
        self.dist = {q: Fr(p) for q, p in dist.items() if p != 0}

    def support_size(self):
        return len(self.dist)


def check(st):
    """Brute-force check of Definition 6.1 on every positive-probability history.

    Returns a dict with
      ok_distinct : every sequence has s distinct cells inside 1..n
      total       : sum of probabilities (must be 1)
      eps_plus, eps_minus : minimum over all rounds i and histories of the two
                    conditional survival probabilities
      per_round   : list over rounds i of (min plus survival, min minus survival)
      cells_per_round : list over rounds of the number of distinct cells played
    """
    n, s = st.n, st.s
    tot, plus, minus = {}, {}, {}
    ok = True
    total = Fr(0)
    cells = [set() for _ in range(s)]
    for q, p in st.dist.items():
        total += p
        if len(q) != s or len(set(q)) != s or min(q) < 1 or max(q) > n:
            ok = False
        # suffix min / max
        sufmin = [None] * s
        sufmax = [None] * s
        mn, mx = None, None
        for i in range(s - 1, -1, -1):
            sufmin[i], sufmax[i] = mn, mx
            mn = q[i] if mn is None else min(mn, q[i])
            mx = q[i] if mx is None else max(mx, q[i])
        for i in range(s):
            h = q[: i + 1]
            cells[i].add(q[i])
            tot[h] = tot.get(h, Fr(0)) + p
            if sufmin[i] is None or sufmin[i] > q[i]:
                plus[h] = plus.get(h, Fr(0)) + p
            if sufmax[i] is None or sufmax[i] < q[i]:
                minus[h] = minus.get(h, Fr(0)) + p
    per_round = [[Fr(1), Fr(1)] for _ in range(s)]
    for h, t in tot.items():
        i = len(h) - 1
        a = plus.get(h, Fr(0)) / t
        b = minus.get(h, Fr(0)) / t
        if a < per_round[i][0]:
            per_round[i][0] = a
        if b < per_round[i][1]:
            per_round[i][1] = b
    return {
        "ok_distinct": ok,
        "total": total,
        "eps_plus": min(a for a, _ in per_round),
        "eps_minus": min(b for _, b in per_round),
        "per_round": [tuple(x) for x in per_round],
        "cells_per_round": [len(c) for c in cells],
        "histories": len(tot),
    }


def eps(st):
    c = check(st)
    assert c["ok_distinct"] and c["total"] == 1
    return min(c["eps_plus"], c["eps_minus"])


def from_coordinates(outcomes):
    """outcomes: list of (probability, sequence of real coordinates).
    Cells are the distinct coordinates, numbered 1..n from left to right."""
    coords = sorted({x for _, seq in outcomes for x in seq})
    rank = {x: i + 1 for i, x in enumerate(coords)}
    dist = {}
    s = len(outcomes[0][1])
    for p, seq in outcomes:
        q = tuple(rank[x] for x in seq)
        dist[q] = dist.get(q, Fr(0)) + Fr(p)
    return Strategy(len(coords), s, dist)


def delete_rounds(st, keep):
    """Marginal of st on the rounds in `keep` (0-based, increasing), cells renumbered
    to the ones still used."""
    keep = list(keep)
    out = []
    for q, p in st.dist.items():
        out.append((p, tuple(q[i] for i in keep)))
    return from_coordinates(out)


def compose(outer, inners):
    """Composition (Lemma 1 of proof.md).

    outer  : Strategy with r rounds on N outer cells.
    inners : list of r Strategies; inners[i] is played inside the block of the
             outer cell chosen at outer round i, with fresh independent randomness.
    The block of outer cell c has size max{ inners[i].n : outer round i can play c }.
    Returns the composite Strategy with sum_i inners[i].s rounds.
    """
    r = outer.s
    assert len(inners) == r
    size = {}
    for q in outer.dist:
        for i, c in enumerate(q):
            size[c] = max(size.get(c, 0), inners[i].n)
    offset, acc = {}, 0
    for c in sorted(size):
        offset[c] = acc
        acc += size[c]
    n = acc
    dist = {}
    inner_items = [list(I.dist.items()) for I in inners]
    for q, p in outer.dist.items():
        for combo in product(*inner_items):
            pp = p
            seq = []
            for i, (iq, ip) in enumerate(combo):
                pp *= ip
                base = offset[q[i]]
                seq.extend(base + x for x in iq)
            t = tuple(seq)
            dist[t] = dist.get(t, Fr(0)) + pp
    return Strategy(n, sum(I.s for I in inners), dist)


SINGLE = Strategy(1, 1, {(1,): Fr(1)})


def family(scheme, k, _cache=None):
    """The recursive family S(k) built from a scheme (a Strategy with r rounds).

    k is a tuple of r non-negative integers.  S(0,...,0) is the one-round,
    one-cell strategy.  Otherwise S(k) is the scheme restricted to the rounds i
    with k_i >= 1, with S(k - e_i) played inside outer round i.
    """
    if _cache is None:
        _cache = {}
    k = tuple(k)
    if k in _cache:
        return _cache[k]
    if sum(k) == 0:
        res = SINGLE
    else:
        keep = [i for i, ki in enumerate(k) if ki >= 1]
        outer = delete_rounds(scheme, keep)
        inners = []
        for i in keep:
            kk = list(k)
            kk[i] -= 1
            inners.append(family(scheme, tuple(kk), _cache))
        res = compose(outer, inners)
    _cache[k] = res
    return res


def multinomial(k):
    tot, out = 0, 1
    for ki in k:
        tot += ki
        out *= comb(tot, ki)
    return out


# ----------------------------------------------------------------------------
# Schemes
# ----------------------------------------------------------------------------

def scheme_binomial():
    """Two rounds on three cells: the middle cell, then the left or right cell
    with probability 1/2 each.  Its family is the binomial family of Lemma 7.1."""
    return Strategy(3, 2, {(2, 1): Fr(1, 2), (2, 3): Fr(1, 2)})


def scheme_new(rho, J):
    """The scheme Sigma(rho, J): J + 2 rounds on 2^(J+1) + 1 cells.

    Round 1 plays the centre (coordinate 0).
    Rounds 2..J+1 walk a binary-search path on one side of the centre:
        the first step goes to side d_0 (coordinate d_0),
        step j+1 moves by d_j * 2^-j from the previous path cell (j = 1..J-1).
    Round J+2 plays the far end on side H (coordinate 2H).
    Law: d_0 is a fair sign.  Given d_0, the signs d_1..d_{J-1} and H are
    independent, with P[d_j = -d_0] = rho and P[H = d_0] = rho.
    """
    rho = Fr(rho)
    outcomes = []
    for d0 in (1, -1):
        for rest in product((1, -1), repeat=J - 1):
            for H in (1, -1):
                p = Fr(1, 2)
                for dj in rest:
                    p *= rho if dj == -d0 else 1 - rho
                p *= rho if H == d0 else 1 - rho
                seq = [Fr(0)]
                x = Fr(d0)
                seq.append(x)
                for j, dj in enumerate(rest, start=1):
                    x = x + Fr(dj, 2 ** j)
                    seq.append(x)
                seq.append(Fr(2 * H))
                outcomes.append((p, tuple(seq)))
    return from_coordinates(outcomes)


def scheme_new_classes(rho, J):
    """Claimed per-round guarantees (delta_i) and cell counts (c_i) of Sigma(rho, J)."""
    rho = Fr(rho)
    u = rho * (1 - rho)
    delta = [rho / 2] + [u] * (J - 1) + [1 - rho] + [Fr(1)]
    cells = [1] + [2 ** (j + 1) for j in range(J)] + [2]
    return delta, cells


# ----------------------------------------------------------------------------
# Lemma 7.1 of the paper, built literally from its proof
# ----------------------------------------------------------------------------

def binomial_paper(d, k):
    """The strategy of Lemma 7.1: strings w in {0,1}^d with k zeros in
    lexicographic order; q_l = w_l * xi_{w[1:l-1]} with i.i.d. fair signs xi."""
    ws = [w for w in product((0, 1), repeat=d) if w.count(0) == k]
    ws.sort()
    cells = [q for q in product((-1, 0, 1), repeat=d) if q.count(0) == k]
    cells.sort()
    rank = {q: i + 1 for i, q in enumerate(cells)}
    prefixes = sorted({w[:l] for w in ws for l in range(d) if w[l] == 1})
    dist = {}
    pr = Fr(1, 2 ** len(prefixes))
    for signs in product((1, -1), repeat=len(prefixes)):
        xi = dict(zip(prefixes, signs))
        seq = []
        for w in ws:
            q = tuple(w[l] * xi[w[:l]] if w[l] == 1 else 0 for l in range(d))
            seq.append(rank[q])
        t = tuple(seq)
        dist[t] = dist.get(t, Fr(0)) + pr
    return Strategy(len(cells), len(ws), dist)
```
