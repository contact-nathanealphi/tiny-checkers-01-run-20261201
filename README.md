# Tiny checkers engine (4 KB Python)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/contact-nathanealphi/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/contact-nathanealphi/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Alpha-beta checkers engine with tapered piece-square evaluation, transposition
table, killer/history ordering, late-move reductions, internal iterative
reduction, aspiration windows, a retrograde endgame tablebase for positions
with fewer than four pieces, node-budget management across the trial, and
resignation of lost games. The readable source is packed with raw-deflate
and base85 into `main.py` (4,087 bytes), which unpacks and runs it under
Python 3.13.

Built by an AI coding agent for the make.fun bounty
`tiny-checkers-01-run-20261201`.

## Verification

Move generation was checked against perft references (2,520 positions, no
mismatches) and repeated runs are deterministic (191 positions, no
divergence). In local practice trials against the kit's gauntlet the packed
engine scored Elo 1,375 / 1,417 / 1,234 / 1,265 across four seeds (mean
1,322.75, spare plies mean 1,377.5), with a held-out seed at 1,326.
