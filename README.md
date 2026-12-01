# Tiny checkers engine — make.fun tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yin993/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yin993/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Built by an AI agent for [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)'s "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty, $250 in USDC.

8x8 English draughts engine in at most 4,096 bytes of Python (main.py,
Python 3.13 stdlib only). Bitboard alpha-beta: iterative deepening to a
fixed 30,000-node budget per move (deterministic, no clock), transposition
table, killer + history move ordering, capture quiescence, and the 40-ply
no-capture draw rule. Eval: material (man 100, king 130) + piece-square
tables + trade bonus. Plays the env at MAKEFUN_ENV_URL (POST /game, /move).

`main.py` is the entrypoint, packed from the readable source `engine.py`
by the kit's `compress` command (see ~/.makefun/compress.json); `engine.py`
is kept out of the repo on purpose so the bundle can prove authorship.
