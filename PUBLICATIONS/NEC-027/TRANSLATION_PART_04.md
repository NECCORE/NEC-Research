# NEC-027 — Inevitability Semantics
## Working Translation, Part 04

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Theorem 3.5.9 and Counterexample 3.5.10  
**Mathematical review:** Scoped internal review completed; see the qualifications in MATHEMATICAL_REVIEW.md.

### Theorem 3.5.9. Decidability of E_r under finite branching and decidable reachability

Let \(K=(S,R)\) be a countable computable transition system satisfying the following conditions:

1. For every state, its finite list of immediate successors is effectively computable. Hence, the tree of finite histories from a fixed initial state \(s\) is effectively specified and finitely branching.
2. The reachability relation \(Reach_K(u,x)\), meaning that there exists a finite path from \(u\) to \(x\), is decidable.
3. The values in \(\Omega\cup\{\bot\}\) have an effective encoding with decidable equality. The outcome function \(Out_K^s\) is computed by an oracle machine that outputs an outcome code in finite time for every maximal history. Finite maximal histories are encoded by a special end symbol repeated after the terminal state.

Then there exists a uniform finite observation bound \(N\) such that the outcome of every maximal history from \(s\) is determined by its prefix of length at most \(N\). Given the promise that the computing machine is total on all maximal histories, such an \(N\) can be found by effective search. Consequently, for every effectively specified outcome \(r\), the set \(E_r\) is decidable.

**Proof.**

The tree of finite histories from the fixed state \(s\) is finitely branching. The space of its maximal histories is compact in the prefix topology. Indeed, if an open cover had no finite subcover, finite branching would allow us to choose successively prefixes whose cylinders are not covered by any finite subfamily of the cover. Their union would form an infinite maximal history not covered by the original cover, contradicting the fact that the cylinders cover the entire space.

For every maximal history, the computation of \(Out_K^s\) terminates after finitely many queries to symbols of that history. Therefore, the cylinders of finite prefixes on which the computation has already terminated and the outcome is determined form an open cover of the space of maximal histories. By compactness, there is a finite subcover. The maximum length of the prefixes in that subcover gives a uniform finite observation bound \(N\).

The bound can be found algorithmically under the promise of totality. For each candidate \(N\), effectively enumerate all admissible prefixes of length \(N\), as well as terminal maximal histories of smaller length. There are finitely many of them because the tree is finitely branching. Run the computing machine on each such prefix using a partial oracle. If it requests a symbol beyond the prefix, reject the candidate \(N\); if it outputs an outcome without exceeding the prefix, certify that prefix. The partial simulation must terminate or request an unknown symbol: an infinite computation using only known symbols would contradict totality on any maximal continuation of that prefix. Compactness guarantees a candidate for which all admissible prefixes are certified without exceeding the bound. The search therefore terminates.

After \(N\) has been found, there is a finite set of admissible prefixes, each classified as negative or non-negative. A state \(x\) occurs on some negative maximal history if and only if either some negative prefix already contains \(x\), or some negative prefix ends at a nonterminal state \(u\) from which \(x\) is reachable. If the prefix is terminal, it has no continuation. This condition is decidable: there are finitely many negative prefixes, and \(Reach_K(u,x)\) is decidable by Assumption 2. Therefore, it is decidable whether \(x\) occurs on at least one negative history, that is, whether \(x\in S\setminus E_r\). Hence, membership in \(E_r\) is decidable. \(\square\)

**Consequences and limitations.**

- The theorem covers not only finite graphs but also countably infinite systems, provided they are finitely branching and have decidable finite reachability.
- For a finite graph, the reachability assumption holds automatically; the finite case is a special case of the theorem.
- The promise that the outcome computation is total is an assumption. The theorem does not decide whether an arbitrary program is total.
- Decidability of \(E_r\) does not imply its Presburger-definability in an arbitrary numerical encoding of states.
- If reachability is undecidable, the proof does not provide a decision procedure: the finite observation bound classifies prefixes, but determining whether a continuation through a particular state exists may remain undecidable.

### Counterexample 3.5.10. Decidability of E_r does not imply its Presburger-definability, even with Presburger transitions

Consider the state space \(S=\mathbb N^2\), initial state \(s=(0,0)\), and transition relation

\[
\begin{aligned}
R((a,b),(c,d))\iff{}&
\bigl(a=0\land b=0\land
((c=1\land d=0)\lor(c=2\land d=1))\bigr)\\
&\lor\bigl(a=2\land b\ge1\land c=2\land d=2b\bigr).
\end{aligned}
\]

This relation is Presburger-definable. From the initial state there are exactly two maximal histories:

\[
\pi_+=((0,0),(1,0)),
\]

which is finite and terminates at a terminal state, and

\[
\pi_-=((0,0),(2,1),(2,2),(2,4),(2,8),\ldots),
\]

which is infinite.

Define a total computable outcome function based on the first transition:

\[
Out(\pi_+)=r,\qquad Out(\pi_-)=q,\qquad q\ne r.
\]

The first transition suffices to determine the outcome. Therefore, both classes of histories are effectively open, and the outcome function has a finite witness.

The negative history visits exactly the states

\[
V(\pi_-)=\{(0,0)\}\cup\{(2,2^n):n\in\mathbb N\}.
\]

Consequently,

\[
E_r=\mathbb N^2\setminus
\left(\{(0,0)\}\cup\{(2,2^n):n\in\mathbb N\}\right).
\]

The set \(E_r\) is decidable: membership in the sequence of powers of two can be checked by a finite algorithm. Reachability in this system is also decidable.

However, \(E_r\) is not Presburger-definable. If it were Presburger-definable in \(\mathbb N^2\), its slice at the fixed first-coordinate value \(a=2\) would be Presburger-definable in \(\mathbb N\). This slice is

\[
\{b\in\mathbb N:(2,b)\in E_r\}
=\mathbb N\setminus\{2^n:n\in\mathbb N\}.
\]

One-dimensional Presburger-definable sets are ultimately periodic. The set of powers of two is not ultimately periodic, because the gaps between consecutive elements are unbounded. Its complement is not ultimately periodic either, since the class of ultimately periodic sets is closed under complementation. This is a contradiction.

**Conclusion.** Even the simultaneous satisfaction of the following conditions:

- Presburger-definability of the transition relation;
- finite branching;
- decidability of reachability;
- a total computable outcome function with a finite witness;
- decidability of \(E_r\);

does not guarantee Presburger-definability of \(E_r\). Computability and Presburger-definability are distinct levels of effective definability.

## Translation record

- Theorem 3.5.9 and Counterexample 3.5.10 translated from source version 0.3.77.
- No internal NEC document references or implementation details have been imported.
- Theorem 3.5.9 is marked VERIFIED* only under the explicit finite-branching, effective-successor, and totality-promise assumptions documented in the mathematical review ledger.
- Counterexample 3.5.10 is marked VERIFIED* in the same ledger.
- Independent translation review: pending.
- This file is not approved for release.
