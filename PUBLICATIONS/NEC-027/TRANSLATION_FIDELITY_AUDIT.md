# NEC-027 Translation Fidelity Audit

**Audit baseline:** Russian source version 0.3.80  
**Source repository:** `NECCORE/NEC`  
**Source path:** `docs/NEC-027_INEVITABILITY_SEMANTICS_RU.md`  
**Source blob:** `7f514897a4630f2b4c203a0dc1fbe8c2d9246117`  
**Publication repository:** `NECCORE/NEC-Research`, branch `main`  
**Status:** IN PROGRESS — NOT A TRANSLATION CERTIFICATION; counterexample restoration recorded 2026-12-03

## 1. Audit method and limits

The audit compares the Russian source against all fourteen English working parts and the assembled review document. Checks include section coverage and order, definitions, quantifiers, domains, hypotheses, theorem and corollary statements, proof steps, countermodels, negative qualifications, and editorial exclusions.

A structural match, automated comparison, or internal mathematical check is not independent translation review. Findings are classified as:

- **Confirmed editorial/translation defect:** a concrete mismatch is visible in the source and target text.
- **Potential semantic discrepancy:** wording may alter mathematical scope and requires further analysis.
- **Source/mathematical question:** the translation appears faithful, but the underlying mathematical claim needs separate verification.

No unresolved mathematical issue is silently repaired in the translation. Changes are limited to confirmed editorial defects and are recorded below.

## 2. Confirmed findings

### TF-001 — Section heading misclassified as a theorem heading

**Classification:** Confirmed editorial defect; no mathematical statement changed.  
**Locations:**
- Source: Section 3.5.24, heading “Эффективная Presburger-определимость для плоских систем”; immediately followed by Definition 3.5.24 and Theorem 3.5.24.
- English Part 08: the section heading was incorrectly rendered as “Theorem 3.5.24”, followed by Definition 3.5.24 and the actual theorem statement.
- Assembled review : same defect.

**Effect:** The English text presented the subsection title as an additional theorem heading, creating a misleading duplicate theorem label and obscuring the source hierarchy.

**Correction:** The heading is now “3.5.24. Effective Presburger-definability for flat systems” in Part 08 and in the assembled review document The following Definition 3.5.24 and Theorem 3.5.24 remain in their original roles.

**Verification commits:**
- Part 08: `cc64f07680accbbc07a7f50148a5b8b710663a18`
- Assembled : `a0a199bded1edd2884d6df2f1ee97bd3adf57ef6`

### TF-002 — Part 13 translation-record scope was underspecified

**Classification:** Confirmed editorial/documentation defect; mathematical content unchanged.

The Part 13 translation record described the material as “Sections 9–10 and source Subsection 10.1” without explaining that the source Subsection 10.1 had been editorially expanded into English subsections 10.1–10.3, with the subsequent source history-inclusion condition renumbered as 10.4.

**Correction:** The translation record now explicitly states that Sections 9–10 were translated from source version 0.3.77 and that source Subsection 10.1 is presented as editorial Subsections 10.1–10.3 plus 10.4 in this edition.

**Verification commit:** Part 13: `e3d225aba6ed76f123ec0020cc57b8cfea94be9c`.

### TF-003 — Unstated qualification added to the Part 07 summary table

**Classification:** Confirmed scope discrepancy in translation; corrected.

The Russian row for fixed coordinate resets states that the reachability set is effectively semilinear and refers to Theorems 3.5.11–3.5.13 under their assumptions. The English table had added the phrase “subject to the corrected proof construction.” That qualification is not present in the source and could make the theorem's scope appear more conditional than the canonical text states.

**Correction:** The added phrase was removed. The row now states “Effectively semilinear,” matching the source table. The separate review qualification continues to identify Theorem 3.5.17 as a review obligation; the correction does not imply independent peer review.

**Verification commits:** Part 07: `a92215bd484a2f0ae22f8b7db036cc680d607955`; assembled : `aa6d8dcbdb6a0f3020196119bbd771e4a50536de`.

**Follow-up clarification:** A later review found that the earlier translation-record wording could be read as saying that the entire source Subsection 10.1 had simply been renumbered 10.4. That was imprecise. The record now states precisely that the three cases within source Subsection 10.1 are separated as editorial 10.1–10.3, while the subsequent history-inclusion condition from that same source subsection is editorial 10.4. This is a clarification of the editorial mapping, not a change to the mathematical text.  
**Verification commit:** Part 13: `e404cbd2b11133d8c54d5209c2ee353d5255ebb7`.

