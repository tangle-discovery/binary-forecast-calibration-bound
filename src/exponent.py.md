# src/exponent.py

Pressure roots, exponents, and the explicit certified members.

Needs Python 3 with numpy, scipy and mpmath; `spg.py` must sit in the same directory.

```python
"""Exponents of scheme families, and certified finite members.

A scheme with per-round guarantees delta_i and cell counts c_i gives the family
S(k) with  s = M(k),  n = M(k) * prod c_i^k_i,  eps >= prod delta_i^k_i
(M(k) the multinomial coefficient).  Its pressure is
    F(g) = sum_i delta_i^(3g+2) * c_i^(-g),
and whenever F(g) >= 1 the family has limit exponent at least (2g+1)/(3g+2).

Run:  python3 exponent.py
"""
from fractions import Fraction as Fr
from math import comb
import mpmath as mp

mp.mp.dps = 60


def alpha(g):
    return (2 * g + 1) / (3 * g + 2)


def classes_binomial():
    return [Fr(1, 2), Fr(1)], [1, 2]


def classes_new(rho, J):
    rho = Fr(rho)
    u = rho * (1 - rho)
    delta = [rho / 2] + [u] * (J - 1) + [1 - rho] + [Fr(1)]
    cells = [1] + [2 ** (j + 1) for j in range(J)] + [2]
    return delta, cells


def pressure(delta, cells, g):
    g = mp.mpf(g)
    th = 3 * g + 2
    return mp.fsum((mp.mpf(d.numerator) / mp.mpf(d.denominator)) ** th * mp.mpf(c) ** (-g)
                   for d, c in zip(delta, cells))


def root(delta, cells):
    f = lambda g: pressure(delta, cells, g) - 1
    return mp.findroot(f, (mp.mpf("0.2"), mp.mpf("0.3")), solver="anderson", tol=1e-45)


def member(delta, cells, k):
    """Exact (n, s, eps) of S(k) from the closed formulas."""
    tot, M = 0, 1
    for ki in k:
        tot += ki
        M *= comb(tot, ki)
    n = M
    e = Fr(1)
    for ki, d, c in zip(k, delta, cells):
        n *= c ** ki
        e *= d ** ki
    return n, M, e


def ratio(n, s, e):
    """log(eps*s*n) / log(s*n^2) to 60 digits from exact integers."""
    num = mp.log(mp.mpf(e.numerator)) - mp.log(mp.mpf(e.denominator)) + mp.log(mp.mpf(s)) + mp.log(mp.mpf(n))
    den = mp.log(mp.mpf(s)) + 2 * mp.log(mp.mpf(n))
    return num / den


def gibbs(delta, cells, g):
    g = mp.mpf(g)
    th = 3 * g + 2
    w = [(mp.mpf(d.numerator) / d.denominator) ** th * mp.mpf(c) ** (-g) for d, c in zip(delta, cells)]
    F = mp.fsum(w)
    return [x / F for x in w], F


if __name__ == "__main__":
    print("== control: binomial family of Lemma 7.1 ==")
    d, c = classes_binomial()
    g = root(d, c)
    print("pressure root gamma =", mp.nstr(g, 20))
    print("exponent (2g+1)/(3g+2) =", mp.nstr(alpha(g), 20))
    lam = mp.mpf(2) ** (-(3 * g + 2))
    print("optimal zero frequency lambda = 2^-(3g+2) =", mp.nstr(lam, 12), "(paper: k about 0.15229 d)")
    # direct check with the paper's parametrisation: exponent (2h+1-2l)/(3h+2-2l)
    h = lambda l: -(l * mp.log(l, 2) + (1 - l) * mp.log(1 - l, 2))
    best = mp.findroot(lambda l: mp.diff(lambda t: (2 * h(t) + 1 - 2 * t) / (3 * h(t) + 2 - 2 * t), l), mp.mpf("0.15"))
    print("paper formula max over lambda: lambda =", mp.nstr(best, 12), " exponent =",
          mp.nstr((2 * h(best) + 1 - 2 * best) / (3 * h(best) + 2 - 2 * best), 20))

    print()
    print("== new family: scheme Sigma(rho, J) ==")
    print("rho      J    gamma*                exponent")
    for rho in (Fr(1, 2), Fr(11, 20), Fr(5, 9), Fr(14, 25), Fr(3, 5)):
        for J in (8, 16, 24, 32, 48, 64, 96):
            d, c = classes_new(rho, J)
            g = root(d, c)
            print(f"{str(rho):7s} {J:3d}  {mp.nstr(g, 18):20s}  {mp.nstr(alpha(g), 18)}")

    print()
    print("== certificate for rho = 5/9, J = 48 ==")
    rho, J = Fr(5, 9), 48
    d, c = classes_new(rho, J)
    g1 = Fr(2402, 10000)
    F1 = pressure(d, c, mp.mpf(g1.numerator) / g1.denominator)
    print("gamma_1 =", g1, " F(gamma_1) =", mp.nstr(F1, 30), " (must exceed 1)")
    # the same sum in interval arithmetic: a rigorous enclosure of F(gamma_1)
    iv = mp.iv
    iv.dps = 40
    gi = iv.mpf(g1.numerator) / iv.mpf(g1.denominator)
    thi = 3 * gi + 2
    Fi = iv.mpf(0)
    for x, cc in zip(d, c):
        Fi += iv.exp(thi * iv.log(iv.mpf(x.numerator) / iv.mpf(x.denominator)) - gi * iv.log(iv.mpf(cc)))
    print("interval enclosure of F(gamma_1): [", mp.nstr(mp.mpf(Fi.a), 25), ",", mp.nstr(mp.mpf(Fi.b), 25), "]  lower end > 1:", Fi.a > 1)
    a1 = Fr(2 * g1 + 1, 3 * g1 + 2)
    print("alpha(gamma_1) = (2g+1)/(3g+2) =", a1, "=", float(a1))
    g = root(d, c)
    print("exact root gamma* =", mp.nstr(g, 25), " exponent =", mp.nstr(alpha(g), 25))

    # Theorem 5 checked numerically: the limit ratio (2h + Lc + Ld)/(3h + 2Lc) at the weights f of gamma*
    f_, F_ = gibbs(d, c, g)
    h_ = -mp.fsum(x * mp.log(x) for x in f_)
    Lc_ = mp.fsum(x * mp.log(cc) for x, cc in zip(f_, c))
    Ld_ = mp.fsum(x * mp.log(mp.mpf(dl.numerator) / dl.denominator) for x, dl in zip(f_, d))
    print("direct limit ratio (2h+Lc+Ld)/(3h+2Lc) at the weights of gamma* =", mp.nstr((2 * h_ + Lc_ + Ld_) / (3 * h_ + 2 * Lc_), 25),
          " (F(gamma*) =", mp.nstr(F_, 12), ")")
    th1 = 3 * mp.mpf(g1.numerator) / g1.denominator + 2
    gg = mp.mpf(g1.numerator) / g1.denominator
    parts = [(mp.mpf(x.numerator) / x.denominator) ** th1 * mp.mpf(cc) ** (-gg) for x, cc in zip(d, c)]
    print("parts of F(gamma_1): centre =", mp.nstr(parts[0], 8), " path rounds 2..J =", mp.nstr(mp.fsum(parts[1:J]), 8),
          " last path round =", mp.nstr(parts[J], 8), " far end =", mp.nstr(parts[J + 1], 8))
    print("smallest J with exponent above the binomial 0.5438957625672 at rho = 5/9:", end=" ")
    for JJ in range(2, 40):
        dd_, cc_ = classes_new(rho, JJ)
        if alpha(root(dd_, cc_)) > mp.mpf("0.5438957625672194"):
            print(JJ)
            break

    print()
    print("== explicit finite members (exact integers), rho = 5/9, J = 48 ==")
    f, F = gibbs(d, c, g)

    def bl(N):
        return N.bit_length()

    for dd in (10 ** 3, 10 ** 4, 10 ** 5, 10 ** 6):
        k = [int(mp.floor(dd * x)) for x in f]
        n, s, e = member(d, c, k)
        r = ratio(n, s, e)
        # float-free certificate: for a positive integer N, bl(N)-1 <= log2 N < bl(N)
        low = Fr((bl(s) - 1) + (bl(n) - 1) - (bl(e.denominator) - bl(e.numerator) + 1), bl(s) + 2 * bl(n))
        print(f"d = {dd}: k = {k}")
        print(f"   |k| = {sum(k)}, rounds of the scheme used = {sum(1 for x in k if x)}")
        print(f"   bit lengths: n {bl(n)}, s {bl(s)}, num(eps) {bl(e.numerator)}, den(eps) {bl(e.denominator)}")
        print(f"   log2 n = {mp.nstr(mp.log(n, 2), 14)}, log2 s = {mp.nstr(mp.log(s, 2), 14)}, "
              f"log2 1/eps = {mp.nstr(-(mp.log(mp.mpf(e.numerator), 2) - mp.log(mp.mpf(e.denominator), 2)), 14)}")
        print(f"   ratio log(eps s n)/log(s n^2) = {mp.nstr(r, 12)} (60-digit logs)")
        print(f"   certified from bit lengths: ratio >= {low.numerator}/{low.denominator} = {float(low):.9f}; "
              f"above 54389/100000: {low > Fr(54389, 100000)}; above 5441/10000: {low > Fr(5441, 10000)}")
```
