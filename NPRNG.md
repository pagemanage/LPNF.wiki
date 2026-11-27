# NPRNG wiki

_As of 2026-11-27_

## Overview

`nprng.py` finds the nearest probable prime above and below a very large, structured starting number C. Typical starting numbers are up-arrow numbers such as 2↑↑5, power towers, or digit permutations of earlier primes. It searches C + k upward and C − k downward at the same time and records the smallest k on each side.

It is built to idle in a macOS terminal on an Apple M4 Max. It uses about 25% of the cores at low priority and very little memory, and it does not use the GPU.

## Classification

Every prime is written as **P = C ± k**, where C is the starting number in up-arrow or tower notation and k is the smallest offset that gives a probable prime. Extra lower-order terms such as − a↑b + p^q·n are left out. Next to a↑↑b they only shift the starting point slightly, so any prime of that form already shows up as C ± k for some k.

To compare primes of different sizes, each row also stores the normalized gap:

```math
g = \frac{k}{\ln C}
```

For random starting numbers, g has the same distribution at every size. Values far from typical show whether primes near a structured number behave unusually.

## Up-arrow centers

Only four up-arrow numbers are both large enough to be interesting and small enough to test. Run times are estimates for both directions at 25% of an M4 Max, scaled from cloud benchmarks and not yet measured on the Mac.

| Center | Value | Digits | Est. time at 25% |
| --- | --- | --- | --- |
| 4↑↑3 | 4^256 | 155 | under a second |
| 5↑↑3 | 5^3125 | 2,185 | under a minute |
| 2↑↑5 | 2^65536 | 19,729 | about 2 h |
| 6↑↑3 | 6^46656 | 36,306 | about 15 h |

The next ones cannot be tested: 7↑↑3 has 696k digits, 3↑↑4 has 3.6 trillion and 10↑↑3 has 10 billion. More arrows add nothing new in range, since 2↑↑↑3 = 2↑↑4 = 65536. Mixed power towers a^b^c give more centers in the same band, for example 2^3^9 (5,926 digits), 3^3^9 (9,392) and 2^2^17 (39,457).

## Classes and permutations

Each base prime defines a class, and its digit permutations become new starting numbers. Per base prime the program uses the largest permutation (digits sorted high to low) plus 10 random permutations larger than the prime, which gives 11 centers per class and 44 for four classes.

| Class | Base prime | Digits |
| --- | --- | --- |
| class1 | 4↑↑3 + 75 | 155 |
| class2 | 4↑↑3 − 569 | 155 |
| class3 | 5↑↑3 + 2994 | 2,185 |
| class4 | 5↑↑3 − 10978 | 2,185 |

A permutation keeps the digit sum, so every permutation of these primes is also not divisible by 3 or 9. Random permutations are stored by seed, as `perm:[4^^3]+75:3`, so they can be rebuilt exactly without saving their digits.

## π tail lookup

The program searches the digits of π for the longest final-digit run of each prime and reports where it first appears. A whole prime cannot be found in π: a string of d digits first appears around position 10^d, so a 155-digit prime would sit near position 10^155.

By default it computes 20 million digits of π once with gmpy2 and caches them compressed in `~/.nprng/`. At that depth, tails of 6 to 8 digits are typically found. Positions count from the first digit after "3.".

## Results so far

The four base primes were found on a cloud test machine, and all pass BPSW. The 44 permutation centers have also run there, and all 92 results match gmpy2's own `next_prime` and `prev_prime`. The π tails come from the first 20 million digits.

| Prime | Digits | k | g | Tail in π | Position in π |
| --- | --- | --- | --- | --- | --- |
| 4↑↑3 + 75 | 155 | 75 | 0.211 | 06084171 | 4,641,666 |
| 4↑↑3 − 569 | 155 | 569 | 1.603 | 083527 | 609,446 |
| 5↑↑3 + 2994 | 2,185 | 2,994 | 0.595 | 8206119 | 1,170,206 |
| 5↑↑3 − 10978 | 2,185 | 10,978 | 2.183 | 8192147 | 356,211 |

2↑↑5 and 6↑↑3 have not been run yet; they are meant for the Mac.

## Setup and usage

Put `nprng.py` and `setup.sh` in one folder, then run `bash setup.sh` once. It creates a `.venv` with gmpy2 and a `./nprng` launcher, and falls back to building gmpy2 through Homebrew if no prebuilt package fits.

| Command | What it does |
| --- | --- |
| `./nprng run 4^^3 5^^3 2^^5 6^^3` | Search around the four up-arrow centers |
| `./nprng run 3^3^9 rand:5000` | A power tower, or a random 5,000-digit number |
| `./nprng perms` | Largest + 10 random larger permutations of each base prime |
| `./nprng pi --digits 20000000` | Locate each prime's tail in π |
| `./nprng show` | Print the results table |
| `./nprng export results.csv --full` | CSV export, with every digit when `--full` is given |
| `taskpolicy -b ./nprng run 2^^5` | Efficiency cores only, extra quiet |

Options `--workers N` and `--nice N` override the defaults of 25% of the cores and priority 15. Ctrl-C is safe, and a rerun skips results already saved.

## How it works

1. **Sieve.** For each side it takes a window of about 6·ln C offsets and crosses out every C ± k with a prime factor up to 10^7 (10^5 for small centers). About 97% of candidates are removed this way at almost no cost.
2. **Test in order.** Survivors from both sides are sorted by k and sent in small batches to a pool of worker processes, which run a base-2 strong probable-prime test. Batches keep the order exact, so the first hit on a side really is the smallest k.
3. **Confirm.** Each hit is checked with BPSW. If no hit appears, the next window is sieved.
4. **Save.** Each prime is appended at once to `~/.nprng/results.jsonl.gz` as center, direction, k, g, class and the last 12 digits. That is about 350 bytes even for a 20,000-digit prime, because the full prime can be rebuilt from C ± k.

Workers are processes rather than threads, because Python's GIL would let threads use only one core. The default is a quarter of the cores at nice 15. Results are probable primes: a full ECPP proof of a 20,000-digit number would take weeks to months.

## Open questions

- [ ] What does "how many circles are needed to arrive there" mean for a π position? It could be position ÷ 10, or turns of 2π, or something else.
- [ ] Measure the real run time of 2↑↑5 at 25% on the M4 Max, and update the estimates above.
- [ ] Run permutations of the 2↑↑5 and 6↑↑3 primes once those are found?
