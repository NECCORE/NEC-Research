# NEC-027 — Inevitability Semantics
## Working Translation, Part 14

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Section 13, with internal references removed and scope qualifications made explicit  
**Editorial boundary:** Section 14 is retained as an internal research checklist and is not part of the publication text.

## 13. What is established and what remains open

**Established within the scope of this specification:**

1. The uniqueness of an immediate transition and the inevitability of an outcome are different properties.
2. Neither property implies the other without additional assumptions.
3. Inevitability of an outcome is formulated over all admissible histories, not merely over one transition.
4. Inevitability depends on the model, initial conditions, target, and time horizon.
5. Adding previously excluded admissible histories can invalidate an earlier inevitability conclusion.
6. Probability one and structural inevitability are different when admissible histories of measure zero exist.

**Not established by this specification:**

1. That any particular underlying axiom system fully determines the class of admissible histories.
2. That the Constraint Field, as currently described, is complete relative to the real world.
3. That earlier versions or other components of the broader theory already contain an equivalent formal semantics of inevitability.
4. That any particular outcome is inevitable in objective reality.
5. That one universal history semantics is sufficient for every possible application.
6. That a general decision algorithm exists for arbitrary infinite models. In fact, Theorem 3.5.26 proves that no single algorithm decides \(E_r\)-membership for the full class of arbitrary computable finitely branching transition systems with a total first-transition outcome function. Positive algorithms require additional restrictions on the system class, such as those stated in Theorems 3.5.27–3.5.30.

**Interpretive boundary.** A mathematical inevitability result is always relative to its specified transition system, initial state, target, and admissible-history semantics. It does not by itself establish that the model is complete relative to reality or that the result is objectively inevitable outside the model.

## Translation record

- Section 13 translated from source version 0.3.77; source-baseline metadata reconciled to 0.3.80.
- Internal axiom labels and references to other NEC versions have been generalized or omitted because they are outside the authorized publication scope.
- The source says that a general decision algorithm for arbitrary infinite models is not established. The English edition adds an explicit cross-reference to Theorem 3.5.26, which proves the stronger non-existence result for the stated class of computable finitely branching systems with a total first-transition outcome function. This is an editorial clarification derived from a theorem elsewhere in the same source, not a literal sentence in source Section 13.
- Section 14 remains an internal editorial checklist and is not translated for publication.
- Independent translation review: pending.
- This file is not approved for release.
