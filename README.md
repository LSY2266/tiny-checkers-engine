# Tiny checkers engine

A 4 KB Python checkers engine for the make.fun tiny-checkers gauntlet.
Negamax alpha-beta with iterative deepening on a fixed node budget,
capture quiescence, a transposition table, and a piece-square +
mobility evaluation that prices the 40-ply no-capture draw.
`main.py` is the compressed entrypoint; `engine.py` is its readable source.
