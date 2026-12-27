VERDICT: PROVED

Bound reached: for every T there is an oblivious adversary that forces expected l1 calibration error at least c · T^0.5441 on every forecaster. The exponent 0.5441 is strictly above the previous 0.54389 (arXiv 2406.13668 v4). The headline bar 0.545 is not reached.

## What is proved

- A new explicit family of no-reuse oblivious Player-P strategies for the sign-preservation game, satisfying Definition 6.1 of the paper on every history (`proof.md`, Lemma 3 and Theorem 4).
- Its limit exponent lim log(ε s n)/log(s n²) is at least 0.5441524866 for the parameters ρ = 5/9, J = 48, and tends to 0.5441533839 as J grows. The binomial family of Lemma 7.1 has 0.5438957626, which the same programs reproduce (`proof.md`, Theorem 5 and Section 6).
- One explicit member B of the family has log(ε s n)/log(s n²) ≥ 3786979/6959602 = 0.544137, certified with exact integers (`proof.md`, Section 7). Its tensor powers and Theorem 6.1 of the paper give the bound above for all T (`proof.md`, Theorem 6).

## The family in one paragraph

Each member is built by nesting one small "scheme". The scheme plays a centre cell, then a binary-search path of J cells on one side of it, then the far left or far right end. The side of the far end agrees with the side of the path with probability ρ = 5/9 instead of 1/2, and every later step of the path leans the other way with probability ρ. The centre then keeps either sign with probability ρ/2 = 5/18 instead of 1/4, and each path cell keeps either sign with probability ρ(1-ρ) = 20/81 instead of 1/4: a first-order gain paid for by a second-order loss.

## How it was checked

- Both survival conditions on every history, with exact fractions, for 33 instances of the scheme and 68 members of the family; sizes against the closed formulas; the paper's own Lemma 7.1 strategy as a control (123 checks, all pass).
- The inequality F(γ) > 1 that gives the exponent, in 60-digit and in interval arithmetic.
- Prior art: two passes over arXiv and citing-paper lists on 2026-12-14 found no paper that improves the exponent 0.54389.

## What is not claimed

- No exponent at or above 0.545. Unproved variants of the same idea compute to 0.5443 to 0.5444, and an optimistic relaxation of the mechanism gives a ceiling of about 0.545.
- No optimality statement. The small-size frontier (`frontier-certificates.md`) is computed with exact certificates for 38 pairs (n, s); it shows the binomial family is not optimal at (6, 3), (8, 4) and (10, 5).
- No independent referee reviewed this proof.

See `proof.md` and `frontier-certificates.md`.

ANSWER: SETTLED
