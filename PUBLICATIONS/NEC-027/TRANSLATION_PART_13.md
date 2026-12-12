# NEC-027 — Inevitability Semantics
## Working Translation, Part 13

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Sections 9–10 and Subsection 10.1  
**Mathematical review:** Scoped checks completed; see MATHEMATICAL_REVIEW.md.

## 9. Role of the Constraint Field

For the study of inevitability, the Constraint Field must not be understood merely as a filter over statically admissible states or as a set of local prohibitions on edges. Its semantic result must determine the class of admissible histories, or there must be a proved mapping from the field to such a class.

The minimum contract for a future formalization is:

1. define the state space and state identity;
2. define the initial conditions;
3. define the immediate-transition relation;
4. define which finite and infinite histories are admissible;
5. define horizon boundaries and terminal-state rules;
6. define which changes in the environment and agent actions belong to the model, and which count as a change in the problem statement;
7. prove completeness of the representation relative to the stated subject theory.

This is not a requirement to implement all of these entities in the core immediately. It is a list of semantic obligations that must not be hidden behind a single relation \(R\).

**Status qualification.** This section specifies the obligations of a future formalization; it does not itself provide a complete formal definition of the Constraint Field. The publication must retain that open status and must not present the list as a completed construction.

## 10. Transition-coverage and encoding-completeness contract

For finite verification, two explicitly distinct objects are introduced:

- \(R_{ref}\): the reference transition relation specified by the subject-matter contract;
- \(R_{enc}\): the transition relation actually represented by the NEC encoding.

Assume both relations have the same finite state carrier. Three cases must be distinguished.

### 10.1. Exact representation

\[
R_{ref}=R_{enc}.
\]

The encoding represents exactly the reference transitions.

### 10.2. Conservative extension

\[
R_{ref}\subseteq R_{enc}.
\]

The encoding permits additional transitions but does not omit any reference transition. Every reference history is then also a history of the encoded model.

Therefore, if the target is inevitable over all histories of the extended encoded model, it is inevitable over all reference histories. The converse does not hold: additional transitions may create a false counterexample and make the check conservatively inconclusive.

### 10.3. Incomplete encoding

\[
R_{ref}\not\subseteq R_{enc}.
\]

At least one reference-admissible edge is missing. A positive inevitability conclusion on this narrowed graph is unsafe: the omitted edge may begin a history that avoids the target.

**Finite-check limitation.** A finite comparison checks only the two supplied finite relations. It does not prove that \(R_{ref}\) is complete relative to the real world or to an external subject theory.

### Additional condition for semantics over infinite histories only

Under a conservative extension, edge inclusion and preservation of terminal states do not, by themselves, establish non-emptiness of the class of reference infinite histories: an added cycle may create an infinite history that did not exist in the reference model.

Therefore, the infinite-history-only auxiliary property requires a separate check that at least one infinite reference history already exists. If the reference class of infinite histories is empty, the coverage check must return an error; the extended model cannot supply the non-emptiness condition on behalf of the reference model.

For the primary \(MaxInev\) semantics, this additional condition is not required in a finite model: at least one maximal history exists from every state, and preservation of the terminal-state set preserves the maximality of finite reference histories.

This distinction is important for universal assertions. To prove inevitability, it is sufficient to show that the encoded set of histories includes all real admissible histories and then check the target over the entire encoded set. Exact description requires equality of the history classes.

Edge inclusion alone is sufficient only when the state carrier, initial state, and terminal-state set are also the same. The finite comparison must reject a case where added edges change the terminal status of any state.

### 10.4. Conditions for transfer under inclusion of histories

Let \(H_{real}\) be the set of all real admissible **maximal** histories under fixed conditions, and let \(H_{enc}\) be the set of all admissible **maximal** histories of the encoded model. If it is separately proved that

\[
H_{real}\ne\varnothing
\qquad\text{and}\qquad
H_{real}\subseteq H_{enc},
\]

then

\[
\left(\forall\pi\in H_{enc}:\ Reach_G(\pi)\right)
\Longrightarrow
\left(\forall\pi\in H_{real}:\ Reach_G(\pi)\right).
\]

This is a sufficient condition for correctness of a positive inevitability conclusion. If only \(H_{enc}\subseteq H_{real}\) is proved, the positive conclusion does not transfer: the model may have excluded avoiding histories. If the sets are incomparable under inclusion, a separate analysis is required.

Inclusion of histories cannot be inferred merely from similar data schemas or equality of local constraints. One must prove preservation of the state carrier, initial conditions, transition relation, and history-termination rules. For systems with changing conditions, correspondence between the time sequences of the constraint model must also be established.

**Publication qualification.** The final sentence refers to the temporal behavior of the Constraint Field, but does not provide a formal model for it. That model remains an open obligation under Section 9.

## Excluded material

The source Section 11 describes relationships with other internal NEC documents and historical API terminology. Those cross-references are not reproduced here. They are not premises of the NEC-027 mathematical claims in this publication. Any result that actually depends on an external internal document must instead be made self-contained or excluded.

Implementation function names, source paths, and test-harness details from Section 10 are also excluded. Only the mathematical transition-coverage contract is retained.

## Translation record

- Sections 9–10 translated from source version 0.3.77; source-baseline metadata reconciled to 0.3.80.
- The three cases discussed within source Subsection 10.1 are separated into editorial subsections 10.1–10.3. The subsequent history-inclusion condition from that same source subsection is presented as editorial subsection 10.4. This avoids duplicate numbering and does not change the mathematical content.
- The open status of the Constraint Field formalization is preserved.
- The implication from edge inclusion to maximal-history inclusion is explicitly conditioned on the same state carrier, initial state, and terminal-state set.
- The separate non-emptiness condition for infinite histories is retained.
- The source paragraph naming the internal finite-check functions `compare_transition_coverage` and `inevitable_eventually_with_coverage` is omitted from the publication translation to avoid disclosing implementation identifiers. Its substantive limitation is retained: the finite comparison covers only the two supplied finite relations and does not establish completeness relative to the real world or an external subject theory.
- Section 11 internal cross-references are excluded from the publication edition.
- Independent translation review: pending.
- This file is not approved for release.
