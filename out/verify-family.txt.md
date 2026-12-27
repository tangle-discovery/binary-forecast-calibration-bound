# out/verify-family.txt

Exact output of `python3 verify_family.py`.

```
== 1. Control: the strategy of Lemma 7.1, built literally from its proof ==
PASS Lemma 7.1 (d=1,k=0) | n=2 s=1 eps=1 histories=2
PASS Lemma 7.1 (d=2,k=1) | n=4 s=2 eps=1/2 histories=6
PASS Lemma 7.1 (d=3,k=1) | n=12 s=3 eps=1/2 histories=52
PASS Lemma 7.1 (d=3,k=2) | n=6 s=3 eps=1/4 histories=14
PASS Lemma 7.1 (d=4,k=1) | n=32 s=4 eps=1/2 histories=840
PASS Lemma 7.1 (d=4,k=2) | n=24 s=6 eps=1/4 histories=948
PASS Lemma 7.1 (d=4,k=3) | n=8 s=4 eps=1/8 histories=30
PASS Lemma 7.1 (d=5,k=1) | n=80 s=5 eps=1/2 histories=26896
PASS Lemma 7.1 (d=5,k=4) | n=10 s=5 eps=1/16 histories=62

== 2. The scheme Sigma(rho, J): per-round guarantees on every history ==
PASS Sigma(rho=1/2,J=1) | n=5 s=3 histories=7 min-per-round=['1/4', '1/2', '1']
PASS Sigma(rho=1/2,J=2) | n=9 s=4 histories=15 min-per-round=['1/4', '1/4', '1/2', '1']
PASS Sigma(rho=1/2,J=3) | n=17 s=5 histories=31 min-per-round=['1/4', '1/4', '1/4', '1/2', '1']
PASS Sigma(rho=1/2,J=4) | n=33 s=6 histories=63 min-per-round=['1/4', '1/4', '1/4', '1/4', '1/2', '1']
PASS Sigma(rho=1/2,J=5) | n=65 s=7 histories=127 min-per-round=['1/4', '1/4', '1/4', '1/4', '1/4', '1/2', '1']
PASS Sigma(rho=1/2,J=6) | n=129 s=8 histories=255 min-per-round=['1/4', '1/4', '1/4', '1/4', '1/4', '1/4', '1/2', '1']
PASS Sigma(rho=1/2,J=7) | n=257 s=9 histories=511 min-per-round=['1/4', '1/4', '1/4', '1/4', '1/4', '1/4', '1/4', '1/2', '1']
PASS Sigma(rho=5/9,J=1) | n=5 s=3 histories=7 min-per-round=['5/18', '4/9', '1']
PASS Sigma(rho=5/9,J=2) | n=9 s=4 histories=15 min-per-round=['5/18', '20/81', '4/9', '1']
PASS Sigma(rho=5/9,J=3) | n=17 s=5 histories=31 min-per-round=['5/18', '20/81', '20/81', '4/9', '1']
PASS Sigma(rho=5/9,J=4) | n=33 s=6 histories=63 min-per-round=['5/18', '20/81', '20/81', '20/81', '4/9', '1']
PASS Sigma(rho=5/9,J=5) | n=65 s=7 histories=127 min-per-round=['5/18', '20/81', '20/81', '20/81', '20/81', '4/9', '1']
PASS Sigma(rho=5/9,J=6) | n=129 s=8 histories=255 min-per-round=['5/18', '20/81', '20/81', '20/81', '20/81', '20/81', '4/9', '1']
PASS Sigma(rho=5/9,J=7) | n=257 s=9 histories=511 min-per-round=['5/18', '20/81', '20/81', '20/81', '20/81', '20/81', '20/81', '4/9', '1']
PASS Sigma(rho=3/5,J=1) | n=5 s=3 histories=7 min-per-round=['3/10', '2/5', '1']
PASS Sigma(rho=3/5,J=2) | n=9 s=4 histories=15 min-per-round=['3/10', '6/25', '2/5', '1']
PASS Sigma(rho=3/5,J=3) | n=17 s=5 histories=31 min-per-round=['3/10', '6/25', '6/25', '2/5', '1']
PASS Sigma(rho=3/5,J=4) | n=33 s=6 histories=63 min-per-round=['3/10', '6/25', '6/25', '6/25', '2/5', '1']
PASS Sigma(rho=3/5,J=5) | n=65 s=7 histories=127 min-per-round=['3/10', '6/25', '6/25', '6/25', '6/25', '2/5', '1']
PASS Sigma(rho=3/5,J=6) | n=129 s=8 histories=255 min-per-round=['3/10', '6/25', '6/25', '6/25', '6/25', '6/25', '2/5', '1']
PASS Sigma(rho=3/5,J=7) | n=257 s=9 histories=511 min-per-round=['3/10', '6/25', '6/25', '6/25', '6/25', '6/25', '6/25', '2/5', '1']
PASS Sigma(rho=2/3,J=1) | n=5 s=3 histories=7 min-per-round=['1/3', '1/3', '1']
PASS Sigma(rho=2/3,J=2) | n=9 s=4 histories=15 min-per-round=['1/3', '2/9', '1/3', '1']
PASS Sigma(rho=2/3,J=3) | n=17 s=5 histories=31 min-per-round=['1/3', '2/9', '2/9', '1/3', '1']
PASS Sigma(rho=2/3,J=4) | n=33 s=6 histories=63 min-per-round=['1/3', '2/9', '2/9', '2/9', '1/3', '1']
PASS Sigma(rho=2/3,J=5) | n=65 s=7 histories=127 min-per-round=['1/3', '2/9', '2/9', '2/9', '2/9', '1/3', '1']
PASS Sigma(rho=2/3,J=6) | n=129 s=8 histories=255 min-per-round=['1/3', '2/9', '2/9', '2/9', '2/9', '2/9', '1/3', '1']
PASS Sigma(rho=2/3,J=7) | n=257 s=9 histories=511 min-per-round=['1/3', '2/9', '2/9', '2/9', '2/9', '2/9', '2/9', '1/3', '1']
PASS Sigma(rho=5/9,J=8) | n=513 s=10 histories=1023
PASS Sigma(rho=5/9,J=9) | n=1025 s=11 histories=2047
PASS Sigma(rho=5/9,J=10) | n=2049 s=12 histories=4095
PASS Sigma(rho=5/9,J=11) | n=4097 s=13 histories=8191
PASS Sigma(rho=7/12,J=10) | n=2049 s=12 histories=4095

== 3. Lemma 1 (deleting rounds keeps each remaining round's guarantee) ==
PASS all 31 round subsets of Sigma(rho=5/9,J=3)
PASS all 127 round subsets of Sigma(rho=5/9,J=5)
PASS all 63 round subsets of Sigma(rho=3/5,J=4)

== 4. Lemma 2 (composition): composite survival equals outer times inner on every history ==
PASS random composition #0 | n=10 s=6 histories=152
PASS random composition #1 | n=14 s=6 histories=208
PASS random composition #2 | n=15 s=6 histories=208
PASS random composition #3 | n=14 s=6 histories=144
PASS random composition #4 | n=15 s=6 histories=184
PASS random composition #5 | n=14 s=6 histories=236

== 5. The family S(k): sizes and survival against the closed formulas ==
PASS binomial scheme k=(1, 1) | n=4 s=2 eps=1/2 bound=1/2 (tight) support=4 histories=6 0.0s
PASS binomial scheme k=(2, 1) | n=6 s=3 eps=1/4 bound=1/4 (tight) support=8 histories=14 0.0s
PASS binomial scheme k=(1, 2) | n=12 s=3 eps=1/2 bound=1/2 (tight) support=32 histories=52 0.0s
PASS binomial scheme k=(3, 1) | n=8 s=4 eps=1/8 bound=1/8 (tight) support=16 histories=30 0.0s
PASS binomial scheme k=(2, 2) | n=24 s=6 eps=1/4 bound=1/4 (tight) support=512 histories=948 0.0s
PASS binomial scheme k=(1, 3) | n=32 s=4 eps=1/2 bound=1/2 (tight) support=512 histories=840 0.0s
PASS binomial scheme k=(3, 2) | n=40 s=10 eps=1/8 bound=1/8 (tight) support=16384 histories=31668 0.8s
PASS Sigma(5/9,1) k=(0, 0, 1) | n=2 s=1 eps=1 bound=1 (tight) support=2 histories=2 0.0s
PASS Sigma(5/9,1) k=(0, 1, 0) | n=2 s=1 eps=1 bound=4/9  support=2 histories=2 0.0s
PASS Sigma(5/9,1) k=(1, 0, 0) | n=1 s=1 eps=1 bound=5/18  support=1 histories=1 0.0s
PASS Sigma(5/9,1) k=(0, 0, 2) | n=4 s=1 eps=1 bound=1 (tight) support=4 histories=4 0.0s
PASS Sigma(5/9,1) k=(0, 1, 1) | n=8 s=2 eps=4/9 bound=4/9 (tight) support=16 histories=20 0.0s
PASS Sigma(5/9,1) k=(0, 2, 0) | n=4 s=1 eps=1 bound=16/81  support=4 histories=4 0.0s
PASS Sigma(5/9,1) k=(1, 0, 1) | n=4 s=2 eps=1/2 bound=5/18  support=4 histories=6 0.0s
PASS Sigma(5/9,1) k=(1, 1, 0) | n=4 s=2 eps=1/2 bound=10/81  support=4 histories=6 0.0s
PASS Sigma(5/9,1) k=(2, 0, 0) | n=1 s=1 eps=1 bound=25/324  support=1 histories=1 0.0s
PASS Sigma(5/9,1) k=(0, 0, 3) | n=8 s=1 eps=1 bound=1 (tight) support=8 histories=8 0.0s
PASS Sigma(5/9,1) k=(0, 1, 2) | n=24 s=3 eps=4/9 bound=4/9 (tight) support=256 histories=328 0.0s
PASS Sigma(5/9,1) k=(0, 2, 1) | n=24 s=3 eps=16/81 bound=16/81 (tight) support=256 histories=296 0.0s
PASS Sigma(5/9,1) k=(0, 3, 0) | n=8 s=1 eps=1 bound=64/729  support=8 histories=8 0.0s
PASS Sigma(5/9,1) k=(1, 0, 2) | n=12 s=3 eps=1/2 bound=5/18  support=32 histories=52 0.0s
PASS Sigma(5/9,1) k=(1, 1, 1) | n=24 s=6 eps=10/81 bound=10/81 (tight) support=1024 histories=1748 0.0s
PASS Sigma(5/9,1) k=(1, 2, 0) | n=12 s=3 eps=1/2 bound=40/729  support=32 histories=52 0.0s
PASS Sigma(5/9,1) k=(2, 0, 1) | n=6 s=3 eps=1/4 bound=25/324  support=8 histories=14 0.0s
PASS Sigma(5/9,1) k=(2, 1, 0) | n=6 s=3 eps=1/4 bound=25/729  support=8 histories=14 0.0s
PASS Sigma(5/9,1) k=(3, 0, 0) | n=1 s=1 eps=1 bound=125/5832  support=1 histories=1 0.0s
PASS Sigma(5/9,2) k=(0, 0, 0, 1) | n=2 s=1 eps=1 bound=1 (tight) support=2 histories=2 0.0s
PASS Sigma(5/9,2) k=(0, 0, 1, 0) | n=4 s=1 eps=1 bound=4/9  support=4 histories=4 0.0s
PASS Sigma(5/9,2) k=(0, 1, 0, 0) | n=2 s=1 eps=1 bound=20/81  support=2 histories=2 0.0s
PASS Sigma(5/9,2) k=(1, 0, 0, 0) | n=1 s=1 eps=1 bound=5/18  support=1 histories=1 0.0s
PASS Sigma(5/9,2) k=(0, 0, 0, 2) | n=4 s=1 eps=1 bound=1 (tight) support=4 histories=4 0.0s
PASS Sigma(5/9,2) k=(0, 0, 1, 1) | n=16 s=2 eps=4/9 bound=4/9 (tight) support=64 histories=72 0.0s
PASS Sigma(5/9,2) k=(0, 0, 2, 0) | n=16 s=1 eps=1 bound=16/81  support=16 histories=16 0.0s
PASS Sigma(5/9,2) k=(0, 1, 0, 1) | n=8 s=2 eps=4/9 bound=20/81  support=16 histories=20 0.0s
PASS Sigma(5/9,2) k=(0, 1, 1, 0) | n=16 s=2 eps=4/9 bound=80/729  support=32 histories=40 0.0s
PASS Sigma(5/9,2) k=(0, 2, 0, 0) | n=4 s=1 eps=1 bound=400/6561  support=4 histories=4 0.0s
PASS Sigma(5/9,2) k=(1, 0, 0, 1) | n=4 s=2 eps=1/2 bound=5/18  support=4 histories=6 0.0s
PASS Sigma(5/9,2) k=(1, 0, 1, 0) | n=8 s=2 eps=1/2 bound=10/81  support=16 histories=20 0.0s
PASS Sigma(5/9,2) k=(1, 1, 0, 0) | n=4 s=2 eps=1/2 bound=50/729  support=4 histories=6 0.0s
PASS Sigma(5/9,2) k=(2, 0, 0, 0) | n=1 s=1 eps=1 bound=25/324  support=1 histories=1 0.0s
PASS Sigma(5/9,2) k=(0, 0, 0, 3) | n=8 s=1 eps=1 bound=1 (tight) support=8 histories=8 0.0s
PASS Sigma(5/9,2) k=(0, 0, 1, 2) | n=48 s=3 eps=4/9 bound=4/9 (tight) support=2048 histories=2320 0.1s
PASS Sigma(5/9,2) k=(0, 0, 2, 1) | n=96 s=3 eps=16/81 bound=16/81 (tight) support=8192 histories=8480 0.2s
PASS Sigma(5/9,2) k=(0, 0, 3, 0) | n=64 s=1 eps=1 bound=64/729  support=64 histories=64 0.0s
PASS Sigma(5/9,2) k=(0, 1, 0, 2) | n=24 s=3 eps=4/9 bound=20/81  support=256 histories=328 0.0s
PASS Sigma(5/9,2) k=(0, 1, 1, 1) | n=96 s=6 eps=80/729 bound=80/729 (tight) support=262144 histories=332944 10.8s
PASS Sigma(5/9,2) k=(0, 1, 2, 0) | n=96 s=3 eps=4/9 bound=320/6561  support=2048 histories=2592 0.1s
PASS Sigma(5/9,2) k=(0, 2, 0, 1) | n=24 s=3 eps=16/81 bound=400/6561  support=256 histories=296 0.0s
PASS Sigma(5/9,2) k=(0, 2, 1, 0) | n=48 s=3 eps=16/81 bound=1600/59049  support=512 histories=592 0.0s
PASS Sigma(5/9,2) k=(0, 3, 0, 0) | n=8 s=1 eps=1 bound=8000/531441  support=8 histories=8 0.0s
PASS Sigma(5/9,2) k=(1, 0, 0, 2) | n=12 s=3 eps=1/2 bound=5/18  support=32 histories=52 0.0s
PASS Sigma(5/9,2) k=(1, 0, 1, 1) | n=48 s=6 eps=10/81 bound=10/81 (tight) support=32768 histories=42568 1.2s
PASS Sigma(5/9,2) k=(1, 0, 2, 0) | n=48 s=3 eps=1/2 bound=40/729  support=1024 histories=1296 0.0s
PASS Sigma(5/9,2) k=(1, 1, 0, 1) | n=24 s=6 eps=10/81 bound=50/729  support=1024 histories=1748 0.0s
PASS Sigma(5/9,2) k=(1, 1, 1, 0) | n=48 s=6 eps=2/9 bound=200/6561  support=8192 histories=13608 0.3s
PASS Sigma(5/9,2) k=(1, 2, 0, 0) | n=12 s=3 eps=1/2 bound=1000/59049  support=32 histories=52 0.0s
PASS Sigma(5/9,2) k=(2, 0, 0, 1) | n=6 s=3 eps=1/4 bound=25/324  support=8 histories=14 0.0s
PASS Sigma(5/9,2) k=(2, 0, 1, 0) | n=12 s=3 eps=1/4 bound=25/729  support=64 histories=84 0.0s
PASS Sigma(5/9,2) k=(2, 1, 0, 0) | n=6 s=3 eps=1/4 bound=125/6561  support=8 histories=14 0.0s
PASS Sigma(5/9,2) k=(3, 0, 0, 0) | n=1 s=1 eps=1 bound=125/5832  support=1 histories=1 0.0s
PASS Sigma(5/9,1) k=(2, 1, 1) | n=48 s=12 eps=25/729 bound=25/729 (tight) support=262144 histories=489172 15.6s
PASS Sigma(5/9,1) k=(0, 2, 2) | n=96 s=6 eps=16/81 bound=16/81 (tight) support=262144 histories=303760 9.8s
PASS Sigma(5/9,1) k=(2, 0, 2) | n=24 s=6 eps=1/4 bound=25/324  support=512 histories=948 0.0s
PASS Sigma(5/9,1) k=(3, 0, 1) | n=8 s=4 eps=1/8 bound=125/5832  support=16 histories=30 0.0s
PASS Sigma(5/9,1) k=(3, 1, 0) | n=8 s=4 eps=1/8 bound=125/13122  support=16 histories=30 0.0s
PASS Sigma(3/5,3) k=(1, 1, 0, 0, 1) | n=24 s=6 eps=3/25 bound=9/125  support=1024 histories=1748 0.0s
PASS Sigma(3/5,3) k=(1, 0, 1, 0, 1) | n=48 s=6 eps=3/25 bound=9/125  support=32768 histories=42568 1.2s
PASS Sigma(3/5,3) k=(0, 1, 1, 0, 1) | n=96 s=6 eps=12/125 bound=36/625  support=262144 histories=332944 10.2s

== 6. Tensor powers (composition with one inner strategy in every block) ==
PASS square of the binomial scheme | n=9 s=4 eps=1/4 = (1/2)^2
PASS square of Sigma(5/9,1) | n=25 s=9 eps=25/324 = (5/18)^2
PASS square of Sigma(5/9,2) | n=81 s=16 eps=400/6561 = (20/81)^2
PASS square of Lemma 7.1 (d=3,k=2) | n=36 s=9 eps=1/16 = (1/4)^2

ALL CHECKS PASSED

real	0m55.486s
user	0m54.814s
sys	0m0.620s
```
