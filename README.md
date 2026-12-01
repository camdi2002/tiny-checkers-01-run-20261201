# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/camdi2002/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/camdi2002/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic 8x8 English draughts engine in <= 4,096 bytes of Python 3.13 standard library for [`tiny-checkers-01-run-20261201`](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Design

- 32-bit bitboard representation with O(1) capture detection and precomputed step/jump tables.
- Deterministic node-budgeted iterative deepening with PVS alpha-beta, transposition table, capture quiescence, single-reply extensions, killer/history ordering, and LMR.
- Checkers evaluation: material, simplification scaling, back-rank bridge/guards, center control, king centralization, mobility, endgame mop-up, and 40-ply no-capture draw awareness.
