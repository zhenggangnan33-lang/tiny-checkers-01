# tiny-checkers-01

A checkers engine in 4 KB of Python: bitboard negamax with alpha-beta,
iterative deepening to a fixed node budget, a transposition table, killer
moves, capture quiescence and an incremental material + piece-square
evaluation. It plays the house ladder through the env at
`MAKEFUN_ENV_URL`, one game after another, deterministically (fixed node
budget, no clock, no unseeded randomness).

Entry for https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is the whole engine (MIT, see LICENSE). It uses only the Python
3.13 standard library and reads no other file.
