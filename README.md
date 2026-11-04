# Plantholt's overfull criterion in Lean 4

Author and maintainer: **Juan Pablo Traverso Gianini**. Licence: Apache-2.0 (see `LICENSE`).

A Lean 4 / Mathlib formalization of Theorem 1.2 of M. Plantholt, *Overfull conjecture for graphs
with high minimum degree*, J. Graph Theory 47 (2004) 73–80
([doi:10.1002/jgt.20013](https://doi.org/10.1002/jgt.20013)), together with a 1-factorization
theorem for dense regular graphs in the style of A. G. Chetwynd and A. J. W. Hilton,
*1-factorizing regular graphs of high degree — an improved bound*, Discrete Math. 75 (1989).

| Lean | Statement |
|---|---|
| `Plantholt.theorem_1_2` | **Plantholt, Theorem 1.2.** If `c ≥ 3/4` and every regular graph of even order `n` and degree `≥ c n` is 1-factorizable, then a graph `G` of even order `n` with `(3δ − Δ)/2 ≥ c n` is Class 1 iff it has no `Δ`-overfull subgraph. |
| `OneFactor.lineGraph_colorable_of_isRegular` | A `d`-regular graph of even order `2n` with `11 n ≤ 6 d` is 1-factorizable (a weaker form of Chetwynd–Hilton 1989, Theorem 2). |
| `OneFactor.overfull_criterion` | Plantholt's theorem with `c = 11/12`: even order and `11 n ≤ 6 (3δ − Δ)` ⇒ (Class 1 ⇔ no `Δ`-overfull subgraph). |
| `OneFactor.lineGraph_colorable_of_isRegular67` | **Chetwynd–Hilton 1985.** A `d`-regular graph of even order `2n` with `12 n ≤ 7 d` (degree at least `6/7` of the order) is 1-factorizable. |
| `OneFactor.overfull_criterion67` | Plantholt's theorem with `c = 6/7`: even order and `12 n ≤ 7 (3δ − Δ)` ⇒ (Class 1 ⇔ no `Δ`-overfull subgraph). |

## The proofs

- [`Plantholt/`](Plantholt): Lemma 2.1 (`Basic`), matchings and colourings (`Tools`, with a
  Dirac-type perfect matching via Tutte in `Dirac`), deficiency counts (`Core`), the cases of the
  induction (`Cases`, `Cases2`, `Cases3`), preconditioning and Theorem 1.2 (`Main`). Seymour's
  theorem is replaced by counting deficiencies; no small-order classification is used.
- [`OneFactor/`](OneFactor), the 6/7 theorem (`Main67`): Chetwynd–Hilton's 1989 proof of their
  Theorem 1 with `p ≥ 0` — staircase matchings on a labelling of `X ∪ W` (`Stair`, `Label67`,
  `Label67b`), near 1-factors with a bound for each step (`Factors2`), and the core of their
  Theorem 5 coloured by adding its edges by rank with pivots (`CoreRank`, `Core67`). The pairs whose
  `x` is not left uncovered (at most half, `Pair67`) get an extra near 1-factor each, in place of
  the ordering step of the article that we could not verify (see `NOTES_CH.md`).
- [`OneFactor/`](OneFactor): pivots, Fournier's theorem and Chetwynd–Hilton's Lemma 1 from
  Vizing's adjacency lemma (`Pivot`); re-inserting a vertex of a regular graph (`Extend`); near
  1-factors through prescribed matchings (`Factors`); round-robin classes on labelled vertices in
  `ℤ_N` (`Labels`, `Classes`); the assembly (`Main`) and the criterion (`Plantholt`).
- [`Balanced/`](Balanced): partial edge colourings from line-graph colourings (`Bridge`), used to
  re-insert a vertex; it also contains equitable strong colourings (Rudašová–Soták 2008,
  Theorem 3.1), which are not among the compared statements.
- [`NOTES_CH.md`](NOTES_CH.md): the plan, and why the constant of Chetwynd–Hilton's Theorem 2 is not
  claimed (we could not reconstruct a justification for one step of their proof of Theorem 1).

## Checks

Lean `v4.35.0-rc3`, Mathlib `c55e6e786f49471c72fbddbec5415808896aec1e`, and the registered entry
PALOMAR-2026-11-04-000009 v2
([jtraverso/overfull-critical-graphs](https://github.com/jtraverso/overfull-critical-graphs) @
`b85da9a`) as a pinned dependency:

```
lake exe cache get
lake build
```

No `sorry`; the theorems depend only on `propext`, `Classical.choice` and `Quot.sound`; the
elaborated statements and definitions of `PlantholtChallenge` and `PlantholtSolution` are identical.

The Lean development was written by Claude Opus 5.5 (Anthropic) under the author's direction (see
`formalization.yaml`). No independent human review of the formalization is claimed.
