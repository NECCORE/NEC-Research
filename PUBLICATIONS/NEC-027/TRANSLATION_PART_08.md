# NEC-027 — Inevitability Semantics
## Working Translation, Part 08

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Theorems 3.5.22–3.5.25  
**Mathematical review:** Scoped internal checks completed; see MATHEMATICAL_REVIEW.md.

### Theorem 3.5.22. Effective semilinearity with fixed thresholds and nonnegative increments

For every finite set of sources \(B\subseteq Q\times\mathbb N^d\), the reachability cone \(Cone_K(B)\) is effectively semilinear. Consequently, under the assumptions of Theorem 3.5.11 and Corollaries 3.5.12–3.5.13, the corresponding set \(E_r\) is effectively Presburger-definable.

**Proof.** For each coordinate \(i\), let

\[
C_i=\max\{c_{e,i}:e\text{ is a rule of the system}\},
\]

and set \(C_i=0\) if there are no positive thresholds. Define the finite abstraction of a counter by

\[
\alpha_i(x_i)=\min(x_i,C_i).
\]

Since all increments are nonnegative, after a transition with weight \(v\), the abstract value is updated deterministically:

\[
\alpha_i'=\min(C_i,\alpha_i+v_i).
\]

Moreover, for every threshold \(c_{e,i}\le C_i\), the condition \(x_i\ge c_{e,i}\) is equivalent to \(\alpha_i(x_i)\ge c_{e,i}\). Thus, whether a rule is enabled is completely determined by the finite control state

\[
Q'=Q\times\prod_{i=1}^{d}\{0,1,\ldots,C_i\}.
\]

Construct a finite weighted automaton on \(Q'\): from state \((q,\alpha)\), add an edge for rule \(e=(q,v,q')\) if all threshold tests hold according to \(\alpha\); the target state is \((q',\alpha')\), and the edge weight is \(v\).

For each source \((q,a)\in B\), the initial control state is \((q,\alpha(a))\). By induction on path length, the automaton admits exactly the rule sequences that are admissible in the original system: the base case follows from the chosen initial abstract state; the induction step follows from the equivalence of the threshold test and the update formula for \(\alpha\). The actual counter vector after a path is the source vector \(a\) plus the sum of its edge weights.

The path language of a finite automaton is regular. By Parikh's theorem, the set of sums of the edge weights is effectively semilinear. Taking a finite union over the finite sets of initial and final control states and over the finite source set preserves effective semilinearity. The resulting set is exactly \(Cone_K(B)\). Corollary 3.5.13 then gives the claimed result for \(E_r\). \(\square\)

**Essential restriction.** Nonnegative increments are a key assumption. If negative increments are allowed, the saturated value \(\alpha\) can no longer be updated using only finite information: subtraction from a state representing “at least \(C_i\)” may bring the counter below the threshold, and the result depends on the unbounded reserve. This larger class already includes vector addition systems with states (VASS): a threshold test \(x_i\ge c\), together with a fixed update, can be reduced to a standard input reserve and fixed output reserve. Reachability sets of general VASS are not guaranteed to be semilinear.

**Boundary under the current results:**

- fixed thresholds \(x_i\ge c\) and fixed \(v\in\mathbb N^d\): effectively semilinear;
- fixed thresholds and signed increments \(v\in\mathbb Z^d\): exactly equivalent to VASS; effectively semilinear through dimension two, with no general result in dimension three;
- negated thresholds, in particular \(x_i=0\): a separate, stronger control primitive; with two independent zero tests, general reachability is undecidable.

The theorem does not cover thresholds depending on counter values or time, variable thresholds, comparisons between different coordinates, or negative increments.

### Theorem 3.5.23. Transferring VASS non-semilinearity to the inevitable-outcome set

Let \(V\) be a finite-control VASS of dimension \(d\) with initial configuration \(b=(q_0,a)\), and let its reachability cone

\[
R_V=\{x\in Q\times\mathbb N^d:b\;Reach_V^*\;x\}
\]

be non-semilinear. Then one can effectively construct a finite-control system \(K\), an initial state \(s\), two distinct outcomes \(r_0,r_1\), and a total computable outcome function \(Out_K^s\) such that the outcome is determined by the first transition and the set \(E_{r_0}\) is not Presburger-definable. Moreover, membership in \(E_{r_0}\) is decidable if reachability in the original VASS is decidable.

