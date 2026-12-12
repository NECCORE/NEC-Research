# NEC-027 — Inevitability Semantics
## Working Translation, Part 05

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Theorem 3.5.11 and Corollaries 3.5.12–3.5.13  
**Publication status:** Corollary 3.5.13 is translated using the corrected relative Presburger-definability statement in source version 0.3.80. Independent translation review remains pending.

### Theorem 3.5.11. Exact reduction of decidability of E_r to a finite set of reachability sources

Retain Assumptions 1 and 3 of Theorem 3.5.9: the system is effectively specified and finitely branching, and the outcome function is totally computable on every maximal history, with effective equality of outcomes. We do not assume Assumption 2, decidability of the full reachability relation.

By the proof of Theorem 3.5.9, a finite observation bound \(N\) can be found effectively. Consider the finite set of admissible prefixes obtained by truncating every maximal history after \(N\) transitions, or at its earlier terminal state. Denote this finite set by \(H_N\). For each \(h\in H_N\), the outcome computation terminates without querying symbols beyond \(h\); therefore, it classifies all maximal continuations of \(h\) unambiguously.

Set

\[
H_N^-=\{h\in H_N:Out(h)\ne r\},
\qquad
F_N^-=\bigcup_{h\in H_N^-}V(h),
\]

where \(V(h)\) is the finite set of states in the prefix \(h\). Let \(B_N^-\) be the set of final states of those prefixes \(h\in H_N^-\) that end in a nonterminal state. This is a finite, effectively computable set.

For a finite set \(B\subseteq S\), define its forward reachability cone by

\[
Cone_K(B)=\{x\in S:\exists u\in B\;Reach_K^*(u,x)\},
\]

where \(Reach_K^*\) permits a path of length zero.

Then the following exact equality holds:

\[
\boxed{
S\setminus E_r=F_N^-\cup Cone_K(B_N^-).
}
\]

**Proof.**

Suppose \(x\notin E_r\). Then there is a negative maximal history \(\pi\) containing \(x\). Its truncated prefix \(h\in H_N\) belongs to \(H_N^-\), because the outcome is already determined by \(h\) and does not depend on the continuation. If \(x\) occurs in \(h\), then \(x\in F_N^-\). If \(x\) occurs after \(h\), there is a finite path from the last state \(u\) of \(h\) to \(x\). The prefix is nonterminal, so \(u\in B_N^-\) and \(x\in Cone_K(B_N^-)\).

Conversely, suppose \(x\in F_N^-\). Then \(x\) occurs in a negative prefix \(h\), and \(h\) has a maximal continuation. Every such continuation is negative because the outcome computation terminated before reading the continuation. Hence \(x\notin E_r\).

Now suppose \(x\in Cone_K(B_N^-)\). There is a negative prefix \(h\in H_N^-\), ending at \(u\), and a finite path from \(u\) to \(x\). This path can be extended to a maximal history. The system is finitely branching, and the finite successor list of each state is effectively computable; fix an order on each such list and choose the first successor at every step. The process either terminates at a terminal state or defines an infinite admissible history. Thus, the existence of a maximal continuation is constructive here and does not require a separate appeal to dependent choice. Every maximal continuation of \(h\) has an outcome different from \(r\). Hence, there is a negative maximal history visiting \(x\), and \(x\notin E_r\). This proves the equality. \(\square\)

### Corollary 3.5.12. Weakening the decidable-reachability condition

Theorem 3.5.9 does not require decidability of the entire binary relation \(Reach_K(u,x)\) on \(S\times S\). It is sufficient to decide membership in

\[
x\in Cone_K(B_N^-)
\]

for the fixed, finite, effectively obtained set of sources \(B_N^-\).

In other words, only one reachability problem from the finite set of boundary sources arising from the classification of histories for the particular \(s\) and \(r\) needs to be solved. Reachability between arbitrary pairs of states may remain undecidable.

The condition is exact for this finite cut: since \(F_N^-\) is finite and effectively specified, Theorem 3.5.11 yields

\[
E_r\text{ is decidable}
\iff
Cone_K(B_N^-)\text{ is decidable}.
\]

Decidability here is understood relative to the adopted effective encoding of states.

**Remark on uniformity of the reverse implications in 3.5.12–3.5.13.** Let the finite exceptional set be

\[
C_N=Cone_K(B_N^-)\cap F_N^-.
\]

The equality in Theorem 3.5.11 directly gives the exact decomposition

\[
Cone_K(B_N^-)=((S\setminus E_r)\setminus F_N^-)\cup C_N.
\]

Therefore, if an explicit finite list of the elements of \(C_N\) is available, the reverse transformation becomes effective:

- a cone decider answers using the \(E_r\) decider for states outside \(F_N^-\), and consults the list \(C_N\) for states inside \(F_N^-\);
- a cone formula is constructed as
  \[
  (\neg E_r(x)\land x\notin F_N^-)\lor x\in C_N.
  \]

