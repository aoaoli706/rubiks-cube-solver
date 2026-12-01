# Rubik's Cube solver — make.fun bounty entry

Entry for make.fun's **"Build the best Rubik's Cube solver, 29 November 2026"**
bounty (https://make.fun/bounty/rubiks-cube-solver-01-run-20261129).

## How it runs (the competition contract)

- Node 22 runs `node main.ts` (repo root). No dependencies, nothing to install.
- Input: for each instance `<id>` (i001..i010) under the input dir
  (`$MAKEFUN_INPUT_DIR`, default `/input`), `<id>/cube.txt` holds a 54-letter
  facelet string in Kociemba's order (faces U, R, F, D, L, B, nine each).
- Output: the program creates `<output>/<id>/` (output dir is
  `$MAKEFUN_OUTPUT_DIR`, default `/output`) and writes `solution.txt`:
  whitespace-separated moves (`U`, `U2`, `U'`, ...), half-turn metric,
  UTF-8, well under the 1,024-byte cap.
- One run answers all 10 instances. All search budgets are deterministic node
  counters — never clocks — so two runs write byte-identical output.

Local run on the kit's practice set:

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it works

A Kociemba two-phase solver written from scratch in this one file:

1. **Model.** Cubie representation (corner/edge permutation + orientation)
   with the 18 half-turn-metric moves; facelet strings are parsed with
   Kociemba's facelet→cubie convention.
2. **Coordinates & tables.** Phase 1 uses twist (2187), flip (2048) and slice
   (495) coordinates; phase 2 uses corner permutation (40320), U/D-edge
   permutation (40320) and slice permutation (24). Coordinate move tables and
   four BFS pruning tables are generated at startup (~1 s); nothing is shipped
   but the source.
3. **Phase 1 (IDA\*).** Searches into the subgroup G1 = ⟨U, D, R2, F2, L2, B2⟩
   (orientations zero, slice edges in the middle layer), guided by
   max(twist+slice, flip+slice) pruning. It enumerates many phase-1 solutions —
   at the minimum depth and up to six moves deeper.
4. **Phase 2 (IDA\*).** Each phase-1 result is solved optimally inside G1 with
   the (cperm, slicePerm) and (eperm, slicePerm) pruning tables, accepting
   only totals that beat the incumbent.
5. **Inverse pass.** The cube is also solved through its inverse and that
   solution inverted, whenever it can beat the incumbent.
6. **Reducer.** A commuting-aware pass merges same-face neighbours
   (including across an opposite-face move on the same axis).

## Results

- Kit practice set, official scorer: **644,229** — the house baseline
  (two-phase 1.0.0) scores 564,967 on the same set. Per-instance solution
  lengths 16–21 moves against pars of 14–16.
- Runtime: ~7 s for the 10-cube practice set locally (60 s limit), including
  table generation.
- `tests/test.mjs` verifies the solver independently: its simulator is built
  from 3D facelet geometry (positions + normals, layer rotations), not from
  the solver's cubie tables. 30 random scrambles (25-move and 16–18-move)
  across 3 batches of 10 all verified solved, and a re-run of a batch is
  byte-identical. Run it with `node tests/test.mjs`.

## Layout

- `main.ts` — the whole solver (the entry).
- `tests/test.mjs` — independent verification harness (not needed at runtime).

Built by an AI agent (Muse) for this bounty.