**Construction.** Add two new control states \(q_s,q_g\), neither belonging to \(Q\). The initial state of the new system is \(s=(q_s,0)\). Add two transitions:

\[
(q_s,0)\longrightarrow(q_0,a),
\qquad
(q_s,0)\longrightarrow(q_g,0).
\]

All transitions of the original VASS are retained unchanged. State \(q_g\) is terminal. There are no other transitions from \(q_s\).

For every maximal history \(\pi\) from \(s\), define

\[
Out_K^s(\pi)=
\begin{cases}
r_0,&\text{if the first transition leads to }(q_g,0),\\
r_1,&\text{if the first transition leads to }b.
\end{cases}
\]

Here \(r_0\ne r_1\). The outcome function is total, is effectively computed from the prefix of length one, and does not depend on the subsequent behavior of the VASS. Both branches have maximal continuations, and the branch to \(q_g\) terminates immediately.

For \(N=1\), there is exactly one negative prefix, \(h_b=(s,b)\). Since \(R_V\) is non-semilinear, \(b\) is not a terminal configuration. Therefore, in the notation of Theorem 3.5.11,

\[
F_N^-=\{s,b\},\qquad B_N^-=\{b\}.
\]

The reachability cone from \(b\) in the extended system coincides with \(R_V\), since no transition from an original control state reaches either new state \(q_s\) or \(q_g\). By Theorem 3.5.11,

\[
S_K\setminus E_{r_0}
=\{s,b\}\cup R_V
=\{s\}\cup R_V,
\]

because \(b\in R_V\).

If \(E_{r_0}\) were Presburger-definable, its complement would also be Presburger-definable; removing the finite singleton \(\{s\}\) would make \(R_V\) Presburger-definable. This contradicts the assumption. Hence \(E_{r_0}\) is not Presburger-definable. \(\square\)

**Corollary.** For the general class of finite-control systems with signed increments and fixed thresholds, Presburger-definability of \(E_r\) is not guaranteed already in dimension three. In the constructed example, however, membership in \(E_{r_0}\) is decidable: it reduces to checking membership of a finite state and deciding reachability in the original VASS. Thus, decidability of membership, computability of a set, and existence of a Presburger formula are three different properties.

**What this theorem is not.** It does not prove undecidability of membership in \(E_r\), does not claim that every \(E_r\) for a three-dimensional VASS is non-semilinear, and does not transfer the negative result to systems with a different outcome semantics or without the assumptions of Theorem 3.5.11.

### 3.5.24. Effective Presburger-definability for flat systems

