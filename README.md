# Arithmetic obstructions to exact fault-tolerant local entanglement conversion

**Revision of 26 December 2026.** The finite-gate decision theorem distinguishes [Vidal’s bipartite success bound](https://arxiv.org/abs/quant-ph/9902033), the continuous permutation LP for the weighted GHZ family and the exact dyadic-face condition. The complete decision insert is in the reproduction archive.

**Ali Reza Motavalli** · Independent researcher · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X)

Unrefereed preprint, 26 December 2026. [Read the paper (PDF)](Arithmetic-Obstructions-to-Exact-Fault-Tolerant-Local-Entanglement-Conversion.pdf). [Reproduction archive](Exact-Fault-Tolerant-Entanglement-Conversion-Reproduction.zip).

Ordinary local entanglement conversion does not determine whether an exact transformation is attainable by a finite Clifford+T gate protocol. This paper studies exact heralded conversion, rather than approximate target preparation, with finite local circuits, measurements, clean ancillary workspace and classical feed-forward.

## Main results

- **Weighted GHZ conversion.** For positive rational weighted GHZ states, a rational LP gives the continuous-LOCC optimum and the finite Clifford+T success supremum. Exact attainment is equivalent to a dyadic optimal-face feasibility problem, decidable using rational LP and integer Smith normal form. When the optimum is unattainable, fixed-instance worst-case T count grows as Θ(log(1/δ)) for a success probability within δ of the optimum, with the target ray exact on success.
- **All-place gate-budget inequalities.** Homogeneous polynomial invariants and the product formula give prime obstructions, successful-branch T-count lower bounds and finite-cap failure bounds for specified full-rank coefficient-field states. Explicit examples distinguish these obstructions from ordinary Schmidt and integral Smith data.
- **Maximally entangled bipartite sources.** For target rays over the Clifford+T coefficient field, deterministic exact conversion from the computational Bell source, or a gate-accessible maximally entangled source, is characterized by integrality of the normalized target projector in the dyadic gate ring. The criterion persists under exact product return of the specified CM catalysts; the paper gives an outside-field phase-kickback example delimiting its scope. It is not a deterministic criterion for arbitrary nonmaximally entangled sources.
- **Sharp examples.** The paper gives matching total-gate and T-only bounds for specified same-local-unitary multipartite families and bipartite Bell dilution, including the stated catalyst model. The constructions use known exact synthesis and repeat-until-success methods. Appendices develop the related rational-projective prime-sensitive Pareto and bounded-content decision problems.

## Reproducibility and limitations

The PDF is the authoritative manuscript. `Paper.tex` is its unchanged main source; the included TeX fragments, proof notes, Lean sources and replay receipts are inside the reproduction ZIP. The supplemental mathematical notes are retained to reproduce the claims; where earlier derivations give weaker or superseded bounds, the final manuscript is authoritative. The selected formal proof modules use Lean 4.34.1 and pinned Mathlib; replay scripts accept a configurable `LEAN_REPLAY_BASE` location as described in the archive. No compiler or external dependency binaries are bundled.

[VERIFICATION.md](VERIFICATION.md) distinguishes the 40 selected strict/native Lean modules from the written theorem proofs and external standard mathematical results. This preprint is not an assertion that complete circuit semantics, number-theoretic theorems or every manuscript result have been formalized end to end. [SHA256SUMS](SHA256SUMS) records the exact repository bytes.

## Author contribution and AI assistance

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies. OpenAI ChatGPT assisted with mathematical development, formalization, computation and drafting. Google Gemini assisted with mathematical critique and refinement. The paper is publicly proposed as an unrefereed, AI-assisted preprint; the AI critique is not conventional journal peer review.

## Citation and license

See [CITATION.cff](CITATION.cff). Original scholarly text and accompanying original proof sources are offered under [CC BY 4.0](LICENSE); external dependencies retain their own licenses.

## Revision record

OpenAI Codex assisted with the citation review, editing and typesetting of this revision. The [revision record](REVISION-2026-12-26.md) distinguishes these edits from the earlier proof checks. The original contribution disclosures remain in the manuscripts.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
