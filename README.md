# tiny-checkers-01-run-20261201

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/BokeXe/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/BokeXe/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python for make.fun's
"The strongest checkers engine in 4 KB of Python" bounty ($250).

Bitboard move generation, negamax alpha-beta with a transposition table,
killer moves, capture quiescence, and iterative deepening to a fixed node
budget. Evaluation: material, advancement, center and king piece-square
terms, with an endgame material push. Deterministic; standard library only.
