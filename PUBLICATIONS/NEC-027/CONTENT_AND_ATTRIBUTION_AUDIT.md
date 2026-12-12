# NEC-027 Content, Attribution, and Third-Party Material Audit

**Audit date:** 3 December 2026
**Scope:** Fourteen English working-translation parts, the assembled preliminary review, publication dossier, and selected primary scholarly references.
**Source baseline:** Russian NEC-027 version 0.3.80; blob `7f514897a4630f2b4c203a0dc1fbe8c2d9246117`.
**Status:** SCOPED CONTENT INVENTORY AND PRIMARY-REFERENCE CHECK COMPLETED — NO SUBSTANTIAL VERBATIM THIRD-PARTY PASSAGES OR REPRODUCED FIGURES IDENTIFIED IN THE INSPECTED TEXT — FULL LINE-BY-LINE TRANSLATION REVIEW AND FORENSIC PLAGIARISM REVIEW REMAIN OPEN.

## 1. Materials inspected

The audit retrieved and inspected:

- `TRANSLATION_PART_01.md` through `TRANSLATION_PART_14.md`;
- `NEC-027_PRELIMINARY_REVIEW.md`;
- `PUBLICATIONS/NEC-027/README.md`;
- `REVIEWER_GUIDE.md`;
- the canonical Russian source file at the identified source blob.

The fourteen parts and assembled review document were checked for document structure, section and theorem headings, bibliographic blocks, quoted passages, URLs, embedded Markdown images, HTML image elements, and visible figure reproductions.

## 2. Reproduction and quotation inventory

The inspected English files contain:

- no embedded Markdown image references or HTML image elements;
- no reproduced figure files;
- no standalone block quotation or long attributed passage identified by the structural/text-pattern inspection;
- bibliographic titles enclosed in quotation marks, short quoted technical phrases, and ordinary mathematical terminology;
- one technical comparison table in Part 07, repeated in the assembled review document. It is presented as an NEC-specific synthesis of model classes and results, not identified as a reproduced table from a cited publication.

The bibliography and theorem discussions include concise descriptions and paraphrases of external scholarly results. Bibliographic titles and short descriptions are not evidence of copied protected prose. The present inspection is not a forensic plagiarism comparison against every primary source and cannot certify the absence of close paraphrase or unattributed borrowing.

## 3. Selected primary-reference verification

The following checks were made against primary or authoritative publication records and, where available, the papers themselves:

1. **Hopcroft and Pansiot, “On the Reachability Problem for 5-Dimensional Vector Addition Systems” (1979).** The cited result is accurately summarized: reachability sets are effectively semilinear through dimension five, with a non-semilinear example in dimension six.
2. **Leroux and Sutre, “Reachability in Two-Dimensional Vector Addition Systems with States: One Test is for Free” (CONCUR 2020).** The introduction supports the distinction between 2-VASS and 3-VASS semilinearity, and states that adding zero tests in dimension two makes reachability undecidable by simulation of two-counter Minsky machines. The summary in Part 07 is consistent with this source.
3. **Guttenberg, Raskin, and Esparza, “Geometry of Reachability Sets of Vector Addition Systems” (CONCUR 2023).** The paper provides an effectively computable decomposition and a decision procedure for semilinearity of VAS reachability sets. The translation correctly distinguishes this from a point-membership reachability solver.
4. **Comon and Jurski, “Multiple Counters Automata, Safety Analysis and Presburger Arithmetic” (CAV 1998), and Demri’s *Decidable Problems for Counter Systems*, Theorem 1.4.3.** The cited flat relational counter-system result and the bibliographic cross-reference are supported by the lecture notes.
5. **Mayr (1984), Kosaraju (1982), and Leroux (2012).** The cited sources support decidability of VAS/Petri-net reachability. The text correctly treats the reachability decision procedure as distinct from the GRE23 semilinearity-decision result.
6. **Reinhardt, “Reachability in Petri Nets with Inhibitor Arcs” (2008), and Bonnet, *Theory of Well Structured Transition Systems and Extended Vector Addition Systems*.** Bonnet’s thesis explicitly identifies Reinhardt’s hierarchical zero-test model and gives an alternative proof; Theorem 15 in Section 5.2.6 establishes reachability decidability for the defined VAS with hierarchical zero-tests. The attribution in Part 10 is supported. The thesis title page is dated 25 October 2012; a later CONCUR 2017 bibliography lists the doctoral thesis as 2013. The existing 2012 date follows the thesis title page and is not treated as a substantive error.
7. **Akshay, Chakraborty, Das, Jagannath, and Sandeep, “On Petri Nets with Hierarchical Special Arcs” (CONCUR 2017).** Theorem 4.2 establishes decidability of termination, reachability, and coverability for HIRPN and HIRcTPN. The destination restriction quoted in Part 10 matches Definition 3.4. The translation’s theorem attribution and restriction are supported.

