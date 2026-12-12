# Open-Source Mathematical Standard

**Status:** Normative policy  
**Applies to:** All scientific material proposed for publication in the NEC open-source research programme  
**Language:** English

## 1. Purpose

The NEC open-source research programme shall use established, publicly accessible mathematics as its common scientific foundation.

Research conducted privately within NEC may explore new hypotheses, formalisms, models, and theories. Their private development does not, by itself, establish their validity or make them suitable for open publication. Every public mathematical claim must be stated and justified in a form that independent researchers can examine using explicit definitions, assumptions, and accepted standards of mathematical reasoning.

This standard applies across the open-source programme, not only to NEC-027.

## 2. Mathematical foundations

Open publications shall:

1. Use standard mathematical language, notation, and logical conventions wherever established conventions exist.
2. Identify the mathematical structures, domains, relations, functions, and assumptions on which each result depends.
3. State all hypotheses explicitly, including finiteness, computability, continuity, totality, effectiveness, and other conditions whenever they are relevant.
4. Use established mathematical theories and methods with accurate attribution and references to reliable primary sources where appropriate.
5. Distinguish definitions introduced for a particular study from established terminology and established mathematical results.
6. Avoid relying on private terminology, unpublished axioms, undocumented conventions, or inaccessible internal results as if they were generally accepted mathematical facts.

The use of a new definition or a new theorem is not prohibited. It must, however, be formulated precisely within an explicit mathematical framework and supported by a complete argument.

## 3. Requirements for new claims

Every theorem, lemma, proposition, corollary, and mathematical claim presented as established must satisfy the following requirements:

- **Defined objects:** Every object and symbol is defined before use or unambiguously referenced.
- **Explicit assumptions:** All premises and restrictions are stated.
- **Correct quantifiers:** Domains, quantifier order, and scope are precise.
- **Valid inference:** Each proof step follows from the stated assumptions, definitions, or cited results.
- **Dependency transparency:** Every external result used is identified, and its hypotheses are shown to apply.
- **Boundary examination:** Relevant counterexamples, degenerate cases, and limitations are addressed.
- **Reproducibility:** An independent reader has sufficient information to reconstruct and check the argument.

A result that does not meet these requirements must be labelled as a conjecture, heuristic, research question, incomplete argument, or open problem, as appropriate. It must not be presented as a proved theorem.

## 4. Separation of established mathematics and research contributions

Publications must clearly distinguish:

1. **Established foundations:** Definitions, theories, and results already present in the mathematical literature.
2. **Study-specific formalization:** Definitions, models, and conventions introduced to make the research question precise.
3. **New contributions:** Theorems, constructions, algorithms, or counterexamples newly established by the work.
4. **Unresolved matters:** Conjectures, limitations, incomplete proofs, and open questions.

A new contribution must not be described as an established mathematical fact merely because it is compatible with an internal NEC model or research hypothesis.

## 5. No privileged status for internal theories

No internal NEC theory, axiom system, terminology, implementation, or research result receives automatic authority in an open publication.

A public claim must stand on its published mathematical content. If it depends on an internal or unpublished result, the dependency must be made self-contained, replaced with an independently verifiable argument, or explicitly identified as an unresolved publication blocker.

Private research may continue independently. This standard governs what may be claimed and disclosed in the open-source programme; it does not prescribe or restrict the methods used in private exploration.

## 6. References and attribution

References must be accurate, relevant, and sufficient to identify the result being used. Prefer original publications or authoritative editions when available. A citation does not replace the obligation to verify that the cited result has the required hypotheses and actually implies the claim being made.

Unverified references, invented attributions, and appeals to unnamed authorities are not acceptable.

## 7. Independent review

Preliminary working drafts may be made publicly visible before peer review is complete when they are clearly labelled as unreviewed, their source baseline and limitations are stated, the disclosure boundary is respected, and a mechanism for submitting objections is provided. Final scientific publication must remain open to independent examination without access to private repositories, private infrastructure, unpublished notes, or internal implementation details.

Review should assess definitions, assumptions, proof validity, cited dependencies, counterexamples, limitations, and the distinction between established results and new contributions.

Passing automated tests, compiling code, or obtaining internally consistent outputs is not a substitute for mathematical proof or independent review.

## 8. Publication decision

Compliance with this standard does not by itself authorize final publication. Preliminary public review and final scientific publication are separate stages. Each stage remains subject to scope, disclosure, rights, review-status, and owner-approval requirements.

Repository visibility must not be changed merely because a document has been prepared or this standard has been adopted.

## 9. What this standard is not

This standard is not a prohibition on original mathematics, new definitions, new theories, or unconventional research questions. It is not an endorsement of private NEC hypotheses. It is not a substitute for peer review, and it does not certify any particular NEC result as correct.

Its purpose is to ensure that every open mathematical claim is expressed transparently, grounded in explicit mathematical foundations, and independently verifiable.
