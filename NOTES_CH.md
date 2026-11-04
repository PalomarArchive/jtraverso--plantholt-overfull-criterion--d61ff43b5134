# Chetwynd–Hilton 1989 (*1-factorizing regular graphs of high degree — an improved bound*)

Plantholt 2004 (Thm 1.2, formalized in `Plantholt/`) takes a constant `c* ≥ 3/4` such that every
regular graph of even order `n` and degree `≥ c* n` is 1-factorizable (`RegularOneFactorable c*`).
CH 1989 Thm 2 gives `c* = (√7 − 1)/2 ≈ 0.823`; here `c* = 11/12` is proved.

## Audit of the CH 1989 proof (Theorem 1)

Structure: `w, v*` with `p̄` common non-neighbours; `W = V − N[w]` (core of `G − w`); `X` = `s`
non-neighbours of `v*` in `N(w)`; maximal matching `M₀` of `H = G[(X ∪ W) − v*]`, labels
`L = {l_i}`, `R = {r_j}`; staircase matchings `M_i⁺` (formula: `l_a l_b ↦ a + b − t`,
`l_j r_k ↦ j − k` for `k < j`; proper and covering, checked); near 1-factors `F_k` by Dirac;
core of the rest of the form of Theorem 5; Lemma 1 to re-insert `v*`.

**Step we could not verify:** "We may moreover suppose that `x_j` comes before `w_j` in the list
`(r_m, …, r_t, l_1, …, l_m)` for `j ≤ s − 1`." The list is nested (pair `i` has `r_i` on the left,
`l_i` on the right, symmetric about the unmatched block), so the ordering is a ballot condition on
pair types. With `a` pairs `XX`, `b` pairs `WW`, `c` pairs `XW`, `e` pairs `WP`, `f` pairs `XP`, the
best nesting needs `a − b ≤ c + e + 1` and `b − a ≤ c + f + 1`. Neither follows from the stated
choices: `2(a − b) = e + u_W − f − u_X`, with `u_X, u_W` unmatched. The claim may need a cleverer
`M₀` or an extra argument that we could not reconstruct.

## Plan: CH-type theorem with `c* = 11/12` (avoids the gap)

**Theorem.** `G` `d`-regular of even order `2n`, `6d ≥ 11n − 4` ⇒ `χ′(G) = d`.

Proof (same architecture, simpler matchings):
1. `w` any vertex, `W = V − N[w]`, `|W| = r = 2n − 1 − d`; `v* ≠ w` any vertex.
   `X := N(w) − N[v*]`, `Y := W ∩ N(v*)`: `|X| = |Y| =: s'` (both cases `v* ∈ W`, `v* ∈ N(w)`).
   `P := W − N[v*]`. `H* := G − w` induced on `{v*} ∪ X ∪ W`.
2. Round robin on `ℤ_N`, `N = 4s' + 2|P| + 1` (odd): class `k` = pairs `{p, q}` with
   `p + q = 2k`, missing `k`. Labels: `v* ↦ 0`, `x_i ↦ 2i − 1`, `y_i ↦ 4i − 2`, `P ↦ 4s' + j`.
   The class of `v* y_i` is `λ(x_i)` and misses `x_i`; a class `k ∉ λ(X)` has no `G`-edge at `v*`.
3. Near 1-factors `F_k` (`k ∈ ℤ_N`) of `G − w`, edge-disjoint, `F_k ⊇` (class `k` ∩ `E(H*)`) minus
   earlier `F`'s, missing `x_i` if `k = λ(x_i)`, else `v*`: Dirac/Tutte matching of
   `G_{k−1} − V(M_k) − m_k`, using `d − n ≥ N + r ≥ k + |M_k|`.
4. `G₁ = (G − w − v*) − ∪F`: `Δ ≤ d − N`, the vertices of degree `d − N` lie in `X ∪ W`, all
   `H*`-edges were removed ⇒ independent ⇒ `(d − N)`-colourable (Fournier, via VAL pivots).
5. Add `F_k` missing `v*` (perfect matchings of `G − w − v*`): `d − |λ(X)|` colours. Re-insert `v*`
   (no neighbour of full degree; pivot lemma). Add `F_k`, `k ∈ λ(X)`: `d` colours on `G − w`.
6. Every colour misses exactly one vertex of `G − w` (count), so the edges at `w` extend.

Tools: `Overfull.val` (pivot lemma), `Plantholt.exists_matchingOn` (Dirac), `colorable_succ_of_matching`.

## Status (2026-11-04)

Formalized (commit 3b8cc31, axioms standard, no sorry):
* `OneFactor.colorable_of_regular`: `d`-regular on `2n` vertices with `11 n ≤ 6 d` ⇒ `d`-edge-colourable.
* `OneFactor.regularOneFactorable : Plantholt.RegularOneFactorable (11/12)`.
* `OneFactor.overfull_criterion`: even order, `11 n ≤ 6 (3δ − Δ)` ⇒ (Class 1 ↔ no `Δ`-overfull subgraph).

Modules: `Pivot` (VAL pivot lemma, Fournier, Lemma 1), `Extend` (re-inserting `w`), `Factors`
(near 1-factors through prescribed matchings, Tutte), `Labels`, `Classes` (round robin in `ℤ_N`),
`Sup`, `Main`, `Plantholt`.

## The 6/7 theorem (Chetwynd–Hilton 1985) via Theorem 1 of 1989

Theorem 1 of 1989 needs `3d − 5n + p + 1 ≥ 0` (order `2n`, `p ≥ 0`); for `7d ≥ 12n` this holds with
`p = 0`, so neither Lemma 3 nor the choice of `w, v*` is needed.
* Staircase: edge `l_a l_b` ↦ index `a + b − t`, edge `l_j r_k` (`k < j`) ↦ `j − k`; each index class
  is a matching, indices lie in `1..q`, the class `i` covers at most `2 (q + 2 − i)` vertices
  (`Stair`). In the class of `v* y`, a right vertex `x` is uncovered if `y` is on the left, or if
  `y` is on the right with a smaller index.
* Orientation of the maximal matching `M₀` by the priority `X < P < Y` and indices with unmatched
  `Y` first and unmatched `X` last (`Label67`): then all `y` on the left or unmatched pair well with
  all `x` on the right, and at most half of `Y` (the right ends of `YY` edges) and half of `X` (the
  left ends of `XX` edges) are outside these sets. A bijection `Y → X` therefore has at most `|Y|/2`
  bad pairs (`Pair67`).
* Each bad pair `(y, x)` gets its own near 1-factor through `v* y` missing `x`. Step `k` of the
  Dirac/Tutte argument needs `k + |M_k| ≤ d − n − 1`: the staircase needs `3d ≥ 5n + 1`, the extra
  steps `7d ≥ 12n − 1`.
* The edges left inside `H` are right–right, `l r` with `idx l < idx r`, or edges of `M₀`; adding them
  in this order (matching edges last, by index) keeps a pivot without full neighbours (`Core67`).
