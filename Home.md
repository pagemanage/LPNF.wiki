NPRNG wiki
Nov 27, 2026 · @trusk

Overview


nprng.py finds the nearest probable prime above and below a very large, structured starting number C. Typical starting numbers are up-arrow numbers such as 2↑↑5, power towers, or digit permutations of earlier primes. It searches C + k upward and C − k downward at the same time and records the smallest k on each side.
It is built to idle in a macOS terminal on an Apple M4 Max. It uses about 25% of the cores at low priority and very little memory, and it does not use the GPU.