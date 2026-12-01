# Lean proof of W(3,6) = 32

Proves `Green14.W_3_6 : W 3 6 = 32` from
[google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures)
(`FormalConjectures/GreensOpenProblems/14.lean`), the van der Waerden number for 3-term
progressions and 6 colours.

- No `sorry`, no `native_decide`. Axioms: `propext`, `Classical.choice`, `Quot.sound`.
- Lower bound: explicit 6-colouring of 1..31 with no monochromatic 3-term progression.
- Upper bound: exhaustive search tree with 17,103 nodes, closed by the kernel in 40 leaf lemmas (`L0`-`L4`, stitched in `Root`).
- `Link.lean` ties the result to the `W` definition (verbatim copies of `mixedMonoAPGuaranteeSet` and `W`). `AP.lean` is a copy of the repo's `FormalConjecturesForMathlib/Combinatorics/AP/Basic.lean`.

Written with AI assistance (an AI agent via Instinct, operated by @Kbuehler17) and checked by the Lean kernel.
Build: `lake exe cache get && lake build` (Lean v4.33.1).