### TF-004 — Publication-scope omission in Section 10 is now explicitly recorded

**Classification:** Intentional editorial omission; substantive limitation retained.

The Russian source Section 10 names the implemented finite-check functions `compare_transition_coverage` and `inevitable_eventually_with_coverage`, then states that the check compares only the two supplied finite relations and does not prove completeness relative to reality or an external subject theory. The English publication edition omits the internal function identifiers, consistent with the dossier's boundary against publishing internal implementation material, but retains the substantive finite-check limitation.

**Action:** The Part 13 translation record now explicitly records this omission and confirms that the limitation remains in the English text. This makes the publication boundary auditable rather than silently dropping source material.

**Verification commit:** Part 13: `3ca6bbac93136a9389bcc0f9356903d8f2efc877`.

## 3. Scope checks completed so far

- The canonical Russian source fetched from `NECCORE/NEC` has the expected blob SHA and version 0.3.80.
- All fourteen translation parts were fetched from `NECCORE/NEC-Research` on `main`; the assembled  and existing content/attribution audit were also retrieved.
- Sections 1–2 were directly compared against the current Russian source. The inspected English wording preserves the distinction between immediate-transition necessity and outcome inevitability, the transition-system tuple, finite/infinite histories, maximal histories, and the role of the horizon. Part 01 records that its initial translation was made from source version 0.3.77 and reconciled to baseline 0.3.80; the inspected current text matches the corresponding source passage in substance.
- The current English rendering of Corollary 3.5.13 explicitly uses relative Presburger-definability in the state space and states the equivalence with ambient Presburger-definability when the state space itself is Presburger-definable. This matches the corrected source passage inspected in version 0.3.80.
- The current English rendering of Theorem 3.5.17 includes the corrected fixed coordinate-reset statement and its stated scope. Full proof-level bilingual verification remains open.
- Part 07 distinguishes finite-control VASS from VAS without control states and assigns the two-dimensional/three-dimensional boundary to VASS and the five-dimensional/six-dimensional boundary to VAS. The source and the selected primary-reference audit support this distinction at the stated level. The full comparison table and every application of these results remain open.
- Part 12 retains the finite-state MaxInev criterion, including both the no-dead-end condition on avoiding-reachable states and the absence of a cycle in the induced avoiding subgraph. The source implementation paths, API names, and test details are intentionally excluded from the publication translation.
- Part 13 retains the separate non-emptiness condition for infinite histories and the distinction between edge coverage and inclusion of maximal-history classes.

These are scoped observations, not a complete sentence-by-sentence certification.

### Additional comparison coverage

- Parts 02–05 were compared against the corresponding source definitions and results in Sections 3.1–3.5.13, including the finite-horizon versus maximal-history distinction, outcome functions, state-set representability, prefix-topology criterion, effective openness, the finite observation bound, the finite-source reachability equality, and the relative Presburger criterion. No confirmed translation defect was identified in the inspected statements and proof passages.
- Part 06 was compared against source Theorems 3.5.14–3.5.17. The assumptions on nonnegative increments, finite modular guards, and fixed coordinate resets, as well as the finite-automaton constructions and their scope limitations, were preserved in the inspected text. No confirmed translation defect was identified.
- Part 07's dimensional boundary table was compared with the source table. The unsupported additional qualification on fixed coordinate resets was removed from both Part 07 and the assembled  (TF-003).
- Parts 09–10 were spot-compared against source Theorems 3.5.26–3.5.30. The inspected statements preserve the distinctions between point membership and Presburger-definability, hierarchical zero tests, HIRPN reset arcs, HIRcTPN transfer arcs, and the transfer-destination restriction. Full proof-level verification remains open.
- Part 11 was compared against source Sections 4–8. The event/process definitions, countermodels, model-relative quantification, avoidance distinctions, and almost-sure versus structural inevitability distinction were preserved in the inspected passages.
- Part 13 was compared against source Sections 9–10. The open formalization status, exact/conservative/incomplete coverage cases, non-emptiness condition for infinite histories, and history-inclusion hypotheses are preserved. The internal function identifiers omitted from the publication edition are now explicitly recorded (TF-004).
- Part 14 was compared against source Sections 13–14. The generalized omission of internal axiom and document identifiers is recorded; Section 14 remains excluded as an internal checklist. The additional Theorem 3.5.26 cross-reference is recorded as editorial clarification (TF-005).

These comparisons are targeted and do not yet constitute a complete line-by-line review of every sentence, formula, and proof in all fourteen parts.

