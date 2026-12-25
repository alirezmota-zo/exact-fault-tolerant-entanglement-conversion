# Formal verification and written proof scope

Exact 30-page manuscript: `Arithmetic-Obstructions-to-Exact-Fault-Tolerant-Local-Entanglement-Conversion.pdf`, SHA-256 `1f75691a322d40b44005614f491eb7230c5015855b7502765bdb8452da13a031`.

Curated public reproduction archive: `Exact-Fault-Tolerant-Entanglement-Conversion-Reproduction.zip`, SHA-256 `407502a9eda173036f26d7e0ea3eabf8f2b39216a537aef5c7baf8b1f1a5196e`. Its internal SHA-256 manifest and CRCs were checked. The PDF and TeX are the exact final editorial revision of the reviewed manuscript; the editorial changes remove historical-priority phrasing and add the independent-researcher footnote to the byline, with mathematics and citations unchanged. Checked Lean sources/logs are byte-identical to the reviewed private archive. Only private process wording was removed from supplemental notes, replay locations made configurable, and old process scope notes replaced with a publication-facing scope. It includes original TeX fragments, relevant written proof-development notes, selected Lean modules, logs and replay scripts. The PDF is the authoritative final text; older proof notes are an archival development record and may contain explicitly superseded steps.

## What was mechanically checked

Lean 4.34.1, pinned Mathlib commit `d13f23b723b8a846827a245b89c10fc7d3f11612`. Forty unique Lean modules passed strict elaboration (`-DwarningAsError=true`) and native kernel replay (`leanchecker -v`) on clean source copies with the following dependency receipts:

- `verification/fresh-36/`: 36-module source-only closure. Exact primitive and common-monomial rigidity, finite-place norms and arithmetic laws, rectangular norm bounds, shear convexity, exact signed-twirl and residual PSD/product-projector identities, orthogonal integral matrices and cut-minor identities, actual anticommuting dilation and flag-block algebra, subring Bézout and quadratic gate-budget inequalities, anti-Pauli projection algebra.
- `verification/fresh-invariant/`: standalone exact concrete split-rational tensor norms, matrix-pencil determinants, cut minor gcds and weighted integer instrument identity.
- `verification/fresh-dyadic-decision/`: one additive module and its existing quadratic-norm dependency, checking dyadic conjugate averaging, finite feasibility averaging/monotonicity, rank-two coefficient formulas and examples, and the absolute quadratic-norm optimality-gap bound.
- `verification/fresh-bipartite-catalyst/`: standalone actual Kronecker determinant/Gram-trace identities, integer Nielsen measurement completeness, mixed-parity scalar inequalities.
- `verification/fresh-maximal-field/`: standalone finite projector Bézout inverse-membership implication, complex norm of `1−ω`, exact real-unit identity and phase-kickback eigenvector identity.

The clean receipts give 36+1+1+1+1 unique modules; the dyadic replay recompiles its one pre-existing dependency and is not double-counted. Each closure has strict/native logs, a SHA-256 manifest and a replay script. The only supplied axiom inventories are ordinary mathematical axioms on the checked declarations; no unchecked placeholder is asserted as a passing proof.

## What remains written

The complete physical stabilizer circuit and adaptive branch semantics, dyadic-face Smith-normal-form decision assembly, general number-field product-formula gate-budget law, catalyst-stable complexity theorems, arbitrary-K-target maximal-source criterion, complete physical instrument assembly, and remaining optimization/asymptotic theorems are written mathematical proofs, independently critiqued but **not end-to-end machine-checked**. Standard external results, including exact synthesis, teleportation and number-theoretic facts, are cited rather than reproved. The paper is an unrefereed preprint, not a claim of a fully automated proof of all statements.
