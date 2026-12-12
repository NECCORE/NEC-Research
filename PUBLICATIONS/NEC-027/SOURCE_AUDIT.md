# NEC-027 Source Audit

## Audit identity

- **Source document:** NEC-027_INEVITABILITY_SEMANTICS_RU.md
- **Source branch:** main
- **Source version inspected:** 0.3.80
- **Source Git blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117
- **Source status stated by its author:** working normative semantics; development and refinement continue
- **Audit status:** scope and dependency audit complete at preliminary level; theorem-by-theorem mathematical review in progress

## 1. Immediate conclusion

The source is a substantial working research document, not yet a release-ready independent paper. Its own status is explicitly provisional, and its final section lists independent mathematical verification as an outstanding obligation.

The English edition must not be described as complete, fully verified, peer-reviewed, or final. A preliminary working  may be exposed for external scrutiny after the current-tree and historical-disclosure checks are complete.

## 2. Publication boundary decisions

| Source material | Current disposition | Reason |
|---|---|---|
| Sections 1–8 | Candidate for translation and mathematical review | Core semantics, histories, outcomes, event/process, model-relative scope, avoidance, and probability distinctions |
| Section 9, Constraint Field | Translate as an open requirements contract, not a completed definition | The section lists semantic obligations but does not define the field completely |
| Section 10, transition-coverage and encoding completeness | Translate the mathematical contract; exclude implementation APIs and test details | Edge inclusion requires preservation of carrier, initial state, and terminal-state set for maximal-history transfer |
| Section 11, references to other NEC documents | Exclude internal cross-references | These documents are outside the approved publication boundary and are not premises in the public edition |
| Section 12, finite reference implementation | Exclude implementation details | Source paths, APIs, implementation behavior, test counts, and engineering claims are not authorized for disclosure |
| Section 13, established/open claims | Rewrite narrowly or omit | Internal axiom systems and other NEC versions are outside scope; claims require independent qualification |
| Section 14, research obligations | Internal editorial checklist only | It is a work programme, not part of the mathematical result |

This disposition is an editorial assessment, not a claim that every candidate section is mathematically correct.

## 3. Internal dependencies requiring resolution

The source contains cross-references to other internal research documents. Those identifiers and dependencies are not part of the approved public paper and must not be carried into the English publication as unexplained premises.

These documents are not authorized for inclusion in NEC-Research. Every claim depending on them must be handled without disclosing them:

1. replace the dependency with a self-contained definition or proof inside the NEC-027 publication, where mathematically justified;
2. cite an independently accessible external primary source, but only where it supports the exact claim; or
3. mark the claim as unresolved and exclude it from the release candidate.

A numbered internal reference must not remain as an unexplained premise in the public edition.

## 4. Numbering history and resolution

The inspected historical source proceeded from Theorem 3.5.25 to Theorem 3.5.27. The gap was confirmed in the previously inspected branches and historical snapshots; the available history did not establish its origin. The editorial resolution is to renumber the five existing results formerly numbered 3.5.27–3.5.31 as 3.5.26–3.5.30. This is a numbering-only change: no result was reconstructed, inserted, deleted, or mathematically altered. All current source and publication references use the normalized numbering.

The source version must remain frozen for this translation. Any later change to the source blob requires an explicit decision whether to restart, amend, or version the translation.

## 5. Mathematical review findings to date

The current theorem-by-theorem status is maintained in MATHEMATICAL_REVIEW.md. Scoped checks have been completed for selected results through Theorem 3.5.30. Important findings include:

- Theorem 3.5.3: both directions of the state-set representability criterion checked under its stated definitions.
- Theorem 3.5.6: both directions of the history-tree/prefix-topology criterion checked under its stated construction.
- Theorems 3.5.7 and 3.5.9: checked with explicit qualifications concerning effective enumeration, maximal continuation, finite branching, and the totality promise.
- Theorems 3.5.11–3.5.12: checked as finite-boundary reachability reduction and a fixed-instance, non-uniform decidability equivalence.
- **Corollary 3.5.13: repaired in source version 0.3.80.** It now defines relative Presburger-definability in \(S\) and proves both directions using complements relative to \(S\) and finite exceptional sets. No Presburger-definability assumption on \(S\) is required.
- **Theorem 3.5.17: corrected in source version 0.3.77 and retained in 0.3.80.** The source proof now nondeterministically chooses between a no-reset mode and a reset-expected mode. The latter ignores all actions until the last reset is selected, so pre-reset increments cannot leak into the final weight. The earlier 0.3.76 defect and corrected construction are preserved in PROOF_REPAIR_3.5.17.md.
- Theorems 3.5.18–3.5.19: VAS/VASS dimension boundaries and two-counter zero-test undecidability checked against primary literature.
- Theorems 3.5.22–3.5.25: finite saturation abstraction, VASS-to-outcome reduction, flat relational counter systems, and the Petri-net encoding checked under their stated assumptions.
- Theorems 3.5.26–3.5.27: the halting reduction and the constructive Petri-net reachability solver checked.
- Theorems 3.5.28–3.5.30: hierarchical zero-test, HIRPN, and HIRcTPN definitions and reachability results checked against Bonnet and Akshay et al. The exact transfer-destination restriction is retained.
- Sections 4–8: event/process, local versus global inevitability, model-relative quantification, avoidance, and probability distinctions checked.
- Sections 9–10: Constraint Field obligations and transition/history coverage implications checked; the Constraint Field itself remains formally open.
- Section 11: internal cross-references excluded.
- Section 12: Definition 12.1 and Theorem 12.2 checked for finite graphs; implementation material excluded.
- Section 13: established/open claims translated with internal axiom/version references generalized; Section 14 retained as an internal checklist. All implementation paths, APIs, test counts, and engineering details are excluded from the translation.

