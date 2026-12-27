# Proof: an oblivious calibration lower bound with exponent above 0.54389

## 0. Result

**Theorem A.** For the scheme Σ(ρ, J) of Section 4 with ρ = 5/9 and J = 48, every member S(k) of the family of Section 5 is a valid no-reuse oblivious Player-P strategy in the sense of Definition 6.1 of arXiv 2406.13668 v4, and along the explicit sequence k^(d) of Theorem 5 the exponents log(ε s n)/log(s n²) satisfy

    lim inf  ≥  α* = 0.5441524865968...  >  0.5438957625...  (the binomial family of Lemma 7.1).

**Theorem B.** For every T ≥ 1 there is an oblivious adversary that forces every forecaster to expected l1 calibration error at least c · T^0.5441, with a constant c > 0 that does not depend on T.

The same argument gives Ω(T^α) for every α < α*. Letting J → ∞ at ρ = 5/9 the bound α* tends to 0.5441533839. The headline bar 0.545 is **not** reached.

What is proved by hand: Lemmas 1 to 3, Theorems 4 to 6. What is computed: the root of one explicit equation (Section 6), the sizes of two explicit members (Section 7), and brute-force checks of every finite statement on small cases (Section 9). The reduction from strategies to calibration is Theorem 6.1 of the paper, used as stated.

## 1. The sign-preservation game

We use Definition 6.1, Theorem 6.1 and Lemma 7.1 of [arXiv 2406.13668v4](https://arxiv.org/abs/2406.13668v4). A strategy is a distribution on sequences of s distinct cells from [n]. After each possible prefix, the chance that all remaining cells are above the current cell must be at least ε. The same bound applies to all remaining cells being below it. The cited reduction gives an oblivious lower bound of order min(ε sqrt(T s), ε T / n) for expected calibration error. The comparison strategy has s = C(d,k), n = s 2^(d-k) and ε = 2^-k for d ≥ k.

- The paper states the two survival conditions for every round i in [s], including i = s, where both events are vacuous and have probability 1.
- The conditioning in the paper's display carries an extra "s ≥ i", a leftover of a variable-length version; with fixed s it is empty.
- The constant in Theorem 6.1 is absolute. This is not stated in the theorem, but it is how the paper uses it (Lemma 7.1 is applied with d → ∞), and it is what the proof gives: the appendix lemma `lem:lb-main` yields Ω(ε Δ v T) with v = 3/16 and Δ = min(1/(8n), sqrt(s/(2T))) for T ≥ s, and a separate argument gives error at least 1/2 for T < s.

**Exponent of one strategy.** Taking T = s n^2 in Theorem 6.1 gives error Ω(ε s n) = Ω(T^a) with

    a(n, s, ε) = log(ε s n) / log(s n^2).

## 2. Notation

A *strategy* is a probability distribution μ on sequences q = (k_1, ..., k_s) of distinct cells of {1, ..., n}. For a round i and a positive-probability history h = (k_1, ..., k_i) write

    π+(h) = Pr[ k_j > k_i for all j > i | h ],     π-(h) = Pr[ k_j < k_i for all j > i | h ].

A strategy has *per-round guarantees* δ_1, ..., δ_s if π+(h) ≥ δ_i and π-(h) ≥ δ_i for every round i and every history h of length i. It then satisfies Definition 6.1 with ε = min_i δ_i. Only the order of the cells matters, so cells may be given as distinct real coordinates and numbered from left to right afterwards. C_i denotes the set of cells played with positive probability in round i.

## 3. Three lemmas

**Lemma 1 (deleting rounds).** Let μ have per-round guarantees δ_1..δ_s, let I be a non-empty subset of [s], and let μ_I be the law of (k_i)_{i in I}. Then μ_I is a strategy in which the round coming from i in I has guarantee δ_i, and plays the same set of cells C_i.

*Proof.* Fix i in I and a history h' of μ_I ending at round i. The event A' = {k_j > k_i for all j in I, j > i} contains A = {k_j > k_i for all j > i}. The history h' is a function of the full history (k_1, ..., k_i), so by the tower law Pr[A | h'] is an average of the numbers Pr[A | k_1..k_i] over full histories compatible with h', each at least δ_i. Hence Pr[A' | h'] ≥ Pr[A | h'] ≥ δ_i. The same holds for "<". Distinctness and the law of k_i are inherited. ∎