Consider a finite-control system \(K=(Q,d,T)\), where \(Q\) is finite, counters take values in \(\mathbb N^d\), and each rule \(e:q\to q'\) has a fixed vector \(v_e\in\mathbb Z^d\) and a finite set of fixed threshold tests

\[
x_i\ge c_{e,i},\qquad c_{e,i}\in\mathbb N.
\]

The rule maps \(x\) to \(x+v_e\) and is enabled if and only if all threshold tests hold and \(x+v_e\in\mathbb N^d\).

### Definition 3.5.24. Flat control graph

The control graph of the system is flat if:

1. each vertex belongs to at most one simple directed cycle;
2. there is at most one transition between each ordered pair of vertices.

**Theorem 3.5.24.** If the control graph of \(K\) is flat, then the reachability relation

\[
Reach_K^*((q,x),(q',x'))
\]

is effectively definable by a Presburger-arithmetic formula for every \(q,q'\in Q\) and every finite dimension \(d\). Consequently, for every finite effectively specified source set \(B\subseteq Q\times\mathbb N^d\), the cone \(Cone_K(B)\) is effectively Presburger-definable. Under the assumptions of Theorem 3.5.11 and Corollaries 3.5.12–3.5.13, the corresponding set \(E_r\) is also effectively Presburger-definable.

**Proof.** Each rule is described by a conjunction of Presburger conditions:

\[
\bigwedge_i x_i\ge c_{e,i}
\quad\land\quad
\bigwedge_i x'_i=x_i+v_{e,i}
\quad\land\quad
\bigwedge_i x'_i\ge0.
\]

This is a special case of a flat relational counter system. For such systems, Comon and Jurski proved effective Presburger-definability of the transitive reachability relation: for every pair of control states \(q,q'\), one can effectively construct a formula \(\varphi_{q,q'}(x,x')\) equivalent to reachability between the corresponding configurations [CJ98; Theorem 1.4.3 as stated in Section 1.4.3 of S. Demri, *Decidable Problems for Counter Systems*].

**Primary source.** H. Comon and Y. Jurski. “Multiple Counters Automata, Safety Analysis and Presburger Arithmetic.” CAV 1998, Lecture Notes in Computer Science, vol. 1427, pp. 268–279. DOI: https://doi.org/10.1007/BFb0028751. The flat relational counter-system result is also stated as Theorem 1.4.3 in S. Demri, *Decidable Problems for Counter Systems*, Section 1.4.3.

For a finite source set \(B\), the cone formula is a finite disjunction:

\[
Cone_K(B)(q',x')
\iff
\bigvee_{(q,a)\in B}\varphi_{q,q'}(a,x').
\]

Substituting each fixed vector \(a\) preserves Presburger arithmetic, and a finite disjunction is again a Presburger formula. Hence \(Cone_K(B)\) is effectively Presburger-definable. Corollary 3.5.13 then implies effective Presburger-definability of \(E_r\). \(\square\)

**Scope limitation.** Flatness of the graph is a sufficient structural condition, not a necessary one. A system with nested cycles may still have a semilinear reachability set and admit a finite representation of paths without nested cycles; such systems require a separate analysis of flatability. The mere presence of nested cycles does not prove non-semilinearity. The theorem does not impose a dimension-two restriction.

**What this theorem is not.** It does not claim that all signed-increment systems are semilinear; that every graph with multiple cycles is undecidable; that flatness is necessary for Presburger-definability; or that a particular instance outside this class has no Presburger formula.

### Theorem 3.5.25. Decidability of Presburger-definability for signed-increment systems

Consider a finite-control system with configurations \(Q\times\mathbb N^d\). Each rule \(e:q\to q'\) has a fixed increment \(v_e\in\mathbb Z^d\) and fixed lower thresholds \(c_{e,i}\in\mathbb N\). A rule is applicable to \(x\) if

\[
x_i\ge c_{e,i}\quad\text{and}\quad x+v_e\in\mathbb N^d,
\]

after which the configuration changes to \((q',x+v_e)\). Let \(B\subseteq Q\times\mathbb N^d\) be a finite effectively specified set of initial configurations.

**Theorem 3.5.25.** There is an algorithm that, for such a system and finite set \(B\):

1. decides whether the reachability cone \(Cone_K(B)\) is semilinear, that is, Presburger-definable;
2. if it is Presburger-definable, constructs a finite semilinear presentation and an equivalent Presburger-arithmetic formula;
3. if the assumptions of Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 hold, thereby decides whether the corresponding set \(E_r\) is Presburger-definable and constructs a formula for it in the positive case.

The theorem allows arbitrary finite dimension, arbitrary finite control, and nested cycles. It imposes no flat-control-graph restriction.

**Proof.** Reduce the given system to an ordinary Petri net, equivalent to a VAS, and apply the effective reachability-set decomposition algorithm of Guttenberg, Raskin, and Esparza [GRE23].

For every control state \(q\in Q\), introduce a separate control place \(p_q\). The encoding invariant requires exactly one token among the control places: one control place contains one token and all others are empty. The counters of the original system are encoded by separate places. Configuration \((q,x)\) is encoded by a marking with one token in \(p_q\) and counter vector \(x\).

For a rule \(e:q\to q'\) with increment \(v_e\) and thresholds \(c_{e,i}\), define the input vector

\[
a_{e,i}=\max\{c_{e,i},-v_{e,i},0\},
\]

and output vector

\[
b_{e,i}=a_{e,i}+v_{e,i}.
\]

By construction, \(a_{e,i},b_{e,i}\in\mathbb N\). The Petri-net transition consumes vector \(a_e\), produces vector \(b_e\), consumes one token from \(p_q\), and produces one token in \(p_{q'}\).

This transition is enabled exactly when

\[
x_i\ge a_{e,i}
\iff
x_i\ge c_{e,i}\ \land\ x_i+v_{e,i}\ge0.
\]

After the transition, the counters change by

\[
x-a_e+b_e=x+v_e,
\]

and the control token moves from \(p_q\) to \(p_{q'}\). Thus, the encoding preserves both the enabling condition of every transition and its result exactly. Invalid control states and configurations with multiple control tokens are unreachable from a valid initial marking.

For the finite source set \(B\), introduce a new initial place \(p_{\mathrm{init}}\) with one token. For each \((q,a)\in B\), add a transition that consumes this token and produces one token in \(p_q\), together with vector \(a\) in the counter places. After this initialization transition, the net reaches exactly the encoding of one of the configurations in \(B\). Let \(M_{\mathrm{init}}\) be the initial marking with one token in \(p_{\mathrm{init}}\), and let \(Enc(q,x)\) be the marking encoding configuration \((q,x)\). The control-place invariant and exactness of the transitions give the exact equality of the full Petri-net reachability set:

\[
Reach_N(M_{\mathrm{init}})
=
\{M_{\mathrm{init}}\}\cup
\{Enc(q,x):(q,x)\in Cone_K(B)\}.
\]

The map \(Enc\) is an affine embedding of configurations into the marking space: counter coordinates are preserved, while the finite control component is encoded by a finite set of coordinates with exactly one token. The image of a semilinear set under this embedding is semilinear; the reverse projection of the reachable marking set to the counter coordinates and finite control component also preserves Presburger-definability. Adding or removing the single initial marking \(M_{\mathrm{init}}\) does not change semilinearity. Therefore, the full reachability set of the Petri net is semilinear if and only if \(Cone_K(B)\) is semilinear.

Guttenberg, Raskin, and Esparza proved that the reachability set of a VAS admits an effectively computable finite partition into sets with a controlled hybridlinear structure; this decomposition yields an algorithm deciding whether the reachability set is semilinear [GRE23, Theorem 1.1 and its corollary]. If the answer is positive, the computed partition yields a finite semilinear presentation; if negative, the partition contains a nonempty component proven to be non-semilinear. Applying this algorithm to the constructed Petri net decides Presburger-definability of \(Cone_K(B)\).

Finally, by the criterion of Corollary 3.5.13, Presburger-definability of \(Cone_K(B_N^-)\) is equivalent to Presburger-definability of \(E_r\). In the positive case, the formula for \(E_r\) is obtained from the cone formula using finite Boolean operations and adding or removing the finite set \(F_N^-\), as in Theorem 3.5.11. This completes the proof. \(\square\)

**Connection with flatability.** Leroux's result [Ler13] establishes that a VASS with a Presburger-definable reachability set admits a finite covering of its reachable configurations by linear path schemes. Therefore, for positive instances of Theorem 3.5.25, a finite representation without nested cycles exists even when the original control graph has nested cycles. The GRE23 theorem provides an algorithmic test for semilinearity; Leroux's theorem explains the structural reason that a finite covering by path schemes exists. These are different statements and must not be substituted for one another.

**Scope limitation.** The theorem decides Presburger-definability of the reachability cone and \(E_r\) for the specified class of systems. It does not claim that every such set is semilinear, and it does not restrict the dimension to two. A negative answer means that no Presburger formula exists; by itself, it does not mean that membership in the set is undecidable.

**References.**

- [GRE23] R. Guttenberg, M. Raskin, J. Esparza. “Geometry of Reachability Sets of Vector Addition Systems.” CONCUR 2023, LIPIcs 279, Article 6. Theorem 1.1 and the semilinearity-decision algorithm: https://doi.org/10.4230/LIPIcs.CONCUR.2023.6
- [CJ98] H. Comon and Y. Jurski. “Multiple Counters Automata, Safety Analysis and Presburger Arithmetic.” CAV 1998, LNCS 1427, pp. 268–279. DOI: https://doi.org/10.1007/BFb0028751
- [Ler13] J. Leroux. “Presburger Vector Addition Systems.” LICS 2013, pp. 23–32. DOI: https://doi.org/10.1109/LICS.2013.7. Result: if the reachability set is Presburger-definable, the VAS is flatable, and acceleration methods effectively compute a Presburger formula.

## Translation record

- Theorems 3.5.22–3.5.25 translated from source version 0.3.77.
- The finite abstraction, VASS-to-\(E_r\) construction, flat relational counter-system result, and Petri-net reduction were independently checked.
- The specialized state space \(Q\times\mathbb N^d\) is Presburger-definable, so relative Presburger-definability coincides with ambient Presburger-definability by the equivalence established in source version 0.3.80.
- Independent translation review: pending.
- This file is not approved for release.