The set \(F_N^-\) itself is effectively computable. The unknown additional finite data is precisely \(C_N\). Finiteness of \(C_N\) guarantees that, for each fixed instance, it is decidable and Presburger-definable, but does not guarantee a uniform algorithm for obtaining it from the system description, an \(E_r\) decider, or an \(E_r\) formula.

Consequently, the equivalences in 3.5.12–3.5.13 are statements about decidability and definability of fixed sets. They do not assert a uniform transformation of decision procedures or formulas. The counterexample below shows that \(C_N\) can encode the halting problem even when \(E_r\) is unchanged. The forward implication \(Cone_K(B_N^-)\Rightarrow E_r\), used in Theorems 3.5.29–3.5.30, remains constructive and is unaffected by this qualification. For HIRPN and HIRcTPN, this creates no obstacle. The sets \(B_N^-\) and \(F_N^-\) are finite and effectively obtained; for every finite pair \(b\in B_N^-\), \(f\in F_N^-\), Theorem 4.2 provides a uniform exact-reachability decision procedure. Therefore, \(C_N\) is computable by finitely many reachability checks, and the reverse construction of a cone decider or formula is also uniform within these classes.

**Sufficient condition for uniform reverse construction.** Suppose there is an algorithm that, from the system description and the finite sets \(B_N^-\), \(F_N^-\), computes a number \(L\) with the following property: if a state \(f\in F_N^-\) is reachable from some \(b\in B_N^-\), then it is reachable by a path of length at most \(L\). Then \(C_N\) can be computed effectively by finitely enumerating all paths of length at most \(L\) from sources in \(B_N^-\) to states in \(F_N^-\). The formula

\[
Cone_K(B_N^-)(x)\iff
(\neg E_r(x)\land x\notin F_N^-)\lor x\in C_N
\]

then gives a uniform reverse construction both for a decision procedure and for a Presburger formula, provided a formula for \(E_r\) is given. The effective computation of the bound \(L\) is essential; mere existence of a finite bound without an algorithm to obtain it does not provide uniformity.

**Exact finite object required for reverse construction.** Computing \(C_N\) does not require deciding cone membership for arbitrary states. It is sufficient to decide the finite family of boundary questions:

\[
f\in C_N
\iff
f\in F_N^-\land
\exists b\in B_N^-:\ Reach_K^*(b,f).
\]

This is a finite reachability problem between the sets \(B_N^-\) and \(F_N^-\). In HIRPN and HIRcTPN it is uniformly decidable by a finite number of exact-reachability procedure calls. In the general case, even this finite family of questions can encode the halting problem, as shown by the following counterexample.

### Counterexample to the Uniformity of the Reverse Reduction

Let a deterministic Turing machine \(M\) and an input \(w\) be given. We construct a computable, finitely branching transition system with states \(s\), \(u\), \(x\), \(y\), and \(c_n\) for every natural number \(n\). Fix the explicit encoding \(s=0\), \(u=1\), \(x=2\), \(y=3\), and \(c_n=4+n\).

The transitions are as follows:

- \(s\to u\), \(s\to x\), \(s\to y\), and \(u\to c_0\);
- for every \(n\), the transition \(c_n\to c_{n+1}\) is always present;
- the additional transition \(c_n\to x\) is present if and only if \(M(w)\) halts for the first time after exactly \(n\) steps.

The presence of the additional transition can be determined by a finite simulation of \(M(w)\) for at most \(n\) steps. Hence the transition relation is computable and finitely branching: each state \(c_n\) has either one or two successors. The states \(x\) and \(y\) are terminal.

Let \(\Omega=\{r,q\}\), where \(r\ne q\). The family of outcome functions \(Out_K^z\) is specified by one uniformly computable algorithm taking the initial state \(z\) and a history \(\pi\) as input:

- if \(z=s\), return \(r\) when the first successor is \(y\), and return \(q\) otherwise;
- if \(z=y\), return \(r\);
- for every other initial state, return \(q\).

The algorithm reads at most one symbol of the history, so the common observation bound is \(N=1\). For the initial state \(s\), exactly two length-one prefixes are negative: \((s,u)\) and \((s,x)\). The prefix \((s,u)\) ends at the nonterminal state \(u\), whereas \((s,x)\) ends at the terminal state \(x\). Consequently, \(F_N^- = \{s,u,x\}\) and \(B_N^- = \{u\}\). Thus the exceptional set \(C_N=Cone_K(B_N^-)\cap F_N^-\) is \(\{u\}\) if the machine does not halt, and \(\{u,x\}\) if it does halt.

Every state \(c_n\) is reachable from \(u\). The state \(x\) is reachable from \(u\) if and only if there is an \(n\) for which the transition \(c_n\to x\) is present; this is equivalent to the halting of \(M(w)\). Therefore, membership of \(x\) in \(Cone_K(B_N^-)\) is equivalent to the halting problem.

At the same time, the set of states with inevitable outcome \(r\) does not depend on \(M\) or \(w\): \(E_r=\{y\}\). From \(s\), there are histories with outcome \(q\); from \(u\), every history has outcome \(q\); from \(x\), the outcome is \(q\); from every \(c_n\), the outcome is \(q\); and from \(y\), the outcome is \(r\). Thus, the same decision procedure for \(E_r\) works for every constructed system: it simply tests whether the input state is \(y\). Under the specified encoding, the formula \(z=3\) is likewise one and the same Presburger formula for all instances.

