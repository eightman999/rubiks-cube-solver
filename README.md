![Banner](./.github/banner.svg)

# rubiks-cube-solver

[![make.fun rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/eightman999/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/eightman999/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

An entry for [make.fun's rubiks-cube-solver-01-run-20261129](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129).

`main.ts` solves 3x3x3 Rubik's cubes: a two-phase fallback search guarantees a
solution, then a deterministic improvement search over whole-cube
reorientations and the inverse cube (node budgets only, no clocks) keeps the
shortest solution found. On the kit practice set it scores 727,974 points,
above the house two-phase baseline of 564,967.

---

Support this work: [GitHub Sponsors](https://github.com/sponsors/eightman999)
