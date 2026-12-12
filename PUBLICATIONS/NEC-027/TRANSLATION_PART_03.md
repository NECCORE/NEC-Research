# NEC-027 — Inevitability Semantics
## Working Translation, Part 03

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Corollaries 3.5.4–3.5.5, Theorem 3.5.6, Theorem 3.5.7, and Counterexample 3.5.8  
**Mathematical review:** Theorem 3.5.6 has a scoped internal check. Theorem 3.5.7 and Counterexample 3.5.8 remain pending.

### Corollary 3.5.4

If there is a history with outcome \(r\) that visits no state absent from all histories whose outcome differs from \(r\), then representing outcome \(r\) by a target set of states is impossible.

In Countermodel 3.5.2, histories \(\pi_0\) and \(\pi_1\) have identical sets of visited states but different outcomes. Thus, every state on \(\pi_0\) also occurs on the negative history \(\pi_1\), and the criterion of Theorem 3.5.3 fails.

### Corollary 3.5.5. Constructive check for a finite family of maximal histories

Suppose \(MaxPaths_K(s)\) is finite and every history is given as a finite state sequence. Then the criterion of Theorem 3.5.3 can be checked by a finite procedure:

1. partition the histories into positive \(\mathcal P_r\) and negative \(\mathcal N_r\) histories;
2. mark every state occurring on at least one negative history;
3. let \(E_r\) be the set of all states not marked in the preceding step;
4. check whether every positive history contains at least one state from \(E_r\).

If the check succeeds, \(G_r=E_r\) is the required target. If at least one positive history does not intersect \(E_r\), no set of states represents outcome \(r\).

The procedure takes time linear in the total length of the explicitly enumerated histories, excluding the cost of comparing states. For a finite acyclic graph with a fixed initial state, the set of maximal histories is finite, so the corollary applies directly. It does not automatically extend to graphs with cycles: there, the set of maximal histories may be infinite and may include infinite paths.

### Theorem 3.5.6. Criterion for representing an outcome by reachability in the history tree

Let \(T_s\) be the set of all finite prefixes of maximal histories from \(s\). For \(h\in T_s\), define the cylinder

\[
[h]=\{\pi\in MaxPaths_K(s):h\preceq\pi\},
\]

where \(h\preceq\pi\) means that \(h\) is an initial segment of \(\pi\).

The cylinders form a basis for the prefix topology on \(MaxPaths_K(s)\). A set of histories is called open if it is a union of such cylinders.

Construct the history tree as follows: its states are the elements of \(T_s\), and a transition \(h\to h'\) means that \(h'\) is obtained from \(h\) by appending one next state of the original system. Maximal paths in this tree naturally correspond to maximal histories of the original system.

Then

\[
\mathcal P_r=\{\pi\in MaxPaths_K(s):Out_K^s(\pi)=r\}
\]

is representable as the set of maximal histories that reach some target set of states in the history tree if and only if \(\mathcal P_r\) is open in the prefix topology.

**Proof.**

**Necessity.** Suppose \(A\subseteq T_s\) is a target set of nodes in the history tree. A history \(\pi\) reaches \(A\) if and only if it has a finite prefix \(h\in A\). Thus, the set of histories that reach \(A\) is

\[
\bigcup_{h\in A}[h].
\]

This is a union of open cylinders and is therefore open.

**Sufficiency.** Suppose \(\mathcal P_r\) is open. By the definition of the prefix topology, there is a family of finite prefixes \(A\subseteq T_s\) such that

\[
\mathcal P_r=\bigcup_{h\in A}[h].
\]

Choose \(A\) as the target set of nodes in the history tree. A maximal history reaches \(A\) exactly when it contains one of these prefixes, that is, exactly when it belongs to \(\mathcal P_r\). \(\square\)

**Consequence and limitation.** Reaching a target set in the history tree is equivalent to having a finite witness for the outcome: after some finite prefix, it is already known that the outcome is \(r\), and no admissible continuation can change that classification. Consequently, properties of infinite histories that cannot be confirmed by a finite prefix are, in general, not representable as reachability of a target even in the history tree.

For example, on the full binary tree of infinite sequences, the property “the symbol \(a\) occurs infinitely often” is not open: after any finite prefix, there are continuations with infinitely many further occurrences of \(a\) and continuations with only finitely many. Therefore, it is not a finite-witness property and cannot be reduced to reaching a target node.

