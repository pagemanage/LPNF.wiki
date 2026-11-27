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

## Reference (man page)

### NAME

nprng: find the nearest probable primes above and below large structured numbers.

### SYNOPSIS

```
./nprng [--workers N] [--nice N] run CENTER...
./nprng [--workers N] [--nice N] perms [--random N] [--seed S] [--only CENTER...]
./nprng pi [--digits N]
./nprng show
./nprng export FILE.csv [--full]
```

The global options `--workers` and `--nice` go before the command. Without the launcher, use `python3 nprng.py` in place of `./nprng`.

### COMMANDS

| Command | Meaning |
| --- | --- |
| `run CENTER...` | For each center C, find the smallest k ≥ 0 with C + k prime and the smallest k with C − k prime. Centers run one after another. |
| `perms` | Take every base prime already saved (all results that are not permutations), and search around its largest permutation plus N random larger permutations. Each base prime becomes one class. |
| `pi` | For every saved prime, find the longest run of its final digits in π and print it with its position. |
| `show` | Print all saved results as a table. |
| `export FILE.csv` | Write all results to CSV. `--full` adds a column with every digit of each prime. |

### OPTIONS

| Option | Default | Meaning |
| --- | --- | --- |
| `--workers N` | cores ÷ 4 | Number of worker processes. |
| `--nice N` | 15 | Process priority, 0 to 20. Higher is quieter. |
| `perms --random N` | 10 | Random larger permutations per base prime, on top of the largest one. |
| `perms --seed S` | 1 | First seed. Permutation i uses seed S + i, so the same seed gives the same permutations again. Use a new seed for new ones. |
| `perms --only CENTER...` | all | Only use base primes from these centers, e.g. `--only 4^^3`. |
| `pi --digits N` | 20,000,000 | How many digits of π to compute and search. |
| `export --full` | off | Include all digits of each prime. |

### CENTER SYNTAX

| Form | Example | Meaning |
| --- | --- | --- |
| `a^^b` | `2^^5` | Tetration a↑↑b: a tower of b copies of a. 2^^5 = 2^65536. |
| `a^^^b` | `2^^^3` | Pentation a↑↑↑b = a↑↑(a↑↑(…)). Only tiny cases fit; 2^^^3 = 2^^4 = 65536. |
| `a^b^c...` | `3^3^9` | Power tower, evaluated right to left: 3^(3^9) = 3^19683. `4^256` is a plain power. |
| `rand:D` | `rand:5000` | Random D-digit number from a secure source. Its digits are saved in `~/.nprng/rand/`, and it is recorded as `randfile:<tag>` (up to 40 digits it is recorded inline as `int:N`). |
| `perm:[PARENT]±k:max` | `perm:[4^^3]+75:max` | Digits of the prime PARENT ± k sorted high to low. |
| `perm:[PARENT]±k:S` | `perm:[4^^3]+75:3` | A random permutation of that prime's digits made with seed S, larger than the prime, with no leading zero. |
| `int:N` or `N` | `1000003` | A plain integer, written out in full. |

The arrows ↑↑ and ↑↑↑ are accepted in place of `^^` and `^^^`. Any center over 200,000 digits is refused. Quote a center that contains brackets, for example `'perm:[4^^3]+75:max'`, so the shell leaves it alone.

### OUTPUT

The live table has one row per center and direction. **tests** is the number of probable-prime tests done, **k** is the offset reached or found, **g** = k / ln C, and **tested now** is the last 12 digits of the current candidate. Status is queued, sieving, testing, found, or saved (found in an earlier run).

### RESTARTING

Each prime is written to disk the moment it is found, so Ctrl-C loses nothing that was finished. On a rerun, any center and direction already in the results file is skipped. A direction that was not finished starts again from k = 0.

### FILES

| Path | Contents |
| --- | --- |
| `~/.nprng/results.jsonl.gz` | One JSON line per prime: center, dir, k, digits, g, bpsw, class, tests, secs, tail12, when. Gzip, appended. |
| `~/.nprng/pi_N.txt.gz` | Cached digits of π, written by `pi`. |
| `~/.nprng/rand/*.gz` | Digits of random centers from `rand:D`. |
| `.venv/`, `nprng` | Virtual environment and launcher, created by `setup.sh`. |

### EXIT

Errors in a center (bad syntax, too large) stop the run with a message. Missing gmpy2 stops with an install hint.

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
