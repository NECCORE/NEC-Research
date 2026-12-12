# NEC-027 — Corrected Proof Construction for Theorem 3.5.17

**Source version reviewed:** 0.3.76  
**Source blob:** 8822687721a138cb9219ffb7448178ff4175eebc  
**Status:** Corrected proof integrated into canonical source version 0.3.77; this file preserves the independent audit trail. External peer review remains pending.

## 1. Defect in the source construction

The source automaton starts each coordinate in state \(P\), and immediately adds increments encountered in \(P\) to the path weight. If a later reset is selected as the last reset, those earlier increments remain in the accumulated weight, although the reset semantics erase them.

The one-coordinate path

\[
0\xrightarrow{+1}1\xrightarrow{\mathrm{reset}\;0}0
\]

is a counterexample. The source automaton counts the increment \(+1\), then adds reset constant \(0\), and obtains weight \(1\), whereas the actual final value is \(0\).

## 2. Corrected finite-state construction

For each coordinate \(i\), use three states with the following meanings:

- \(N_i\): no reset will occur on this coordinate; all increments are counted.
- \(W_i\): a reset will occur, but the last reset has not yet been selected; all actions affecting this coordinate are ignored.
- \(C_i\): the last reset has been selected; the reset constant and all subsequent increments are counted.

At the beginning, the automaton nondeterministically chooses either \(N_i\) or \(W_i\) for each coordinate. The choice is independent across coordinates. The automaton state also stores the original finite control state \(q\in Q\).

For each coordinate, define transitions as follows.

### Increment action

If the original rule increments coordinate \(i\) by \(v_{e,i}\ge0\):

- from \(N_i\), remain in \(N_i\) and add \(v_{e,i}\) to the edge weight;
- from \(W_i\), remain in \(W_i\) and add \(0\);
- from \(C_i\), remain in \(C_i\) and add \(v_{e,i}\).

### Reset action

If the original rule resets coordinate \(i\) to the fixed constant \(c_{e,i}\ge0\):

- from \(N_i\), no automaton transition is allowed;
- from \(W_i\), there are two choices:
  - remain in \(W_i\) and add \(0\), treating this reset as earlier than the selected last reset;
  - move to \(C_i\) and add \(c_{e,i}\), selecting this reset as the last reset;
- from \(C_i\), no automaton transition is allowed.

At the end of a path, states \(N_i\) and \(C_i\) are accepting; \(W_i\) is not. For a coordinate ending in \(N_i\), add its initial value \(a_i\) to the total vector weight. For a coordinate ending in \(C_i\), add no initial offset: the selected reset already contributed its constant.

For a rule acting on several coordinates at once, the product automaton performs the corresponding coordinate-wise updates simultaneously. Its edge weight is the vector of all coordinate-wise contributions. The expanded control space is finite because \(Q\) is finite and each coordinate has only three possible states.

## 3. Exactness proof

Fix one coordinate and one finite original transition path.

**Case 1: the coordinate is never reset.** Choose \(N_i\) initially. Every increment is counted, no reset transition is used, and the accepting final offset adds the initial value \(a_i\). The resulting value is exactly

\[
a_i+\sum_{\text{all increments}}v_{e,i}.
\]

Conversely, an accepting run ending in \(N_i\) cannot contain a reset on this coordinate, because reset transitions from \(N_i\) are forbidden. Therefore, every accepting run in this mode computes the exact no-reset value.

**Case 2: the coordinate is reset at least once.** Choose \(W_i\) initially. Remain in \(W_i\) through all actions before the last reset; increments and earlier resets contribute zero. At the actual last reset, move from \(W_i\) to \(C_i\) and add its fixed reset constant. All subsequent actions on this coordinate must be increments, since resets from \(C_i\) are forbidden; these increments are counted exactly. The final state \(C_i\) adds no initial offset. The resulting value is exactly

\[
c_{\mathrm{last}}+\sum_{\text{increments after the last reset}}v_{e,i}.
\]

Conversely, any accepting run ending in \(C_i\) must have selected one reset while in \(W_i\), and no later reset is permitted. Thus, the selected reset is necessarily the last reset of the original path. All earlier actions contribute zero, and all later increments contribute their exact values. The computed value is therefore the actual final coordinate value.

Since this argument holds independently for every coordinate, the product automaton computes the exact final vector of every accepted original path. Every original path has an accepting annotation: choose \(N_i\) for coordinates never reset and choose \(W_i\), then select the actual last reset, for every coordinate reset at least once. Conversely, every accepting annotated path projects to a valid original path and yields its exact final vector.

The expanded automaton is finite and every edge has a fixed weight vector in \(\mathbb N^d\). For each finite set of initial sources, the language of accepted edge paths is regular. Its set of accumulated weights is effectively semilinear by Parikh's theorem. Adding the finite source-specific initial offsets and taking a finite union preserves effective semilinearity.

Therefore, under the hypotheses of Theorem 3.5.17, \(Cone_K(B)\) is effectively semilinear.

Because the specialized state space is \(S=Q\times\mathbb N^d\) with finite \(Q\), it is Presburger-definable. The corrected Presburger transfer to \(E_r\) is therefore valid for this specialized class, independently of the missing general hypothesis in Theorem 3.5.13.

## 4. Review conclusion

The theorem's semilinearity claim is supported by the corrected construction above. The automaton described in the source is not correct and must be replaced, not merely reworded. The source proof defect remains part of the audit history.

- Source proof: **DEFECT FOUND**.
- Corrected construction: **mathematically checked at the level of the stated finite-state and weight correspondence**.
- Independent external review: pending.
- Publication release: not approved.
