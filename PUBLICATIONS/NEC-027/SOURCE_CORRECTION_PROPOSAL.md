# NEC-027 Source Correction Proposal

**Current status:** Corollary 3.5.13 has been repaired in canonical source version 0.3.80 using relative Presburger-definability; the source also states the equivalence with ambient definability when S is Presburger-definable. Theorem 3.5.17 was corrected in version 0.3.77. The historical numbering gap has been resolved by renumbering the existing results; no missing theorem was reconstructed.

**Reviewed source:** canonical Russian document **NEC-027 — Семантика неизбежности**
**Reviewed version:** 0.3.80  
**Reviewed Git blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Status:** Implemented in canonical source; this file records the defect, selected repair, and verification.

## 1. Corollary 3.5.13 — missing state-space assumption

### Defect

The theorem states an equivalence between Presburger-definability of \(E_r\) and \(Cone_K(B_N^-)\), but assumes only that states are effectively encoded by tuples from \(\mathbb N^d\). The proof uses the complement \(S\setminus E_r\) as though it were Presburger-definable whenever \(E_r\) is. This is not valid if \(S\subseteq\mathbb N^d\) is not itself Presburger-definable.

A computable non-Presburger state space gives a counterexample: \(S=\{2^n:n\in\mathbb N\}\), empty transition relation, and outcome \(r\) on the unique maximal history from a chosen initial state. Then \(E_r=S\) is not Presburger-definable, while the cone from the empty boundary set is empty and Presburger-definable.

### Option A — rejected alternative

Add to the theorem's hypotheses:

> The state space \(S\), under the fixed effective encoding into \(\mathbb N^d\), is Presburger-definable.

This preserves the ordinary ambient meaning of “Presburger-definable” and makes the complement step in the proof valid.

### Option B — selected and implemented

Define explicitly:

> A set \(A\subseteq S\) is relatively Presburger-definable in \(S\) if there exists a Presburger formula \(\varphi(x)\) such that \(A=\{x\in S:\varphi(x)\}\).

Then state the equivalence using relative Presburger-definability on both sides. Complements are taken relative to \(S\). The finite-set operations in the proof preserve this relative notion.

### Implemented correction

**Option B was selected and implemented.** It preserves the generality of the theorem and avoids restricting S to a Presburger-definable set. The relative notion must be explicitly defined and used consistently; it must not be called ordinary ambient Presburger-definability without qualification.

Use Option A only if the intended claim is specifically about ambient Presburger-definability as a subset of \(\mathbb N^d\). Option A is the smallest textual repair, but it narrows the theorem's class of admissible state spaces.

The canonical source now defines relative Presburger-definability in S and states the equivalence for both E_r and Cone_K(B_N^-).

## 2. Theorem 3.5.17 — corrected in canonical source version 0.3.77

### Defect

The source automaton starts in state \(P\), where increments are immediately accumulated. If a later reset is selected as the last reset, those earlier increments remain in the path weight. The one-coordinate path

\[
0\xrightarrow{+1}1\xrightarrow{\mathrm{reset}\;0}0
\]

is sufficient to show the mismatch: the source automaton computes weight \(1\), while the actual final value is \(0\).

The addition of explicit per-coordinate edge weights in source version 0.3.76 did not repair this issue. It made the erroneous accounting explicit but did not remove the pre-reset contribution. The corrected construction below was integrated into canonical source version 0.3.77, commit 4cec8a3dcd71f5ca75f1a3e840e194fe7f0b0475.

### Corrected construction

Replace the source's three states \(P,U,C\) with these meanings:

- \(N\): no reset will occur on this coordinate; count every increment and add the initial value at the end.
- \(W\): a reset will occur, but the last reset has not yet been selected; ignore all actions on this coordinate.
- \(C\): the last reset has been selected; count its reset constant and all subsequent increments; prohibit any later reset.

At the beginning, nondeterministically choose \(N\) or \(W\) independently for each coordinate.

For an increment by \(v\ge0\):
- in \(N\), remain in \(N\) and add \(v\);
- in \(W\), remain in \(W\) and add \(0\);
- in \(C\), remain in \(C\) and add \(v\).

For a reset to \(c\ge0\):
- in \(N\), no transition is allowed;
- in \(W\), either remain in \(W\) and add \(0\), or move to \(C\) and add \(c\);
- in \(C\), no transition is allowed.

At the end, accept \(N\) and \(C\), but not \(W\). Add the initial coordinate value only for \(N\). The product automaton over all coordinates and the finite control state is finite. Every original path has an accepting annotation: choose \(N\) if the coordinate is never reset; otherwise choose \(W\) and select the actual last reset when it occurs. Conversely, every accepting annotation computes the exact final value of each coordinate. The accepted path weights are therefore exactly the reachable counter vectors. Parikh's theorem yields effective semilinearity.

The full corrected proof is recorded in PROOF_REPAIR_3.5.17.md.

## 3. Theorem numbering normalization — completed

The historical source moved from Theorem 3.5.25 directly to Theorem 3.5.27. The available history did not establish the origin of the gap. Rather than invent a theorem or preserve a permanent numbering discontinuity, the owner-approved editorial action was to renumber the five existing results consecutively:

- Former 3.5.27 → current 3.5.26
- Former 3.5.28 → current 3.5.27
- Former 3.5.29 → current 3.5.28
- Former 3.5.30 → current 3.5.29
- Former 3.5.31 → current 3.5.30

The statements, hypotheses, proofs, and mathematical scope were not changed. The Russian source, all 14 translation parts, cross-references, mathematical review, source audit, and release-readiness documents were synchronized. The old labels are retained here only to make the editorial history auditable.

Theorem 3.5.17 remains corrected in source version 0.3.77 and is included unchanged in source version 0.3.80.