- Part 04 was directly compared with source Theorem 3.5.9 and Counterexample 3.5.10 (source Section 3.5, version 0.3.80). The inspected text preserves all three theorem assumptions, the finite-branching/compactness argument, the promised-totality qualification for finding the finite observation bound, the reachability-based membership argument, and the listed limitations. Counterexample 3.5.10 preserves the Presburger transition relation, the two maximal histories, the first-transition outcome assignment, the negative-history state set, and the ultimately-periodic argument excluding Presburger-definability. No confirmed translation defect was identified in these inspected passages. This is a scoped comparison, not an independent proof certification.
- Part 12 was re-compared with source Section 12. Definition 12.1, both directions of Theorem 12.2, the finite-graph non-emptiness argument, the post-target-cycle counterexample, and the ranking-certificate conditions are preserved in the inspected text. Implementation-specific source material is excluded consistently with the publication boundary. No confirmed translation defect was identified in these passages. This comparison does not certify the mathematical theorem independently.

- Part 05 was compared against source Theorem 3.5.11, Corollaries 3.5.12–3.5.13, and the intervening relative Presburger-definability definition in source version 0.3.80. The finite prefix cut, sets $H_N^-$, $F_N^-$ and $B_N^-$, zero-length reachability convention, exact complement identity, both proof directions, constructive extension to a maximal history, and the no-dependent-choice qualification are retained. The fixed-instance versus uniform-reduction distinction, exceptional finite set $C_N$, sufficient computable path bound, finite boundary-query reduction, relative complement domain, and both directions of the corrected relative Presburger criterion are present. **Correction to the earlier audit:** the halting-problem counterexample was incorrectly described as present in the English text; it was in fact absent from Part 05 and the assembled  on the inspected main branch. It has now been restored from source lines 498–521 in both files. The English rendering is present in the updated files, but its complete sentence-by-sentence translation review and independent mathematical review remain open.
- Part 06 was compared against source Theorems 3.5.14–3.5.15, Corollary 3.5.16, and Theorem 3.5.17. The state-space and rule assumptions, nonnegative fixed increments, common finite modulus and residue guards, finite-control expansion, weighted-automaton/Parikh-image arguments, the $m=1$ special case, and the coordinate-wise last-reset construction are preserved. The initial $N/W$ mode choice, reset transition alternatives, accepting-state conditions, exactness in both directions, and scope limitations in Theorem 3.5.17 were inspected. No confirmed translation defect was identified in these passages. These are fidelity findings only; they do not replace independent mathematical verification.

- Part 07 was compared with source Sections 3.5.18–3.5.21. The distinction between VAS and finite-control VASS dimensional boundaries, the exact threshold-plus-signed-update encoding, the separation of positive thresholds from zero tests, the limits on transferring reachability results to $E_r$, and the qualifications in the summary table are preserved in the inspected text. The table's previously corrected fixed-coordinate-reset row remains aligned with the source. The translation itself explicitly marks Sections 3.5.20–3.5.21 provisional pending review of Theorem 3.5.23. No confirmed translation defect was identified in these passages.
- Part 08 was compared with source Theorems 3.5.22–3.5.25. The finite counter abstraction for nonnegative increments, the VASS-to-$E_r$ construction, the flat-system reachability formulation, and the Petri-net encoding of signed-increment systems preserve the inspected source assumptions, constructions, equations, conclusions, and scope limitations. The distinction between decidability of membership and Presburger-definability is retained. No confirmed translation defect was identified in the inspected passages. This is not an independent verification of the mathematical proofs or of the cited external algorithms.

- Parts 09–10 received an expanded comparison against source Theorems 3.5.26–3.5.30. The inspected text preserves the universal non-decidability claim and its first-transition reduction (3.5.26); the separate positive VAS-reducible membership result and the distinction between membership decidability and semilinearity testing (3.5.27); the hierarchical zero-test model and its scope (3.5.28); the HIRPN reset-arc hierarchy and exact-reachability encoding (3.5.29); and the HIRcTPN transfer semantics, destination restriction, and finite-source encoding (3.5.30). The distinctions between reset, transfer, inhibitor, and ordinary arcs are retained. No confirmed translation defect was identified in the inspected statements and constructions. The cited external theorem statements and their mathematical applicability remain separate proof/reference-review obligations.

### TF-005 — Explicit cross-reference added in Part 14 is editorial, not literal source text

**Classification:** Documented editorial clarification; no contradiction identified.

Source Section 13 states that a general decision algorithm for arbitrary infinite models is not established. The English edition adds an explicit reference to Theorem 3.5.26, which proves non-existence of a single membership algorithm for the narrower, formally specified class of arbitrary computable finitely branching systems with a total first-transition outcome function. The added sentence is consistent with the theorem elsewhere in the same source, but is not a literal translation of Section 13.

