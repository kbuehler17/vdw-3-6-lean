# Lean proof of W(3,6) = 32

Proves `Green14.W_3_6 : W 3 6 = 32` from
[google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures)
(`FormalConjectures/GreensOpenProblems/14.lean`), the van der Waerden number for 3-term
progressions in one colour or 6-term progressions in the other (two colours).

- No `sorry`, no `native_decide`. Axioms: `propext`, `Classical.choice`, `Quot.sound`.
- Lower bound: explicit 2-colouring of 1..31 (red/blue) with no red 3-term arithmetic progression and no blue 6-term arithmetic progression.
- Upper bound: every 2-colouring of 1..32 contains a red 3-term or blue 6-term progression, shown by an exhaustive search tree with 17,103 nodes, closed by the kernel in 40 leaf lemmas (`L0`-`L4`, stitched in `Root`).
- `Link.lean` ties the result to the `W` definition (verbatim copies of `mixedMonoAPGuaranteeSet` and `W`). `AP.lean` is a copy of the repo's `FormalConjecturesForMathlib/Combinatorics/AP/Basic.lean`.

Written with AI assistance (an AI agent via Instinct, operated by @Kbuehler17) and checked by the Lean kernel.
Build: `lake exe cache get && lake build` (Lean v4.33.1).
