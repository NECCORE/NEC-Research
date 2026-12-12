# NEC-027 — Inevitability Semantics
## Working Translation, Part 06

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Theorems 3.5.14–3.5.15, Corollary 3.5.16, and Theorem 3.5.17  
**Mathematical review:** Theorems 3.5.14–3.5.17 have scoped checks recorded in MATHEMATICAL_REVIEW.md. Theorem 3.5.17's earlier source defect was corrected in version 0.3.77; the correction is retained in source 0.3.80.

### Theorem 3.5.14. Presburger-definability of E_r for finite-control additive systems

Let the state space have the form

\[
S=Q\times\mathbb N^d,
\]

where \(Q\) is a finite set of control states and \(d\ge1\). The transition system is specified by a finite set of unconditional rules:

\[
(q,x)\longrightarrow(q',x+v),
\qquad (q,v,q')\in A,
\]

where \(A\subseteq Q\times\mathbb N^d\times Q\) is finite. Every rule is enabled for every \(x\in\mathbb N^d\); transitions contain no tests on counter values, and all increment vectors have nonnegative coordinates.

Suppose the assumptions of Theorem 3.5.11 hold, so that for the fixed initial state and outcome there is a finite set of boundary sources \(B_N^-\). Then

\[
Cone_K(B_N^-)
\]

is an effectively semilinear set. Consequently, it is Presburger-definable, and by Corollary 3.5.13 the set \(E_r\) is effectively Presburger-definable.

**Proof.**

Fix a source \(b=(q_0,a)\in B_N^-\) and a finite control state \(q\in Q\). Consider the finite directed graph of control states with edges from \(A\). The set of all finite edge sequences forming a path from \(q_0\) to \(q\) is a regular language \(L_{q_0,q}\) over the finite alphabet \(A\).

Since every rule is unconditionally enabled and adds a fixed nonnegative vector, every such path is executable from \(a\). Its final vector is

\[
a+\sum_{e\text{ occurring in the path}}v(e).
\]

The set of sums of weights of words in a regular language is the image of its Parikh image under the fixed map that sends each letter \(e\) to \(v(e)\). By Parikh's theorem, this image is semilinear. Moreover, for a finite automaton and finite edge weights, a semilinear representation can be computed effectively.

Thus, the set of vectors reachable from \(b\) with control state \(q\) is effectively semilinear. Taking the union over the finite set of control states \(q\in Q\) and the finite set of sources \(b\in B_N^-\) preserves effective semilinearity. This union is exactly \(Cone_K(B_N^-)\). Corollary 3.5.13 then yields Presburger-definability of \(E_r\). \(\square\)

**Meaning of the structural condition.** Presburger-definability does not follow merely because each individual transition rule is described by a linear formula. Theorem 3.5.14 additionally restricts the form in which changes accumulate: finite control selects words from a regular language, while the numerical coordinates receive only sums of fixed nonnegative vectors. Therefore, the set of final vectors is semilinear.

**Scope limitation.** The theorem does not cover transitions with counter tests, variable coefficients, coordinate comparisons, resets, or negative increments. These operations may destroy semilinearity of the reachable-state set. In particular, the transition \(b\mapsto2b\) from Counterexample 3.5.10 is not a fixed additive increment; its finite-boundary reachability cone contains powers of two and is not Presburger-definable. This does not prove that every listed extension necessarily causes non-definability: each class requires separate analysis.

### Theorem 3.5.15. Presburger-definability with finite modular guards

Retain the state space \(S=Q\times\mathbb N^d\) and the finite set of control rules. Now each rule \(e=(q,v,q')\) has an additional enabling condition:

\[
(q,x)\longrightarrow(q',x+v)
\quad\Longleftrightarrow\quad
(q,x)\text{ satisfies rule }e,
\]

where \(v\in\mathbb N^d\), and whether the rule is enabled depends only on the residue class of \(x\) modulo one fixed modulus \(m\ge1\). In other words, each rule is assigned a finite set of permitted residues:

\[
C_e\subseteq(\mathbb Z/m\mathbb Z)^d,
\qquad
e\text{ is enabled when }x\bmod m\in C_e.
\]

Different finite conjunctions and disjunctions of modular comparisons are allowed, provided they are reduced to a common modulus \(m\).

Then, for every finite set of sources \(B\subseteq S\),

\[
Cone_K(B)
\]

is effectively semilinear. Consequently, under the assumptions of Theorem 3.5.11, the set \(E_r\) is effectively Presburger-definable.

**Proof.**

Expand the finite control space to

\[
Q'=Q\times(\mathbb Z/m\mathbb Z)^d.
\]

The expanded control state stores the original control state and the current residue vector. For each original rule \(e=(q,v,q')\) and each permitted residue \(\rho\in C_e\), construct an edge

\[
(q,\rho)\longrightarrow
(q',\rho+v\bmod m),
\]

labelled with the same weight \(v\).

The resulting graph is finite. From an original state \((q,a)\), start in the expanded control state \((q,a\bmod m)\). By construction, every path in the expanded graph corresponds exactly to an admissible path in the original system: the permitted-residue condition is checked at every step, and the residue update agrees with the change in the numerical vector.

For fixed expanded initial and final control states, the language of path labels is regular, since it is the path language of a finite automaton. The final numerical vector is the initial vector \(a\) plus the sum of the weights of the path labels:

\[
a+\sum_{e\text{ occurring in the path}}v(e).
\]

By Parikh's theorem, the set of these sums is effectively semilinear. Taking a finite union over expanded final control states and sources in \(B\) preserves effective semilinearity. The resulting set is exactly \(Cone_K(B)\). Applying Corollary 3.5.13 completes the proof. \(\square\)

**Corollary 3.5.16.** Theorem 3.5.14 is a special case of Theorem 3.5.15 with \(m=1\). Therefore, unconditional transitions are not necessary for the positive result: finite periodic enabling conditions are also permitted.

**Limit of the result.** The theorem covers only guards depending on finite residue information. It does not cover unbounded threshold tests such as \(x_i\ge c\), comparisons between coordinates, resets, variable coefficients, or multiplication. The fact that each local condition has a Presburger formula does not by itself prove semilinearity of the transitive reachability cone. Separate proofs or counterexamples are required for these extensions.

### Theorem 3.5.17. Presburger-definability with fixed coordinate resets

Let \(S=Q\times\mathbb N^d\), where \(Q\) is finite. The system is specified by a finite set of unconditional rules between control states. For every rule \(e=(q,q')\) and every coordinate \(i\in\{1,\ldots,d\}\), exactly one of the following two actions is specified:

- a fixed nonnegative increment \(x_i\mapsto x_i+v_{e,i}\), where \(v_{e,i}\in\mathbb N\);
- a reset \(x_i\mapsto c_{e,i}\), where \(c_{e,i}\in\mathbb N\) is fixed for that rule.

A single rule may increment some coordinates and reset others. Transition enabling does not depend on counter values. Then, for every finite set of sources \(B\subseteq S\),

\[
Cone_K(B)
\]

is effectively semilinear. Consequently, under the assumptions of Theorem 3.5.11, the set \(E_r\) is effectively Presburger-definable.

**Proof.**

Fix a source \((q_0,a)\in B\). For each coordinate of a finite trajectory, exactly two cases are possible:

1. The coordinate is never reset. Its final value is the initial value \(a_i\) plus the sum of all increments to that coordinate along the trajectory.
2. The coordinate is reset at least once. Its final value is the constant assigned by the last reset plus the sum of increments after that reset.

Construct a finite automaton that reads the rules of the trajectory and stores one of three states for each coordinate:

- \(N\): no reset will occur on this coordinate; all increments are counted;
- \(W\): a reset will occur, but the last reset has not yet been selected; all actions on this coordinate are currently ignored;
- \(C\): the last reset has been selected and has occurred; its constant and all subsequent increments are counted.

**Initial choice.** For each coordinate, the automaton nondeterministically chooses \(N\) or \(W\) at the beginning. These choices are independent across coordinates. State \(N\) is reserved for trajectories in which that coordinate is never reset. State \(W\) is reserved for trajectories in which at least one reset will occur.

The automaton transitions for each coordinate are defined as follows.

**Increment** \(x_i\mapsto x_i+v_{e,i}\):

- from \(N\): remain in \(N\) and add \(v_{e,i}\) to the edge weight;
- from \(W\): remain in \(W\) and add \(0\);
- from \(C\): remain in \(C\) and add \(v_{e,i}\).

**Reset** \(x_i\mapsto c_{e,i}\):

- from \(N\): no transition is allowed, because mode \(N\) means that this coordinate will never be reset;
- from \(W\): two transitions are possible:
  - remain in \(W\) with contribution \(0\), treating this reset as earlier;
  - move to \(C\) with contribution \(c_{e,i}\), selecting this reset as the last reset;
- from \(C\): no transition is allowed, because no reset may occur after the selected last reset.

At the end of the trajectory, states \(N\) and \(C\) are accepting, while \(W\) is not. For a coordinate that ends in \(N\), add its initial value \(a_i\) to the accumulated weight. For a coordinate that ends in \(C\), do not add its initial value: the selected last reset has already contributed its constant \(c_{e,i}\), and subsequent increments have been counted after it.

For a rule acting on several coordinates simultaneously, the expanded automaton performs the corresponding coordinate-wise transitions at the same time. The edge weight is the vector of the coordinate-wise contributions. The automaton's control state consists of the original control state \(q\in Q\) and a finite collection of statuses \(N,W,C\) for the \(d\) coordinates. Therefore, the expanded control space is finite.

**Exactness of the construction.**

For every original finite trajectory, construct an accepting annotation.

- If a coordinate is never reset, choose \(N\) for it. All its increments are counted, and its initial value is added at the end.
- If a coordinate is reset at least once, choose \(W\) for it. Ignore all increments and resets before the last reset; at the last reset, move to \(C\) and add its constant; count all subsequent increments. By definition, there are no further resets after the last reset.

Thus, every original trajectory has an accepting annotation, and its final vector agrees with the actual final vector.

Conversely, consider any accepting annotation. If a coordinate ends in \(N\), no reset transition occurred on it, because resets are forbidden from \(N\); its value is the initial value plus all increments. If a coordinate ends in \(C\), the automaton must have selected one reset when moving from \(W\) to \(C\); all actions before that reset were ignored, and all subsequent resets were forbidden. Its value is therefore the constant of the selected reset plus all subsequent increments. State \(W\) is not accepting. Hence, every accepting annotation computes the exact final vector of its corresponding original trajectory.

It follows that the set of path weights accepted by the automaton is exactly the set of reachable vectors. For every final automaton state, the language of labels of accepting paths is regular. Every edge has a fixed weight vector in \(\mathbb N^d\). By Parikh's theorem, the set of sums of path weights is effectively semilinear. Adding the fixed initial values for coordinates in state \(N\), taking the union over the finitely many final automaton states, and taking the union over the finite source set preserve effective semilinearity. The resulting set is exactly \(Cone_K(B)\). By Corollary 3.5.13, \(E_r\) is effectively Presburger-definable. \(\square\)

**Scope limitation.** The theorem permits only fixed resets of individual coordinates and fixed nonnegative increments. It does not permit counter tests, resetting one coordinate to the value of another, multiplication, variable increments, or negative increments. Resets alone do not destroy semilinearity here: the decisive condition is that the final value of each coordinate is determined by its last reset and the additive tail after it. More general coordinate interactions require separate analysis.

## Translation record

- Theorems 3.5.14–3.5.15, Corollary 3.5.16, and Theorem 3.5.17 translated from source version 0.3.77; source-baseline metadata reconciled to 0.3.80.
- Their specialized state space \(S=Q\times\mathbb N^d\), with finite \(Q\), is Presburger-definable in the ambient sense. On such a state space, relative Presburger-definability and ambient Presburger-definability coincide. Thus, the corrected relative form of Corollary 3.5.13 yields the ordinary ambient conclusion used in these applications.
- The weighted-automaton and Parikh-image arguments for Theorems 3.5.14–3.5.17 are marked VERIFIED* in the mathematical review ledger.
- The corrected initial-mode construction for Theorem 3.5.17 was integrated in source version 0.3.77 and is retained in 0.3.80; the prior source defect is preserved in the review history.
- Independent translation review: pending.
- This file is not approved for release.
