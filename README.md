# Tiny checkers engine

[![make.fun bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Giao888/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![make.fun reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Giao888/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

Entered in the make.fun bounty: https://make.fun/bounty/tiny-checkers-01-run-20261201

A 4 KB checkers engine for make.fun tiny-checkers-01-run-20261201.

`main.py` is a bitboard alpha-beta engine (iterative deepening to a fixed
6,000-node budget per move, transposition table, killer/history move
ordering, quiescence through forced captures). It is the makefun-compress
packing of the readable source `proto-entry-6000.py`, and unpacks and
execs that source at import. It plays through the env at
`MAKEFUN_ENV_URL` and is fully deterministic: fixed node budget, no clock,
no unseeded randomness.

License: MIT.
