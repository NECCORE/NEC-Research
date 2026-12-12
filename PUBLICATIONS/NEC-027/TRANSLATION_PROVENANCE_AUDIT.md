# English Translation Provenance Audit — NEC-027

**Audit date:** 3 December 2026
**Scope:** Fourteen translation parts, assembled preliminary review, and current Git provenance in `NECCORE/NEC-Research`.
**Result:** CONTENT INVENTORY COMPLETED — AI-ASSISTED TRANSLATION PRODUCED BY CHATGPT; NO OTHER HUMAN TRANSLATORS OR EDITORS — HUMAN COPYRIGHTABILITY/OWNERSHIP REVIEW REQUIRED — THIRD-PARTY RIGHTS REVIEW PARTIAL.

## 1. Materials inspected

The audit inspected all fourteen files `TRANSLATION_PART_01.md` through `TRANSLATION_PART_14.md`, the assembled `NEC-027_PRELIMINARY_REVIEW.md`, and the publication dossier.

All fourteen parts identify Russian source version 0.3.80 and source blob `7f514897a4630f2b4c203a0dc1fbe8c2d9246117` in their headers. Individual translation records show that portions were initially translated from source version 0.3.77, with later baseline metadata reconciled to 0.3.80. Part 05 incorporates the corrected Corollary 3.5.13 from 0.3.80; Part 06 records the corrected Theorem 3.5.17 construction from 0.3.77. These are source-version notes, not translator identity records.

## 2. Git provenance limitation

The current Git history for each of the fourteen translation paths returns only the sanitized root commit `f13490632192971ae73facc8458162a03acf34aa`, dated 2026-12-02T23:03:14Z, with GitHub account `WSOBIRW` and commit author string `MASTER`.

The earlier repository history was intentionally rewritten. Consequently, the current repository cannot establish who authored, translated, edited, reviewed, or approved each English passage before the root commit. The account and author string are technical metadata only. They are not sufficient evidence of the human author of the English expression or of a transfer/permission arrangement.

The project owner has clarified on 3 December 2026 that ChatGPT produced the English translation of all fourteen parts and that no other translator or editor participated. The owner supplied the Russian source, directed the translation task, and accepted the resulting work. The translation was therefore AI-generated in the ChatGPT workflow, rather than a human translation merely proofread by AI. No legal authorship or copyright ownership is attributed to ChatGPT or to the AI system. The owner's direction and acceptance are recorded as project-level human contributions, but are not, by themselves, treated here as sufficient proof that the owner authored all expressive elements of the English text.

## 3. Content inventory and third-party material

The inspected files contain:
- no embedded Markdown images or HTML image elements;
- no reproduced figure files;
- no explicit copyright notices or third-party license notices inside the translation parts;
- one technical comparison table in Part 07, repeated in the assembled review document; it is presented as a synthesis of mathematical model classes and NEC-specific conclusions, not identified as a reproduced table from a third-party publication;
- bibliographic references and short claim-attribution descriptions to independent scholarly works.

The bibliography includes, among others, Comon and Jurski; Leroux and Sutre; Hopcroft and Pansiot; Mayr; Kosaraju; Guttenberg, Raskin, and Esparza; Bonnet; Akshay and co-authors; and Reinhardt. The current content inventory did not identify a standalone block quotation or a verbatim reproduction of a figure. This is a text-pattern and document-structure inspection, not a forensic plagiarism comparison against every cited publication.

Bibliographic titles, citations, theorem references, and concise descriptions of results are not treated as a transfer of rights in the cited works. The mathematical comparison table and explanatory paraphrases still require source-accuracy and attribution review. Any later-added quotation, figure, table, or other protected expression must be cleared, removed, or expressly excluded from the applicable license.

## 4. Licensing consequence

The Russian source-specific `CC BY-NC 4.0` notice applies to Russian NEC-027 source version 0.3.80. The project owner subsequently recorded a separate repository-wide CC BY-NC 4.0 decision for eligible original materials, documented in [LICENSE_STATUS.md](../../LICENSE_STATUS.md) and [LICENSE.md](../../LICENSE.md). That decision is limited to rights the licensor is entitled to grant; it does not resolve every jurisdiction-specific question concerning AI-generated translation and does not cover third-party expression. This audit does not independently adjudicate ownership or legal status.

## 5. Required human contribution record

The contribution record is now clarified: ChatGPT generated the English translation; the project owner supplied the Russian source, directed the work, and accepted the output; no other human translator or editor participated. The remaining legal question is whether the owner's human contribution and the selection, arrangement, or later modifications of the material meet the applicable standard for copyright protection in the English expression. This requires qualified legal review, not another factual declaration about who translated the text.

Do not infer that the Russian source author is automatically the author or rights holder of every English translation contribution. Pending qualified legal assessment, treat the English translation under the repository-wide notice only to the extent the licensor holds the necessary rights; do not represent this audit as proof of ownership. Do not claim that ChatGPT owns copyright, and do not automatically claim that the owner owns every generated English sentence.

## 6. Audit limits

This audit does not determine copyrightability under every applicable jurisdiction, prove that no third-party protected expression appears in paraphrased form, establish the human author of the translation, or provide legal advice. The source-specific Russian license remains separate.

## 7. What this document is not

This document is not a legal opinion, plagiarism certificate, independent translation review, copyright assignment, or license.
