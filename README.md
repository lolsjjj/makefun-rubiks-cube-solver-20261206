# Rubik's Cube Solver

[![make.fun](https://make.fun/badge.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

Entry for [Build the best Rubik's Cube solver, 6 December 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206) — one program solves 10 scrambled 3×3×3 cubes as shortly as it can, in the half-turn metric.

## Method

Herbert Kociemba's two-phase algorithm, as cubejs 1.3.2 implements it
(`cube.mjs` / `twophase.mjs`, MIT, see `NOTICE`): phase 1 searches into the
subgroup ⟨U, D, R2, F2, L2, B2⟩ with twist/flip/slice pruning tables, phase 2
finishes inside it. Two deterministic, node-budgeted stages per cube:

1. the first solution of at most 22 moves (the house baseline's answer);
2. keep searching for a strictly shorter solution, up to 20,000,000 search
   nodes, and keep whichever stage is shorter.

Node budgets, never the clock, so two runs write the same bytes. Every
chosen solution is replayed on a clone of the cube before it is written.

## Usage

```sh
node main.ts
```

Reads `/input/<id>/cube.txt` (54-letter facelet string, Kociemba order) and
writes `/output/<id>/solution.txt` (moves separated by spaces) for every
instance. `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` override the paths.
Node 22, built-in modules only, nothing installed.

## Results

On the kit's practice set: **667,388 of 1,000,000** (solutions of 18–21
moves), against the house baseline two-phase 1.0.0's 585,405 (20–22 moves).

## Licence

MIT — see `LICENSE`. The vendored solver core is cubejs 1.3.2, MIT; see
`NOTICE` for its copyright holders.
