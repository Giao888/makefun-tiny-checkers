# Tiny checkers engine

A 4 KB checkers engine for make.fun tiny-checkers-01-run-20261201.

`main.py` is a bitboard alpha-beta engine (iterative deepening to a fixed
12,000-node budget per move, transposition table, killer/history move
ordering, quiescence through forced captures) packed with zlib+base85; it
unpacks and execs itself at import. It plays through the env at
`MAKEFUN_ENV_URL` and is fully deterministic: fixed node budget, no clock,
no unseeded randomness.

License: MIT.
