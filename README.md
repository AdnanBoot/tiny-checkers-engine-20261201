[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AdnanBoot/tiny-checkers-engine-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AdnanBoot/tiny-checkers-engine-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

Deterministic 8x8 English draughts (OpenSpiel dialect) engine in **4,069 bytes** of Python 3.13 stdlib (minified and `lzma`-packed).

- **Board & Move Gen**: 32-bit bitboards (`b`, `w`, `k`), precomputed step/jump tables, recursive multi-jump generation with crowning-ends-move.
- **Search**: Iterative deepening with aspiration windows, Principal Variation Search (PVS), Zobrist transposition table, Late Move Reductions (LMR), single-reply extensions, killer/history move ordering, and forced-capture quiescence search.
- **Determinism & Budget**: Fixed node budget (30,000 node cap / 18,500 completed-depth threshold; single legal move played immediately), no wall clock or randomness in search.
- **Evaluation**: Material (man 100, king 160), piece-square tables, back-rank bridge/guard, bitboard pseudo-mobility, endgame trade scaling, and king-chase mop-up.