**Lemma 2 (composition).** Let O be a strategy with r rounds on cells {1..N}, and for each round i let I_i be a strategy with s_i ≥ 1 rounds on n_i cells. Give each outer cell c that O can play a *block* of b_c consecutive cells, the blocks laid out in increasing order of c, with b_c ≥ n_i whenever c is in C_i. The composite strategy draws (c_1..c_r) from O and, independently, one sequence q^(i) from each I_i; in outer round i it plays, inside the block of c_i, the cells with offsets q^(i)_1, ..., q^(i)_{s_i}. Then:

(a) the composite is a strategy with Σ_i s_i rounds on Σ_c b_c cells;

(b) for the composite round that is inner round j of outer round i, and every composite history g ending there,

    π+(g) = π+_O(c_1..c_i) · π+_{I_i}(q^(i)_1..q^(i)_j),      π-(g) = π-_O(c_1..c_i) · π-_{I_i}(q^(i)_1..q^(i)_j).

*Proof.* (a) Blocks are disjoint, O plays distinct cells and each I_i plays distinct cells, so all composite cells are distinct. (b) A composite cell determines its block and its offset, so g determines, and is determined by, (c_1, ..., c_i; q^(1), ..., q^(i-1); q^(i)_1..q^(i)_j). The later composite cells are the later cells of block c_i and all cells of the blocks c_{i'} with i' > i. Blocks are intervals ordered like their outer cells, and each later block is non-empty, so

    {all later composite cells are larger} = {q^(i)_{j'} > q^(i)_j for all j' > j} ∩ {c_{i'} > c_i for all i' > i}.

The first event depends on q^(i) only and the second on (c_1..c_r) only. Since (c_1..c_r), q^(1), ..., q^(r) are independent and the conditioning event is a product of events in these coordinates, the conditional probability is the product of π+_{I_i} and π+_O. The same argument works for "smaller". ∎

**Corollary (tensor powers).** If B is a strategy with n cells, s rounds and preservation probability at least ε, then for every m ≥ 1 there is a strategy with n^m cells, s^m rounds and preservation probability at least ε^m. (Apply Lemma 2 with O = B, every I_i equal to the (m-1)-st power and every b_c = n^(m-1); by (b) every survival probability is a product of one from B and one from the (m-1)-st power. If B never plays some cell, the composite uses fewer than n^m cells, and unused cells can be added at the right end without changing any order relation.) All powers have the same value of log(ε s n)/log(s n²).

## 4. The scheme Σ(ρ, J)

Fix a rational ρ with 1/2 ≤ ρ < 1 and an integer J ≥ 1. Put u = ρ(1-ρ).

**Randomness.** Signs d_0, d_1, ..., d_{J-1}, H in {+1, -1}. The sign d_0 is uniform. Given d_0, the signs d_1, ..., d_{J-1}, H are independent with

    Pr[d_j = -d_0] = ρ   (1 ≤ j ≤ J-1),        Pr[H = d_0] = ρ.

**Play.** The scheme has J+2 rounds and plays the coordinates

    x_1 = 0                                          (round 1, the centre),
    x_{j+2} = d_0 + Σ_{i=1..j} d_i 2^-i   (0 ≤ j ≤ J-1)   (rounds 2..J+1, a binary-search path on side d_0),
    x_{J+2} = 2H                                     (round J+2, the far end on side H).

In words: play the centre; walk a J-step binary-search path on one side of it; finish at the far left or far right end. The far end tends to be on the path's side (probability ρ), and to compensate, every later path step leans away from that side (probability ρ).

**Lemma 3.** Σ(ρ, J) is a strategy with J+2 rounds on 2^(J+1)+1 cells. Its sets C_i are pairwise disjoint with sizes

    |C_1| = 1,   |C_{j+2}| = 2^(j+1) (0 ≤ j ≤ J-1),   |C_{J+2}| = 2,

and it has per-round guarantees

    δ_1 = ρ/2,   δ_{j+2} = ρ(1-ρ) (0 ≤ j ≤ J-2),   δ_{J+1} = 1-ρ,   δ_{J+2} = 1.

*Proof.* Three facts about the coordinates.

(i) For 0 ≤ j < j' ≤ J-1: x_{j'+2} - x_{j+2} = d_{j+1} 2^-(j+1) + Σ_{i=j+2..j'} d_i 2^-i, and the last sum is smaller than 2^-(j+1) in absolute value. So every later path cell lies on side d_{j+1} of x_{j+2}.

(ii) |Σ_{i=1..j} d_i 2^-i| < 1, so every path cell lies on side d_0 of the centre, and |x_{j+2}| < 2, so the far end lies on side H of every earlier cell.

(iii) x_{j+2} = m / 2^j with m odd. Two different sign vectors (d_0..d_j) give different values (at the first index i where they differ the difference is 2·2^-i, and the rest is smaller). So the history at round j+2 reveals exactly (d_0, ..., d_j), the sets C_i are pairwise disjoint (different powers of 2 in the denominator, never 0, never ±2), |C_{j+2}| = 2^(j+1), and there are 1 + (2 + 4 + ... + 2^J) + 2 = 2^(J+1)+1 cells.

Round 1. By (ii), all later cells are larger than 0 exactly when d_0 = +1 and H = +1, which has probability (1/2)·ρ. Symmetrically, all later cells are smaller exactly when d_0 = -1 and H = -1, also with probability (1/2)·ρ.

Round j+2 with 0 ≤ j ≤ J-2. The history is (d_0..d_j). By (i) and (ii), all later cells are larger than x_{j+2} exactly when d_{j+1} = +1 and H = +1. Given the history these two signs are independent, with probabilities (1-ρ, ρ) if d_0 = +1 and (ρ, 1-ρ) if d_0 = -1. Either way the product is ρ(1-ρ). All later cells are smaller exactly when d_{j+1} = -1 and H = -1, again with probability ρ(1-ρ).

Round J+1. Only the far end is later; it is larger with probability ρ or 1-ρ, and smaller with the complementary probability. Both are at least 1-ρ.

Round J+2. Nothing is later. ∎

The binomial family of the paper is the same construction for the *binomial scheme*: two rounds on three cells, the middle cell and then a fair far end, with (δ_1, δ_2) = (1/2, 1) and (|C_1|, |C_2|) = (1, 2).

## 5. The family S(k)

Let a scheme have r rounds, pairwise disjoint cell sets of sizes c_1..c_r and per-round guarantees δ_1..δ_r. For k = (k_1..k_r) in N^r define S(k) recursively:

- S(0, ..., 0) is the strategy with one round on one cell.
- Otherwise let I = {i : k_i ≥ 1}. Restrict the scheme to the rounds in I (Lemma 1), and compose (Lemma 2) with the inner strategy S(k - e_i) in round i, the block of each cell of C_i having exactly n(S(k - e_i)) cells.

Write M(k) = (k_1+...+k_r)! / (k_1! ··· k_r!) and δ^k = Π δ_i^{k_i}, c^k = Π c_i^{k_i}.

**Theorem 4.** For every k, S(k) is a no-reuse oblivious strategy in the sense of Definition 6.1 with

    s(k) = M(k),      n(k) = M(k) · c^k,      ε(k) ≥ δ^k.

*Proof.* Induction on k_1+...+k_r. For k = 0 all three statements hold (the survival conditions are vacuous). Otherwise, by Lemma 1 the restricted scheme has guarantee δ_i and c_i cells in the round coming from i, and by induction S(k - e_i) has M(k-e_i) rounds, M(k-e_i) c^(k-e_i) cells and preservation probability at least δ^(k-e_i). By Lemma 2(a),

    s(k) = Σ_{i in I} M(k-e_i) = M(k),
    n(k) = Σ_{i in I} c_i · M(k-e_i) c^(k-e_i) = c^k Σ_{i in I} M(k-e_i) = c^k M(k),

using the Pascal rule for multinomial coefficients. By Lemma 2(b) every history of S(k) inside outer round i has both survival probabilities at least δ_i · δ^(k-e_i) = δ^k. ∎

For the binomial scheme, S(k, d-k) has s = C(d,k), n = C(d,k) 2^(d-k), ε ≥ 2^-k: the parameters of Lemma 7.1.

## 6. The limit exponent

For a scheme as in Section 5 define the *pressure*

    F(γ) = Σ_i δ_i^(3γ+2) · c_i^(-γ),          and          α(γ) = (2γ+1)/(3γ+2).

**Theorem 5.** Suppose F(γ) ≥ 1 for some γ > 0, and the scheme has at least two rounds. Put f_i = δ_i^(3γ+2) c_i^(-γ) / F(γ) and k^(d) = (⌊d f_1⌋, ..., ⌊d f_r⌋). Then

    lim inf_{d→∞} a(S(k^(d))) ≥ α(γ).

*Proof.* Let h = -Σ f_i ln f_i, L_c = Σ f_i ln c_i, L_δ = Σ f_i ln δ_i. For any k with k_1+...+k_r = N and p = k/N, the multinomial distribution with parameters (N, p) gives probability M(k) Π p_i^{k_i} ≤ 1 to the point k, and this is its largest point probability among at most (N+1)^r points, so

    (N+1)^-r ≤ M(k) e^{-N·entropy(p)} ≤ 1.

Since k^(d)/d → f, this gives (1/d) ln M(k^(d)) → h, and clearly (1/d) ln c^{k^(d)} → L_c and (1/d) ln δ^{k^(d)} → L_δ. With Theorem 4 (ε ≥ δ^k):

    lim inf a(S(k^(d))) ≥ (2h + L_c + L_δ) / (3h + 2 L_c).

The denominator is positive because h > 0. Now Σ f_i ln(δ_i^(3γ+2) c_i^(-γ)) = Σ f_i ln(f_i F) = -h + ln F ≥ -h, that is

    h + (3γ+2) L_δ - γ L_c ≥ 0.                                   (*)

Finally (3γ+2)(2h + L_c + L_δ) - (2γ+1)(3h + 2L_c) = h - γ L_c + (3γ+2) L_δ, which is non-negative by (*). Dividing by (3γ+2)(3h + 2L_c) > 0 gives the claim. ∎

**Control.** For the binomial scheme F(γ) = 2^-(3γ+2) + 2^-γ, with root γ_0 = 0.2383613766318 and α(γ_0) = 0.5438957625672. The weights are f = (0.15229, 0.84771), the paper's "k about 0.15229 d".

**The new scheme.** By Lemma 3,

    F_{ρ,J}(γ) = (ρ/2)^(3γ+2) + u^(3γ+2) Σ_{j=1..J-1} 2^(-jγ) + (1-ρ)^(3γ+2) 2^(-Jγ) + 2^(-γ),      u = ρ(1-ρ).

For ρ = 5/9, J = 48 and γ_1 = 1201/5000:

    F(γ_1) = 1.000102597707... > 1,      α(γ_1) = 7402/13603 = 0.5441446739...

The four parts of F(γ_1) are 0.030657 (centre), 0.122781 (path rounds 2..J), 0.000037 (last path round) and 0.846628 (far end). The exact root is γ* = 0.2402578301369..., with α(γ*) = 0.5441524865968....

So by Theorem 5, applied at γ = γ* where F = 1, the members S(k^(d)) built from Σ(5/9, 48) have exponents with lim inf at least 0.54415248. With Theorem 4 this proves Theorem A. (The rational certificate γ_1 alone already gives 0.5441446.)

| ρ | J | root γ* | α(γ*) |
|---|---|---|---|
| 1/2 | any | 0.2383613766 | 0.5438957626 |
| 5/9 | 16 | 0.2388282032 | 0.5439590569 |
| 5/9 | 24 | 0.2398978714 | 0.5441038414 |
| 5/9 | 32 | 0.2401686973 | 0.5441404447 |
| 5/9 | 48 | 0.2402578301 | 0.5441524866 |
| 5/9 | 96 | 0.2402644705 | 0.5441533836 |
| 11/20 | 96 | 0.2402465607 | 0.5441509642 |
| 14/25 | 96 | 0.2402521749 | 0.5441517226 |
| 3/5 | 96 | 0.2391145649 | 0.5439978508 |

At ρ = 1/2 the scheme is a composition of binomial schemes and the exponent is unchanged. The path has to be long: at ρ = 5/9 the exponent first exceeds the binomial value at J = 15, and J = 8 gives only 0.5433.

**Why it gains.** Write ρ = 1/2 + η. Compared with ρ = 1/2, the centre's guarantee ρ/2 rises by the factor 1 + 2η, a first-order gain, while every path round's guarantee ρ(1-ρ) falls by the factor 1 - 4η², a second-order loss. In the binomial family each sign pays the minimum of its two survival factors at every step; here a step is allowed to favour one sign (the far end agrees with the first path step with probability ρ), and the next step repays the other sign (later path steps lean the other way with probability ρ), so the pair costs ρ(1-ρ) instead of (1-ρ)·(1/2).

## 7. Two explicit members

`exponent.py` prints, for ρ = 5/9 and J = 48, the vector k = k^(d) of Theorem 5 at γ = γ*, and the exact integers n(k) = M(k) c^k, s(k) = M(k) and the exact rational δ^k. From bit lengths alone (no floating point): for a positive integer N with bit length b, b-1 ≤ log2 N < b, so

    a(S(k)) ≥ ( (b(s)-1) + (b(n)-1) - (b(den δ^k) - b(num δ^k) + 1) ) / ( b(s) + 2 b(n) ).

| d | rounds of the scheme used | log2 n | log2 s | log2 (1/ε) | certified lower bound on a |
|---|---|---|---|---|---|
| 10^5 | 49 | 285843.08 | 121861.08 | 30381.28 | 17151/31525 = 0.544044 |
| 10^6 | 50 | 2868347.33 | 1222905.33 | 304271.47 | 3786979/6959602 = 0.544137 |

Call the second one B. It is a single explicit strategy with a(B) ≥ 0.544137 > 0.5441 > 0.54389.

## 8. From strategies to calibration

**Theorem 6.** Let B be a no-reuse oblivious strategy with parameters (n, s, ε), with ε s n > 1, and a = a(n, s, ε) > 0. Then for every T ≥ 1 there is an oblivious adversary forcing every forecaster to expected l1 calibration error at least c_B · T^a, where c_B > 0 depends only on B.

*Proof.* Let c_0 be the absolute constant of Theorem 6.1 and Q = s n². For T ≥ Q let m ≥ 1 be the integer with Q^m ≤ T < Q^(m+1). By the Corollary of Section 3 there is a strategy with parameters (n^m, s^m, ε^m), and Theorem 6.1 gives an oblivious adversary with expected error at least

    c_0 · min( ε^m sqrt(T s^m), ε^m T / n^m ) ≥ c_0 · (ε s n)^m = c_0 · Q^(a m) ≥ c_0 · (T/Q)^a,

using T ≥ s^m n^(2m) in both terms. For T < Q, independent fair bits force expected error at least 1/2 ≥ (1/2) (T/Q)^a (this is the first paragraph of the paper's proof of Theorem 6.1). Take c_B = min(c_0, 1/2) Q^-a. ∎

**Proof of Theorem B.** Apply Theorem 6 to the strategy B of Section 7, for which a ≥ 0.544137, and note T^a ≥ T^0.5441 for T ≥ 1. More generally, by Theorem 5 for every α < α* some S(k^(d)) has exponent above α, and Theorem 6 gives Ω(T^α). ∎

## 9. What the computer checked

All checks use exact fractions and enumerate every positive-probability history. Programs and outputs are on the pages listed in `claims.md`.

- `verify_family.py`, 123 checks, all pass:
  - Lemma 7.1's strategy built literally from the paper's proof, for nine pairs (d, k): n, s and ε as stated.
  - Lemma 3 for ρ in {1/2, 5/9, 3/5, 2/3} with J = 1..7, for ρ = 5/9 with J = 8..11 and for ρ = 7/12 with J = 10 (33 schemes, up to 4097 cells and 8191 histories): per-round minimum survival exactly (ρ/2, u, ..., u, 1-ρ, 1), cell counts, disjointness.
  - Lemma 1 on all round subsets of three schemes.
  - Lemma 2(b) as an equality on every history of six random compositions.
  - Theorem 4 on 68 members of the family (7 for the binomial scheme, 58 for Σ(5/9, 1) and Σ(5/9, 2), 3 for Σ(3/5, 3)): sizes equal to the formulas and ε ≥ δ^k, with equality in 24 of them, including every tested member that uses all rounds of its scheme.
  - The tensor-power corollary on four squares.
- `exponent.py`: the control value 0.5438957626 (from the pressure root and, separately, from the paper's entropy formula maximised over λ), the table of Section 6, F(γ_1) to 60 digits and again in interval arithmetic (the enclosure lies above 1), the limit ratio of Theorem 5 evaluated directly at the weights f (it equals α(γ*) to 25 digits), and the members of Section 7.

## 10. Limits of this result

- The improvement is small: 0.54389576 to 0.54415249, a gain of 2.6 · 10^-4 in the exponent.
- The headline bar 0.545 is not reached, and I have no proof that it can be reached inside Definition 6.1. Variants I computed but did not prove: correlating longer runs of consecutive centre steps (0.544183), and, instead of repaying at once, re-tilting the next correlated pair by the current imbalance up to a depth D (0.544296 at D = 2, 0.544403 at D = 10). A discretised dynamic-programming relaxation of the whole "correlate, then repay" mechanism gave an optimistic ceiling of about 0.5448 on a coarse grid and about 0.5450 on a finer one (it rises with resolution, and it is not a rigorous bound in either direction), and the same kind of relaxation restricted to the shape used here (a centre, one path, one far end) returned the proved scheme. These numbers are floating-point computations, not theorems.
- Whether the binomial family or this one is optimal among all strategies of Definition 6.1 is unknown. See `frontier-certificates.md` for intervals enclosing small-size optima.
