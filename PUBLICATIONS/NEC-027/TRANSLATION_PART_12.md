# NEC-027 — Inevitability Semantics
## Working Translation, Part 12

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Definition 12.1, Theorem 12.2, and the mathematical finite-certificate criterion  
**Editorial boundary:** The source implementation, API, file paths, test counts, and engineering details are excluded from this publication.

## 12. Finite reference criterion

### Definition 12.1. Reachability without prior attainment of the target

Let \(AvoidReach_K(s,G)\) denote the set of states reachable from \(s\) by a finite path none of whose states belongs to \(G\):

\[
AvoidReach_K(s,G)=
\left\{
x\in S\setminus G:
\begin{array}{l}
\exists n\in\mathbb N\;\exists s_0,\ldots,s_n\in S:\\
s_0=s\land s_n=x\\
{}\land(\forall i\le n:\ s_i\notin G)\\
{}\land(\forall i<n:\ R(s_i,s_{i+1}))
\end{array}
\right\}.
\]

If \(s\in G\), this set is empty: the target has already been reached in the initial state.

### Theorem 12.2. Finite criterion for MaxInev

Let \(K=(S,R)\) have a finite state set and let \(s\in S\). Then \(MaxInev_K(s,G)\) is equivalent to the conjunction of the following two conditions:

1. every state in \(AvoidReach_K(s,G)\) has at least one successor in \(S\);
2. the subgraph induced by \(AvoidReach_K(s,G)\) contains no directed cycle.

**Proof.**

**Necessity of Condition 1.** If a state \(x\in AvoidReach_K(s,G)\) has no successor, then the finite path from \(s\) to \(x\) that avoids \(G\) is a finite maximal history avoiding \(G\). This contradicts \(MaxInev_K(s,G)\).

**Necessity of Condition 2.** If the induced subgraph contains a directed cycle, there is a path from \(s\) to a vertex of that cycle that avoids \(G\). Repeating the cycle indefinitely gives an infinite maximal history avoiding \(G\). This also contradicts \(MaxInev_K(s,G)\).

**Sufficiency.** Suppose both conditions hold, but there is a maximal history that does not reach \(G\). Every state on this history belongs to \(AvoidReach_K(s,G)\). If the history is finite, its final state has no successor, contradicting Condition 1. If the history is infinite, then, because \(S\) is finite, some state repeats. The repeated segment forms a directed cycle in the induced subgraph, contradicting Condition 2. Therefore, every maximal history reaches \(G\).

At least one maximal history exists in a finite nonempty graph: a path either reaches a state with no successor or repeats a state and thereby determines an infinite history. Thus, the non-emptiness requirement in the definition of \(MaxInev\) is also satisfied. \(\square\)

### Counterexample to checking every reachable state outside G

Let the states and transitions be

\[
s\to g,\qquad g\to a,\qquad a\to a,
\]

where \(G=\{g\}\).

Every maximal history from \(s\) reaches \(g\) on its first transition, so \(MaxInev_K(s,G)\) is true. State \(a\) is reachable from \(s\), and it has a cycle outside \(G\), but \(a\) can be reached only after \(G\) has already been visited. Therefore,

\[
a\notin AvoidReach_K(s,G),
\]

and this cycle is not a counterexample to inevitability. This shows why the criterion must examine reachability before the first visit to \(G\), rather than all states outside \(G\) that are reachable without restricting the preceding history.

### Finite ranking certificate

For a positive finite certificate, it is sufficient to provide a positive natural-number rank on every state in \(AvoidReach_K(s,G)\) that strictly decreases on every transition between states of this set, and separately confirm that every such state has at least one successor.

A transition from this set to \(G\) completes the process by reaching the target. Strict decrease of the rank excludes an infinite history that remains outside \(G\); the existence of a successor excludes a finite dead end before the target is reached.

For a finite acyclic induced subgraph, such a rank can be assigned by taking one plus the maximum length of a path that remains in the avoiding subgraph. If a state has no successor within the avoiding subgraph, its rank may be \(1\), because all its successors are in \(G\).

## Publication boundary

Only the mathematical content above is included. The following source material is excluded from the public edition:

- implementation source paths;
- implementation API names and signatures;
- internal code structure and private mechanisms;
- test counts, test harness descriptions, and engineering claims;
- claims about implementation completeness that are not themselves mathematical theorems.

The mathematical criterion is reviewed independently of any reference implementation. Passing tests or a successful build would not replace the proof above.

## Translation record

- Definition 12.1, Theorem 12.2, the avoiding-cycle counterexample, and the ranking-certificate criterion translated from source version 0.3.77; source-baseline metadata reconciled to 0.3.80.
- Both directions of Theorem 12.2 were independently checked for finite graphs, including finite terminal histories, infinite avoiding cycles, and cycles reachable only after first reaching the target.
- All implementation details from the source Section 12 are excluded.
- Independent translation review: pending.
- This file is not approved for release.
