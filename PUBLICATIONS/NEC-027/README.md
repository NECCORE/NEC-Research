# NEC-027 Publication Dossier

## Publication identity

- **Title:** Inevitability Semantics
- **Document identifier:** NEC-027
- **Approved source language:** Russian
- **Publication language:** English
- **Source version inspected:** 0.3.80
- **Source Git blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117
- **Source branch inspected:** main
- **Publication status:** PRELIMINARY WORKING TRANSLATION 0.1.3 — NOT PEER-REVIEWED
- **Latest editorial correction:** 12 December 2026; restored the explicit edition marker, reconciled publication and licensing metadata, and corrected the release-status record against the supplied PDF.

## Purpose

Prepare a faithful English working edition of NEC-027 and invite independent mathematical examination before final publication. The edition must preserve the approved source's mathematical meaning, including definitions, theorem statements, proofs, assumptions, counterexamples, qualifications, and limitations.

## Non-negotiable boundaries

This dossier authorizes work only on NEC-027 and the minimum supporting material required to examine it independently.

It does not authorize importing other NEC documents, unpublished axioms, unrelated results, internal derivations, internal implementation material, source code, or private engineering architecture.

If NEC-027 depends on an unpublished result outside the approved scope, the dependency is a publication blocker until it is independently established within the publication or replaced by an appropriate independently accessible primary source.

## Working artifacts

