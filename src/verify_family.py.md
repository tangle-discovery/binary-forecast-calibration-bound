# src/verify_family.py

Brute-force verification of every finite claim used in proof.md.

Needs Python 3 with numpy, scipy and mpmath; `spg.py` must sit in the same directory.

```python
"""Brute-force verification of every finite claim used in proof.md.

All probabilities are exact fractions; every positive-probability history of
every strategy below is enumerated.  Run:  python3 verify_family.py
"""
import itertools, random, time
from fractions import Fraction as Fr
from math import comb
from spg import (Strategy, check, eps, compose, delete_rounds, family, multinomial,
                 scheme_binomial, scheme_new, scheme_new_classes, binomial_paper, SINGLE)

ALL_OK = True


def report(name, ok, extra=""):
    global ALL_OK
    ALL_OK = ALL_OK and ok
    print(("PASS " if ok else "FAIL ") + name + ((" | " + extra) if extra else ""), flush=True)


print("== 1. Control: the strategy of Lemma 7.1, built literally from its proof ==")
for d, k in [(1, 0), (2, 1), (3, 1), (3, 2), (4, 1), (4, 2), (4, 3), (5, 1), (5, 4)]:
    st = binomial_paper(d, k)
    c = check(st)
    e = min(c["eps_plus"], c["eps_minus"])
    ok = (st.n == comb(d, k) * 2 ** (d - k) and st.s == comb(d, k) and e == Fr(1, 2 ** k)
          and c["ok_distinct"] and c["total"] == 1)
    report(f"Lemma 7.1 (d={d},k={k})", ok, f"n={st.n} s={st.s} eps={e} histories={c['histories']}")

print()
print("== 2. The scheme Sigma(rho, J): per-round guarantees on every history ==")
for rho in (Fr(1, 2), Fr(5, 9), Fr(3, 5), Fr(2, 3)):
    for J in range(1, 8):
        sc = scheme_new(rho, J)
        c = check(sc)
        dl, cl = scheme_new_classes(rho, J)
        # cell sets of different rounds are disjoint
        cells = [set() for _ in range(sc.s)]
        for q in sc.dist:
            for i, x in enumerate(q):
                cells[i].add(x)
        disjoint = sum(len(x) for x in cells) == len(set().union(*cells))
        got = [min(a, b) for a, b in c["per_round"]]
        ok = (got == dl and c["cells_per_round"] == cl and sc.n == 2 ** (J + 1) + 1 and sc.s == J + 2
              and disjoint and c["ok_distinct"] and c["total"] == 1)
        report(f"Sigma(rho={rho},J={J})", ok,
               f"n={sc.n} s={sc.s} histories={c['histories']} min-per-round={[str(x) for x in got]}")

for rho, J in [(Fr(5, 9), 8), (Fr(5, 9), 9), (Fr(5, 9), 10), (Fr(5, 9), 11), (Fr(7, 12), 10)]:
    sc = scheme_new(rho, J)
    c = check(sc)
    dl, cl = scheme_new_classes(rho, J)
    got = [min(a, b) for a, b in c["per_round"]]
    ok = (got == dl and c["cells_per_round"] == cl and sc.n == 2 ** (J + 1) + 1 and sc.s == J + 2
          and c["ok_distinct"] and c["total"] == 1)
    report(f"Sigma(rho={rho},J={J})", ok, f"n={sc.n} s={sc.s} histories={c['histories']}")

print()
print("== 3. Lemma 1 (deleting rounds keeps each remaining round's guarantee) ==")
random.seed(1)
for rho, J in [(Fr(5, 9), 3), (Fr(5, 9), 5), (Fr(3, 5), 4)]:
    sc = scheme_new(rho, J)
    dl, cl = scheme_new_classes(rho, J)
    r = sc.s
    good = True
    count = 0
    for mask in range(1, 2 ** r):
        keep = [i for i in range(r) if mask >> i & 1]
        sub = delete_rounds(sc, keep)
        c = check(sub)
        for pos, i in enumerate(keep):
            a, b = c["per_round"][pos]
            if min(a, b) < dl[i] or c["cells_per_round"][pos] != cl[i]:
                good = False
        count += 1
    report(f"all {count} round subsets of Sigma(rho={rho},J={J})", good)

print()
print("== 4. Lemma 2 (composition): composite survival equals outer times inner on every history ==")


def random_strategy(n, s, m, rng):
    pool = list(itertools.permutations(range(1, n + 1), s))
    seqs = rng.sample(pool, min(m, len(pool)))
    w = [rng.randint(1, 5) for _ in seqs]
    return Strategy(n, s, {q: Fr(x, sum(w)) for q, x in zip(seqs, w)})


def survival_table(st):
    """history -> (plus, minus) exact conditional survival probabilities."""
    tot, plus, minus = {}, {}, {}
    for q, p in st.dist.items():
        for i in range(st.s):
            h = q[: i + 1]
            tot[h] = tot.get(h, 0) + p
            if all(x > q[i] for x in q[i + 1:]):
                plus[h] = plus.get(h, 0) + p
            if all(x < q[i] for x in q[i + 1:]):
                minus[h] = minus.get(h, 0) + p
    return {h: (Fr(plus.get(h, 0)) / t, Fr(minus.get(h, 0)) / t) for h, t in tot.items()}


rng = random.Random(7)
for trial in range(6):
    outer = random_strategy(5, 3, 6, rng)
    inners = [random_strategy(rng.choice([2, 3]), 2, rng.choice([2, 3]), rng) for _ in range(3)]
    comp = compose(outer, inners)
    T_out, T_in, T_c = survival_table(outer), [survival_table(I) for I in inners], survival_table(comp)
    # recompute the block layout exactly as compose does
    size = {}
    for q in outer.dist:
        for i, c in enumerate(q):
            size[c] = max(size.get(c, 0), inners[i].n)
    offset, acc = {}, 0
    for c in sorted(size):
        offset[c] = acc
        acc += size[c]
    good = True
    for q, p in outer.dist.items():
        for combo in itertools.product(*[list(I.dist) for I in inners]):
            seq = []
            for i, iq in enumerate(combo):
                for j in range(len(iq)):
                    seq.append(offset[q[i]] + iq[j])
                    want = (T_out[q[: i + 1]][0] * T_in[i][iq[: j + 1]][0],
                            T_out[q[: i + 1]][1] * T_in[i][iq[: j + 1]][1])
                    if T_c[tuple(seq)] != want:
                        good = False
    report(f"random composition #{trial}", good and comp.s == sum(I.s for I in inners) and comp.n == acc,
           f"n={comp.n} s={comp.s} histories={len(T_c)}")

print()
print("== 5. The family S(k): sizes and survival against the closed formulas ==")


def test_family(name, scheme, delta, cells, ks):
    cache = {}
    for k in ks:
        t0 = time.time()
        st = family(scheme, k, cache)
        c = check(st)
        e = min(c["eps_plus"], c["eps_minus"])
        s_pred = multinomial(k)
        n_pred = s_pred
        e_pred = Fr(1)
        for ki, ci, di in zip(k, cells, delta):
            n_pred *= ci ** ki
            e_pred *= di ** ki
        ok = (st.n == n_pred and st.s == s_pred and e >= e_pred and c["ok_distinct"] and c["total"] == 1)
        report(f"{name} k={k}", ok,
               f"n={st.n} s={st.s} eps={e} bound={e_pred} {'(tight)' if e == e_pred else ''} "
               f"support={st.support_size()} histories={c['histories']} {time.time() - t0:.1f}s")


b = scheme_binomial()
test_family("binomial scheme", b, [Fr(1, 2), Fr(1)], [1, 2],
            [(1, 1), (2, 1), (1, 2), (3, 1), (2, 2), (1, 3), (3, 2)])
rho = Fr(5, 9)
for J in (1, 2):
    sc = scheme_new(rho, J)
    dl, cl = scheme_new_classes(rho, J)
    r = J + 2
    ks = [k for k in itertools.product(range(4), repeat=r) if 1 <= sum(k) <= 3]
    ks.sort(key=lambda k: (sum(k), k))
    test_family(f"Sigma(5/9,{J})", sc, dl, cl, ks)
sc = scheme_new(rho, 1)
dl, cl = scheme_new_classes(rho, 1)
test_family("Sigma(5/9,1)", sc, dl, cl, [(2, 1, 1), (0, 2, 2), (2, 0, 2), (3, 0, 1), (3, 1, 0)])
sc = scheme_new(Fr(3, 5), 3)
dl, cl = scheme_new_classes(Fr(3, 5), 3)
test_family("Sigma(3/5,3)", sc, dl, cl, [(1, 1, 0, 0, 1), (1, 0, 1, 0, 1), (0, 1, 1, 0, 1)])

print()
print("== 6. Tensor powers (composition with one inner strategy in every block) ==")
for name, B in [("the binomial scheme", scheme_binomial()),
                ("Sigma(5/9,1)", scheme_new(Fr(5, 9), 1)),
                ("Sigma(5/9,2)", scheme_new(Fr(5, 9), 2)),
                ("Lemma 7.1 (d=3,k=2)", binomial_paper(3, 2))]:
    e1 = eps(B)
    used = len({x for q in B.dist for x in q})
    B2 = compose(B, [B] * B.s)
    e2 = eps(B2)
    report(f"square of {name}", B2.s == B.s ** 2 and B2.n == used * B.n and e2 == e1 * e1,
           f"n={B2.n} s={B2.s} eps={e2} = ({e1})^2")

print()
print("ALL CHECKS PASSED" if ALL_OK else "SOME CHECK FAILED")
```
