# The base scheme Σ(5/9, J), printed in full for J = 1, 2, 3

The scheme of `proof.md` Section 4 was designed by hand, not found by search. It is printed here for small J so that its law can be checked line by line; `spg.scheme_new(rho, J)` generates it for any J. Cells are numbered from left to right. Each line is the sequence of cells played, then its exact probability. Below each table: the minimum over histories of the two survival probabilities in each round (exact), and the number of distinct cells per round.

## Σ(5/9, 1): 5 cells, 3 rounds, 4 sequences

```
3 2 1 : 5/18
3 2 5 : 2/9
3 4 1 : 2/9
3 4 5 : 5/18
```

Per-round minimum survival (plus, minus): (5/18, 5/18), (4/9, 4/9), (1, 1)

Claimed guarantees of Lemma 3: 5/18, 4/9, 1

Cells per round: [1, 2, 2] (Lemma 3: [1, 2, 2])

## Σ(5/9, 2): 9 cells, 4 rounds, 8 sequences

```
5 3 2 1 : 10/81
5 3 2 9 : 8/81
5 3 4 1 : 25/162
5 3 4 9 : 10/81
5 7 6 1 : 10/81
5 7 6 9 : 25/162
5 7 8 1 : 8/81
5 7 8 9 : 10/81
```

Per-round minimum survival (plus, minus): (5/18, 5/18), (20/81, 20/81), (4/9, 4/9), (1, 1)

Claimed guarantees of Lemma 3: 5/18, 20/81, 4/9, 1

Cells per round: [1, 2, 4, 2] (Lemma 3: [1, 2, 4, 2])

## Σ(5/9, 3): 17 cells, 5 rounds, 16 sequences

```
9 5 3 2 1 : 40/729
9 5 3 2 17 : 32/729
9 5 3 4 1 : 50/729
9 5 3 4 17 : 40/729
9 5 7 6 1 : 50/729
9 5 7 6 17 : 40/729
9 5 7 8 1 : 125/1458
9 5 7 8 17 : 50/729
9 13 11 10 1 : 50/729
9 13 11 10 17 : 125/1458
9 13 11 12 1 : 40/729
9 13 11 12 17 : 50/729
9 13 15 14 1 : 40/729
9 13 15 14 17 : 50/729
9 13 15 16 1 : 32/729
9 13 15 16 17 : 40/729
```

Per-round minimum survival (plus, minus): (5/18, 5/18), (20/81, 20/81), (20/81, 20/81), (4/9, 4/9), (1, 1)

Claimed guarantees of Lemma 3: 5/18, 20/81, 20/81, 4/9, 1

Cells per round: [1, 2, 4, 8, 2] (Lemma 3: [1, 2, 4, 8, 2])