- NEC-027_PRELIMINARY_REVIEW.md — canonical editable English review text, edition 0.1.3.
- NEC-027_PRELIMINARY_REVIEW_v0.1.3_LATEX.pdf — exact 41-page PDF mirrored from Zenodo record [10.5281/zenodo.25110158](https://doi.org/10.5281/zenodo.25110158); SHA-256 `7a2bb80ac762bf03f3ac26424e2e016c48e960d6e6b0ffa0eeffcdfe2dd2568d`; do not regenerate or modify this file.
- NEC-027_v0.1.3.tex — original release-candidate LaTeX source recovered from the build workspace. SHA-256 `dc50e3c68d4803ad0561ab8462869a2de619d9f8979bef190ccb0ab08695ef7e`. The archived XeLaTeX build log identifies this exact path as the input; its generated 41-page PDF is byte-identical to the Zenodo PDF.
- REVIEWER_GUIDE.md — instructions for independent reviewers.
- LICENSE_STATUS.md — current licensing status and owner decision.
- TRANSLATION_PART_01.md — Sections 1–2.
- TRANSLATION_PART_02.md — outcome definitions through Theorem 3.5.3.
- TRANSLATION_PART_03.md — Corollaries 3.5.4–3.5.5, Theorems 3.5.6–3.5.7, and Counterexample 3.5.8.
- TRANSLATION_PART_04.md — Theorem 3.5.9 and Counterexample 3.5.10.
- TRANSLATION_PART_05.md — Theorem 3.5.11 and Corollaries 3.5.12–3.5.13, including the corrected relative Presburger formulation from source 0.3.80.
- TRANSLATION_PART_06.md — Theorems 3.5.14–3.5.17, including the corrected source proof from version 0.3.77; the source baseline is 0.3.80.
- TRANSLATION_PART_07.md — Sections 3.5.18–3.5.21.
- TRANSLATION_PART_08.md — Theorems 3.5.22–3.5.25.
- TRANSLATION_PART_09.md — Theorems 3.5.26–3.5.27.
- TRANSLATION_PART_10.md — Theorems 3.5.28–3.5.30.
- TRANSLATION_PART_11.md — Sections 4–8.
- TRANSLATION_PART_12.md — Definition 12.1, Theorem 12.2, and the finite ranking certificate; Section 12 implementation details excluded.
- TRANSLATION_PART_13.md — Sections 9–10; Section 11 internal cross-references excluded.
- TRANSLATION_PART_14.md — Section 13, with internal references generalized; Section 14 remains internal.
- MATHEMATICAL_REVIEW.md — theorem-by-theorem review ledger, qualifications, and defects.
- PROOF_REPAIR_3.5.17.md — corrected finite-state construction integrated into source version 0.3.77 and retained in 0.3.80, preserving the 0.3.76 defect audit.
- SOURCE_CORRECTION_PROPOSAL.md — record of the implemented mathematical corrections and the completed theorem-number normalization.
- SOURCE_AUDIT.md — scope, dependency, and release audit.
- CONTENT_AND_ATTRIBUTION_AUDIT.md — scoped content inventory, primary-reference checks, third-party material review, and remaining translation-fidelity work.
- TRANSLATION_FIDELITY_AUDIT.md — ongoing bilingual audit ledger, confirmed editorial defects, corrections, and remaining sentence-by-sentence review obligations.

## Current mathematical status

The review is ongoing. The assembled Markdown is version 0.1.3. The complete counterexample to the uniformity of the reverse reduction, present in Russian source 0.3.80 but absent from the previous English assembly, has been restored in Part 05 and the assembled document. The assembly now follows source-section order, and all fourteen translation bodies were checked for presence. These corrections do not constitute a complete translation certification. Several individual results in Sections 3.1–3.5.30 have scoped internal mathematical checks recorded as VERIFIED*. This is not a blanket certification of the document. Sections 4–8 and the finite-state criterion in Section 12 have received scoped mathematical checks. Sections 9–10 have been translated as an open formalization contract and a finite coverage condition. Section 11 internal cross-references are excluded from the publication edition.

The two previously identified mathematical source defects have been corrected, and the historical theorem-numbering gap has been normalized:

1. **Corollary 3.5.13:** corrected in canonical source version 0.3.80 by defining relative Presburger-definability in S. Both directions are checked in MATHEMATICAL_REVIEW.md. The source also proves equivalence with ambient Presburger-definability whenever S is itself Presburger-definable.
2. **Theorem 3.5.17:** the source proof defect was corrected in canonical source version 0.3.77. The corrected finite-state construction is recorded in PROOF_REPAIR_3.5.17.md; the historical 0.3.76 defect remains in the audit record and is no longer an open source blocker.

The historical source numbering jumped from Theorem 3.5.25 to Theorem 3.5.27. The current source resolves that discontinuity by renumbering the five existing results formerly numbered 3.5.27–3.5.31 as 3.5.26–3.5.30. The available history did not establish the origin of the gap, so no missing theorem was reconstructed. The change is editorial only: mathematical statements, assumptions, proofs, and scope are unchanged. All 14 translation parts and the review and release documents use the normalized numbering.

## Release gate

The preliminary working translation is intended for external scrutiny before independent review is complete. The PDF is the exact binary published in Zenodo record 25110158 (version 0.1.3). Its SHA-256 is `7a2bb80ac762bf03f3ac26424e2e016c48e960d6e6b0ffa0eeffcdfe2dd2568d`; its MD5 is `c6c3ccb38a95a370ea34320ceaaece66`; its size is 242,692 bytes and it has 41 pages. The file was downloaded from the published Zenodo record and verified against the locally supplied copy. No PDF content or metadata was changed. The original release-candidate LaTeX source was recovered from the NEC-027 build workspace, copied byte-for-byte, and its build log identifies it as the XeLaTeX input that produced a PDF byte-identical to the Zenodo artifact. Its SHA-256 is `dc50e3c68d4803ad0561ab8462869a2de619d9f8979bef190ccb0ab08695ef7e`. The archived checksum manifests list a different TeX hash (`3c10e2f2...`); this provenance discrepancy is explicitly recorded in SOURCE_PROVENANCE_RECONCILIATION.md rather than silently overwritten. Final scientific publication remains subject to the gates in ../../RELEASE_READINESS.md.

## What this dossier is not

This dossier is not the complete publication, not a completed translation, not a peer-review certificate, and not authorization to disclose any material outside NEC-027.
