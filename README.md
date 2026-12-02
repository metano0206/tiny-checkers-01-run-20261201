# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/metano0206/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/metano0206/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers) engine in a single `main.py` of at most
4,096 bytes, written for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).
It plays each trial's games through the env at `MAKEFUN_ENV_URL`
(POST `/game`, POST `/move`).

How it plays:

- 32-square bitboards with a negamax alpha-beta search: transposition
  table, PVS, LMR, killer and history move ordering, and a capture-only
  quiescence search, so a leaf is never a position with a capture to make.
- A fixed node budget per move (13,000 nodes, 24,000 once ten or fewer
  pieces remain), deepened one ply at a time; a depth that runs past the
  budget is dropped whole. No clock and no randomness anywhere, so a
  replayed trial plays the same moves.
- Incremental evaluation: a man is 100 and a king 150, plus piece-square
  terms for advancement, the centre and the back-rank guard, and a trade
  term that rewards the side ahead in material as pieces come off.

The readable source is packed into `main.py` with `makefun compress`;
the engine reads no file but itself at run time.

## License

MIT — see `LICENSE`.