For each fixed instance, the cone itself is also Presburger-definable. Under the specified encoding, its formula is \(z=1\lor z\ge 4\) if the machine does not halt, and \(z=1\lor z=2\lor z\ge 4\) if it halts. Thus, for every individual instance, both a decision procedure and a Presburger formula for the cone exist. However, there is no general effective procedure that, from the system description and the unchanged decision procedure or formula for \(E_r\), constructs a decision procedure or a Presburger formula for the cone.

Indeed, such a procedure would make it possible, from the description of \(M,w\), to obtain a decision procedure for the cone and test state \(x\), or to obtain a cone formula and test whether that formula holds at \(x\). Either method would decide the halting problem. Therefore, the reverse implications in Corollaries 3.5.12–3.5.13 hold for fixed sets, but do not admit a general uniform transformation of decision procedures or formulas.
### Definition. Relative Presburger-definability in the state space

Let states be effectively encoded by distinct tuples in \(\mathbb N^d\), and let \(S\subseteq\mathbb N^d\) be the given state space. A set \(A\subseteq S\) is **relatively Presburger-definable in \(S\)** if there exists a Presburger formula \(\varphi(x)\) in the language of Presburger arithmetic over \(\mathbb N\) such that
\[
A=\{x\in S:\varphi(x)\}.
\]
The formula defines a predicate on state codes, while its domain of interpretation is restricted to \(S\). Complements under this notion are always taken relative to \(S\), not to all of \(\mathbb N^d\). The state space \(S\) itself need not be Presburger-definable.

**Relation to ordinary Presburger-definability.** If the state space \(S\) itself is Presburger-definable in \(\mathbb N^d\), then relative Presburger-definability of subsets of \(S\) is equivalent to their ordinary Presburger-definability as subsets of \(\mathbb N^d\). Indeed, if \(\sigma(x)\) is a Presburger formula defining \(S\), and \(\varphi(x)\) defines \(A\) relative to \(S\), then \(A\) is defined in the ambient space by \(\sigma(x)\land\varphi(x)\). Conversely, any ambient Presburger formula defines a relatively Presburger-definable subset when restricted to \(S\). Thus, in all subsequent results where \(S\) has a Presburger-definable form, the passage between relative and ordinary definability follows from this fact.

### Corollary 3.5.13. Exact criterion for relative Presburger-definability of \(E_r\) under finite outcome observation

Suppose states are effectively encoded by distinct tuples in \(\mathbb N^d\), and equality of states is decidable. Under the assumptions of Theorem 3.5.11:
\[
\boxed{
E_r\text{ is relatively Presburger-definable in }S
\iff
Cone_K(B_N^-)\text{ is relatively Presburger-definable in }S.
}
\]

**Proof.** By Theorem 3.5.11,
\[
S\setminus E_r=F_N^-\cup Cone_K(B_N^-).
\]
Every finite set of tuples in \(\mathbb N^d\), in particular \(F_N^-\) and \(C_N=F_N^-\cap Cone_K(B_N^-)\), is definable by a Presburger formula. Hence it is relatively Presburger-definable in \(S\).

If \(Cone_K(B_N^-)\) is relatively Presburger-definable in \(S\), then the right-hand side of the equality is relatively Presburger-definable in \(S\). Its complement relative to \(S\), namely \(E_r\), is therefore relatively Presburger-definable.

Conversely, suppose \(E_r\) is relatively Presburger-definable in \(S\). Then its complement \(S\setminus E_r\) is relatively Presburger-definable in \(S\). The equality in Theorem 3.5.11 yields
\[
Cone_K(B_N^-)
=
\bigl((S\setminus E_r)\setminus F_N^-\bigr)\cup C_N.
\]
Removing a finite relatively Presburger-definable set and adding a finite set preserve relative Presburger-definability. Therefore \(Cone_K(B_N^-)\) is relatively Presburger-definable in \(S\). Both implications follow. \(\square\)

The equivalence concerns definability of two fixed subsets of a given state space. By itself, it does not provide a uniform algorithm for transforming formulas between different system instances.

## Translation record

- Theorem 3.5.11 and Corollary 3.5.12 translated from source version 0.3.77; Corollary 3.5.13 and its relative-definability definition translated from source version 0.3.80.
- The source's distinction between fixed-instance equivalence and uniform algorithmic transformation is retained.
- Corollary 3.5.13 is translated in its corrected relative form. The earlier counterexample does not contradict the relative statement: in the example, E_r=S is relatively definable in S, and the empty cone is relatively definable in S.
- Internal dependencies are not treated as publication evidence.
- The counterexample to the uniformity of the reverse reduction, present at source lines 498–521, has been restored in this part on 2026-12-03. The translation preserves the explicit state encoding, transition relation, outcome function, finite exceptional set, Presburger descriptions, and halting-problem reduction.
- Independent translation review: pending.
- This file is not approved for release.
