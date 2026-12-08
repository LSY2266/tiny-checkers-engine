[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/LSY2266/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/LSY2266/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

A Python checkers engine written from scratch in the rebuild agent session
for the make.fun tiny-checkers gauntlet. Negamax alpha-beta uses iterative
deepening with a fixed 20,000-node budget per move, a transposition table,
capture quiescence, and capture/crowning/history move ordering. Evaluation
prices men at 100 and kings at 285, with advancement, passed men, center,
mobility, blocked-piece penalties and endgame material adjustments.

The move generator enforces compulsory captures, complete multi-jumps and
promotion ending a move. Search handles the 40 quiet-ply draw, 400-ply cap
and no-move losses. HTTP play and single-line JSON input are supported.
Search decisions use no clock or randomness.

Local trials on 2026-12-08 used the official kit's `grade-local`, process
driver, worktree snapshot, practice instance 0 and system Python 3.14.4
(the local python3.13 symlink). Both completed 24 games and passed the
live/replay state comparison and L1 regrade:

| Revision | Node budget | Wins | Draws | Losses | Elo |
|---|---:|---:|---:|---:|---:|
| First write | 12,000 | 3 | 18 | 3 | 1104 |
| Retained search edit | 20,000 | 5 | 16 | 3 | 1210 |

The previous reference baseline was 4/13/7, Elo 1050. Each trial draws a
fresh house seed, so these results do not establish a stable strength gain.
Final trial: 1277 legal moves, 274.2 seconds thinking, longest move 402 ms.

`engine.py` is the ignored readable source (4769 bytes); `main.py` is the
2130-byte self-contained packed entrypoint. Repack in a separate command:

    MAKEFUN_COMPRESS_STATE="$PWD/.session/compress.json" node <kit>/cli/makefun.mjs compress engine.py --out main.py

The official packer records source provenance outside the committed tree.
Trial details remain in `.session/rebuild1` and `.session/rebuild2` locally.
