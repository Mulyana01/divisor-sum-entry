# Divisor Sum Sprint

[![make.fun · u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3) [![rank](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/Mulyana01/divisor-sum-entry/rank.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3) [![reward](https://make.fun/badge/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3/Mulyana01/divisor-sum-entry/reward.svg)](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3)

Fastest-Python entry for the make.fun bounty
[Divisor Sum Sprint](https://make.fun/bounty/u-anhtan7d123-divisor-sum-sprint-fastest-python-8aa5ebf3):
given N (1..128) and N integers X (2..4611686018427387903, below 2^62),
print sigma(X), the sum of all positive divisors of X, one per line.

`main.py` (Python 3.13, standard library only) reads the case from the
single file in `/input/<id>.in` and writes answers to `/output/<id>.out`,
falling back to stdin/stdout when `/input` is absent.

## How it works

- Small factors are stripped with batched-gcd trial division: primes up
  to 997 are grouped into chunks whose product stays below 2^62, so one
  gcd tests a whole chunk.
- Primality is decided by deterministic Miller-Rabin for < 2^64
  (the seven-base set, with smaller proven sets below their bounds),
  so strong pseudoprimes and Carmichael numbers are handled exactly.
- Perfect squares and cubes are split directly instead of going to rho.
- Hard composite leftovers (large semiprimes) are factored four at a
  time with a combined-modulus Pollard-Brent search: the walk runs
  modulo the product of the four numbers, so one Python iteration
  advances all four sequences at once (CRT), and a batched gcd against
  the combined modulus reveals whichever component found a factor.
  A component whose x^2 + 1 walk closes without a factor is retried
  alone with the next constant.
- Sigma is the multiplicative product over prime powers, computed in
  exact integer arithmetic (answers can exceed 2^64). Duplicate inputs
  are answered from a cache.

## License

MIT — see [LICENSE](LICENSE).