These checks verify the cited result descriptions at the level stated above. They do not independently re-prove every NEC reduction that applies those results.

## 4. Editorial issue found and corrected

Part 13 subdivided the three transition-coverage cases into editorial subsections 10.1–10.3, but retained the source subsection label 10.1 for the subsequent history-inclusion condition. This produced a duplicate heading number.

The subsequent history-inclusion condition is now numbered **10.4** in the English part and assembled review document. The translation record explains that this is editorial renumbering caused by the added subdivisions; no mathematical statement or source meaning is changed.

## 5. Rights and attribution assessment

The current inventory does not identify reproduced figures or substantial verbatim third-party prose. It does identify:

- bibliographic titles and references;
- concise paraphrases of published mathematical results;
- a technical comparison table presented as an NEC synthesis;
- theorem statements and proofs that must be checked for mathematical correctness and translation fidelity independently of copyright review.

A citation does not itself authorize reproduction of protected expression. Any later-added quotation, figure, table, or substantial source wording must be reviewed for necessity, attribution, applicable quotation exceptions, permission, and license compatibility.

The Russian source-specific CC BY-NC 4.0 notice does not extend to the English translation or third-party materials. This audit records the rights assessment at the time it was prepared. The current repository-wide CC BY-NC 4.0 decision is documented in [LICENSE_STATUS.md](../../LICENSE_STATUS.md) and [LICENSE.md](../../LICENSE.md). That notice applies only to rights the licensor is entitled to grant and does not cover third-party material. This audit does not independently adjudicate ownership or legal status.

## 6. Translation-fidelity limits

The audit confirmed that the parts identify the Russian 0.3.80 source baseline. Some portions were initially translated from 0.3.77 and later reconciled to 0.3.80; the translation records identify the known corrections to Corollary 3.5.13, Theorem 3.5.17, and theorem numbering.

This audit did not perform a complete sentence-by-sentence bilingual comparison of all 14 parts against the 135,760-character Russian source. It therefore does not certify that every nuance, quantifier, hypothesis, proof step, or editorial omission has been translated faithfully. Independent translation review remains mandatory before final scientific publication.

## 7. Required next checks

- [ ] Complete a line-by-line bilingual comparison of all fourteen parts against source blob `7f514897a4630f2b4c203a0dc1fbe8c2d9246117`.
- [ ] Independently verify every external theorem application and every reduction in NEC-027, not merely the cited source theorem.
- [ ] Review the Part 07 comparison table against each cited primary source and distinguish original synthesis from any source-derived structure.
- [ ] Complete a forensic similarity/plagiarism review if the project requires a formal negative assurance.
- [ ] Obtain independent translation review and qualified legal review of third-party and translation rights.

## 8. What this document is not

This audit is not a plagiarism certificate, legal opinion, copyright clearance, independent peer review, full translation certification, or proof that every mathematical claim in NEC-027 is correct.