### Theorem 3.5.7. An effectively open class of negative histories yields a co-recursively enumerable set of exceptional states

Fix a computable transition system in which finite prefixes of histories are effectively enumerable and membership of a state in a finite prefix is effectively decidable. Suppose that the class of negative maximal histories

\[
\mathcal N_r=\{\pi\in MaxPaths_K(s):Out_K^s(\pi)\ne r\}
\]

is effectively open in the prefix topology: there is an algorithm enumerating finite prefixes \(h\) for which the entire cylinder \([h]\) consists of negative histories.

Then the set of states occurring on at least one negative maximal history,

\[
S\setminus E_r=\bigcup_{\pi\in\mathcal N_r}V(\pi),
\]

is recursively enumerable. Consequently, \(E_r\) is co-recursively enumerable.

**Proof.** Enumerate all finite prefixes \(h_0\) certified to have cylinders consisting only of negative maximal histories. For each enumerated \(h_0\), effectively enumerate all its finite admissible extensions \(h\). Since \([h]\subseteq[h_0]\), every such extension also has only negative maximal continuations. Enumerate all states occurring in these \(h\).

If a state \(x\) occurs on some negative maximal history \(\pi\), openness guarantees a finite prefix \(h_0\preceq\pi\) whose cylinder consists entirely of negative histories. Extending it to the index of the first (or any chosen) occurrence of \(x\) in \(\pi\) gives one of the enumerated admissible extensions containing \(x\). Hence, the algorithm enumerates every state in \(S\setminus E_r\). The reverse inclusion follows directly because every enumerated extension has only negative maximal continuations. Therefore, \(S\setminus E_r\) is recursively enumerable, and \(E_r\) is co-recursively enumerable. \(\square\)

**Clarification of the assumption.** A sufficient condition for effective openness of \(\mathcal N_r\) is total computability of the outcome function on maximal histories in the following sense: given a history as a sequence, with access to its finite prefixes, an algorithm outputs its value after finitely many queries for every maximal history. In that case, computing a value different from \(r\) is a finite certificate of negative classification. Computability of the transition relation alone is not sufficient.

**Limit of the result.** Co-recursive enumerability does not imply decidability: the theorem does not provide an algorithm that always determines whether an arbitrary state belongs to \(E_r\). Computability of \(E_r\) additionally requires recursive enumerability of \(E_r\) itself or another proved decision criterion. The theorem also does not establish Presburger-definability.

### Counterexample 3.5.8. Computability of the system does not ensure computability of E_r for an arbitrary outcome function

Let \(A\subseteq\mathbb N\) be an arbitrary set. Consider a computable system with states

\[
\{q_n:n\in\mathbb N\}\cup\{x_n:n\in\mathbb N\},
\]

initial state \(q_0\), and transitions

\[
q_n\to q_{n+1},\qquad q_n\to x_n,\qquad x_n\to x_n.
\]

The graph is computable and every vertex has at most two successors. Its maximal histories are the infinite history along the chain \(q_0,q_1,\ldots\), and, for every \(n\), the history that reaches \(q_n\), moves to \(x_n\), and remains there.

Set the outcome of the infinite chain history to \(r\). Set the outcome of the history that moves to \(x_n\) to \(q\ne r\) if and only if \(n\in A\); otherwise, set its outcome to \(r\). Then

\[
x_n\in E_r\iff n\notin A.
\]

Consequently, if \(E_r\) could always be computed from the computable transition graph alone, one could decide an arbitrary set \(A\). For an undecidable \(A\), the set \(E_r\) is also undecidable.

The counterexample does not assert undecidability for computable outcome functions. It establishes the narrower and precise boundary: without an effective restriction on \(Out_K^s\), computability of \(K\) does not control the computational complexity of \(E_r\).

## Translation record

- Corollaries 3.5.4–3.5.5 and Theorems 3.5.6–3.5.7 translated from source version 0.3.77.
- Counterexample 3.5.8 translated from the same immutable source blob.
- Internal dependencies have not been imported.
- Theorem 3.5.7 proof review remains pending, including the effective enumeration and maximal-extension assumptions.
- Independent translation review: pending.
- This file is not approved for release.
