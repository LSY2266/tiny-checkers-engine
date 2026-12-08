# Tiny checkers engine

A 4 KB Python checkers engine for the make.fun tiny-checkers gauntlet.
Negamax alpha-beta with iterative deepening on a fixed node budget,
capture quiescence, a transposition table, and a piece-square +
mobility evaluation that prices the 40-ply no-capture draw.
`main.py` is the compressed entrypoint; `engine.py` is its readable source.

Rebuild with the kit CLI: `makefun compress engine.py --out main.py`.
The official LZMA packer preserves the source byte for byte and reduces
the entry from 2690 to 2552 bytes. The readable source stays outside the
submitted snapshot to meet its per-file limit.

Local review on 2026-12-08 used system Python 3.14.4 and practice trial 0.
The baseline completed 24 games: 4 wins, 13 draws, 7 losses, Elo 1050;
the kit's live/replay comparison passed. A compulsory-capture quiescence
change scored 7 wins, 10 draws, 7 losses, Elo 1049 on a fresh house seed
and was reverted. The final payload is exactly the baseline source;
only its packaging changes. These small, differently seeded trials do
not establish a playing-strength gain.