A VERIFIED* label denotes a scoped internal check under explicit assumptions. It does not mean independent peer review, certify unreviewed foundational definitions, validate external results beyond their exact hypotheses, or certify the complete NEC-027 document.

## 6. External reference verification

The following primary sources have been checked against the exact claims used:

1. **Guttenberg, Raskin, Esparza, CONCUR 2023**, “Geometry of Reachability Sets of Vector Addition Systems,” DOI 10.4230/LIPIcs.CONCUR.2023.6. The paper's Theorem 1.1 provides an effectively computable finite decomposition and derives a decision algorithm for semilinearity of VAS reachability sets. This supports the external algorithm used in Theorem 3.5.25; the NEC-specific Petri-net reduction was reviewed separately.
2. **Leroux and Sutre, CONCUR 2020**, “Reachability in Two-Dimensional Vector Addition Systems with States: One Test Is for Free,” DOI 10.4230/LIPIcs.CONCUR.2020.37. The introduction states that 2-VASS reachability sets are semilinear and that 3-VASS reachability sets are not semilinear in general; it also records undecidability for VASS with zero tests on both counters.
3. **Hopcroft and Pansiot, 1979**, “On the Reachability Problem for 5-Dimensional Vector Addition Systems,” DOI 10.1016/0304-3975(79)90041-0. This is the distinct VAS dimension-five/six boundary and must not be conflated with the VASS dimension-two/three boundary.
4. **Comon and Jurski, CAV 1998**, “Multiple Counters Automata, Safety Analysis and Presburger Arithmetic,” DOI 10.1007/BFb0028751. The flat relational counter-system result is stated as Theorem 1.4.3 in S. Demri's *Decidable Problems for Counter Systems*, Section 1.4.3. The NEC transition guards form a special case of the relational counter-system syntax.
5. **Leroux, LICS 2013**, “Presburger Vector Addition Systems,” DOI 10.1109/LICS.2013.7. The result states that VAS with Presburger-definable reachability sets are flatable, yielding effective finite path-scheme representations.
6. **Bonnet, 2012**, *Theory of Well Structured Transition Systems and Extended Vector Addition Systems*, Chapter 5, Definition 5.1 and Theorem 15 in Section 5.2.6. The thesis defines hierarchical zero tests and proves reachability decidability; it also identifies Reinhardt's original result.
7. **Akshay et al., CONCUR 2017**, “On Petri Nets with Hierarchical Special Arcs,” DOI 10.4230/LIPIcs.CONCUR.2017.40. Definitions 3.1–3.4, Lemma 4.1, and Theorem 4.2 establish the HIRPN and HIRcTPN conditions and reachability decidability.
6. **Minsky, 1967**, *Computation: Finite and Infinite Machines*. Two-counter machines with zero tests provide the classical undecidability basis.

External results support only the claims and model classes stated in their sources. They do not automatically validate the NEC-specific reductions.

## 7. Translation requirements

The English edition must be a faithful mathematical translation, not a summary. It must preserve every quantifier and domain, all hypotheses and side conditions, finite versus infinite history distinctions, proof steps, counterexamples, non-claims, limitations, and reference attribution.

Editorial redactions must be recorded. No implementation path, private API, internal document content, or unrelated research result may be carried into the English edition.

## 8. Current release blockers

- [x] Resolve the historical numbering gap by renumbering the existing results 3.5.27–3.5.31 as 3.5.26–3.5.30; no missing result was reconstructed.
- [x] Repair Corollary 3.5.13 using relative Presburger-definability in S; both directions checked in MATHEMATICAL_REVIEW.md.
- [x] Replace the defective source proof of Theorem 3.5.17 with the corrected construction and proof in source version 0.3.77.
- [x] Initial mathematical review of Sections 3.5.18–3.5.30 completed, including the explicit VAS/VASS, flatness, Petri-net, hierarchy, and transfer-destination assumptions; independent review remains pending.
- [x] Initial review of Sections 4–8 and the finite-state criterion in Section 12 completed; independent review remains pending.
- [x] Sections 9–10 reviewed and translated as self-contained requirements/coverage material; Section 11 internal references excluded.
- [x] Publication treatment decided for Sections 9–14: Sections 9–10 translated as requirements/coverage material, Section 11 excluded, Section 12 mathematical content only, Section 13 scope-limited, Section 14 internal.
- [x] Assemble the fourteen working translation parts into a clearly labelled preliminary review document.
- [x] Add a reviewer guide and clarify that starred ledger entries are scoped internal checks only.
- [ ] Complete the current-tree and metadata disclosure audit.
- [ ] Complete the reachable-history and historical-reference audit before changing visibility.
- [ ] Complete independent review of the translation and proofs before final scientific publication.
- [ ] Obtain explicit owner approval for repository visibility and a separate decision on licensing.

## 9. What this audit is not

This file is not a proof that NEC-027 is correct, not a completed translation, not an independent peer-review certificate, and not permission to disclose material outside the approved NEC-027 publication scope.