**Action:** Part 14's translation record now identifies this as an editorial clarification and states its exact logical scope.

**Verification commit:** Part 14: `878a4afd7234b24e12ddcab7ce517af8cb62ad01`.

## 4. Corrective finding — TF-006: omitted halting-problem counterexample restored

**Classification:** Confirmed translation/assembly omission; correction applied; review still open.

The prior paragraph in this audit incorrectly stated that the counterexample was present in the English text. Direct inspection of the current source and target files showed that this statement was false. The Russian source version 0.3.80 contains the complete counterexample at lines 498–521. It was missing after the sentence promising the counterexample in both Part 05 and the assembled English .

On 2026-12-03 the complete English rendering was inserted into both files. The assembled  was raised to version 0.1.2. The restored passage includes the state encoding, transition relation, outcome-function definition, the sets $F_N^-$, $B_N^-$ and $C_N$, the two Presburger descriptions of the cone, and the reduction to the halting problem.

**Verification boundary:** presence and structural correspondence were checked. A complete independent translation review and independent mathematical verification have not been completed. The previously supplied PDF 0.1.1 remains uncorrected and must not be used as the current publication candidate.


### TF-007 — Source-section order restored

**Classification:** Confirmed editorial assembly defect; corrected.

The assembled Markdown previously placed source Section 12 before source Sections 9–10 because translation-part numbering did not follow source-section order. The assembled  has been reordered to present Sections 9–10, the Section 11 exclusion notice, Section 12, its publication-boundary notice, and Section 13 in source order. The PDF 0.1.1 already showed Sections 9–10 before Section 12; this correction brings the Markdown assembly into alignment with the source and that PDF structure.

**Verification:** all fourteen translation bodies were checked for verbatim presence in the assembled  after reordering. The order is Parts 01–11, 13, 12, 14, corresponding to source-section order. No mathematical content was changed by this reordering.


### TF-008 — Escaped line-break sequences in the restored counterexample

**Classification:** Confirmed Markdown/typesetting defect; corrected in both source and assembled English files.

The first insertion of the restored counterexample used literal backslash-n sequences instead of actual Markdown line breaks. A first cleanup pass was too broad and altered LaTeX commands beginning with `\\n` in the same two files. Both files were therefore restored from their pre-cleanup Git revisions, the counterexample was reinserted with real line breaks, and the original LaTeX commands were preserved. A follow-up inspection confirms that paragraph and list boundaries are real Markdown line breaks and mathematical commands such as `\\ne` and `\\not` remain intact.

**Final verification commits:** Part 05 `25022740f79696dd8e9f6265cd3725fdff108b0d`; assembled  `a1cb8a33d10e098d74b7c030d9ed8ce29d7cf524`.

## 5. Remaining work

The assembly-integrity check was repeated after the counterexample restoration and section-order correction. All fourteen translation bodies are present verbatim in the assembled review document The publication body follows source-section order, which is not identical to numeric part-file order: Part 13 (source Sections 9–10) precedes Part 12 (source Section 12), and Part 14 (source Section 13) follows. This confirms body inclusion and intended source ordering, not sentence-by-sentence fidelity to the Russian source.

- [ ] Complete sentence-by-sentence bilingual comparison of Parts 02–14, including every displayed formula and proof transition.
- [x] Verify the assembled review document against all 14 current translation parts. Each part identifies source version 0.3.80 and the approved source blob; all fourteen substantive bodies were found verbatim in the assembled review document Assembly order follows source-section order: Parts 01–11, then Part 13 (source Sections 9–10), then Part 12 (source Section 12), then Part 14 (source Section 13). This verifies body inclusion and assembly order, not sentence-by-sentence fidelity to the Russian source.
- [ ] Compare every row and qualification in the Part 07 table against the source and its cited primary references.
- [ ] Verify the corrected Corollary 3.5.13 and Theorem 3.5.17 line by line, including all hypotheses, domains, complements, and proof directions.
- [ ] Check all theorem numbering, cross-references, symbols, and notation after assembly.
- [ ] Record each new finding with exact source and target locations and a clear classification.
- [ ] Obtain an independent human translation review before treating the English text as publication-ready.

## 6. Publication boundary

This audit does not certify the mathematical correctness of NEC-027, does not constitute independent peer review, does not provide legal clearance, and does not approve the English translation for release. Repository visibility remains a separate decision of the project owner. The publication repository must remain private unless the owner explicitly changes its visibility.
