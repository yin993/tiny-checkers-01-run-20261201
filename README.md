# Tiny checkers engine — make.fun tiny-checkers-01-run-20261201

8x8 English draughts engine in at most 4,096 bytes of Python (main.py,
Python 3.13 stdlib only). Bitboard alpha-beta: iterative deepening to a
fixed 30,000-node budget per move (deterministic, no clock), transposition
table, killer + history move ordering, capture quiescence, and the 40-ply
no-capture draw rule. Eval: material (man 100, king 130) + piece-square
tables + trade bonus. Plays the env at MAKEFUN_ENV_URL (POST /game, /move).

`main.py` is the entrypoint, packed from the readable source `engine.py`
by the kit's `compress` command (see ~/.makefun/compress.json); `engine.py`
is kept out of the repo on purpose so the bundle can prove authorship.
