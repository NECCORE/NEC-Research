# NEC-027 — Inevitability Semantics

**Author:** ISAMUXAMEDOV ILYOSJON IRKINOVICH  
**Edition:** Preliminary public-review edition 0.1.3  
**Source baseline:** 0.3.80  
**Source blob:** `7f514897a4630f2b4c203a0dc1fbe8c2d9246117`  
**Review status:** Not peer-reviewed; independent translation review pending  

## Abstract

This paper develops a formal account of inevitability in transition systems and distinguishes the inevitability of an outcome from the necessity or uniqueness of an individual transition. The semantics is defined over admissible maximal histories, including finite terminal histories, and makes explicit the roles of the initial state, transition relation, outcome function, and observation horizon. For computable finitely branching systems with a total computable outcome function under the stated assumptions, the paper establishes a finite-observation reduction of the complement of an inevitable-outcome set to a finite set of states and a forward reachability cone from finitely many boundary sources. It then examines decidability and Presburger-definability across several classes of counter and Petri-net transition systems, while distinguishing fixed-instance equivalences from uniform effective transformations. A counterexample reduces the latter uniformity question to the halting problem. Further sections address event and process inevitability, model-relative claims, avoidance, probability, finite-state criteria, and the still-open formalization obligations for the Constraint Field and transition-coverage conditions. The results are presented with explicit assumptions and scope limitations.

**Keywords:** inevitability; transition systems; maximal histories; reachability; computability; Presburger arithmetic; vector addition systems; Petri nets; hierarchical zero tests; formal semantics.

> This assembled document is published to invite independent examination. It is not a final paper, peer-reviewed publication, or certification that every statement and proof is correct. The source document remains a working normative text and continues to evolve.

## Editorial and scope notice

This English text is assembled from the fourteen working translation files in this repository. It preserves the current publication boundary: internal cross-references and implementation material are excluded; Sections 9–10 are presented as an open formalization and coverage contract; Section 11 is excluded; Section 12 includes mathematical content only; Section 13 is scope-limited; Section 14 is an internal checklist and is not reproduced.

**Revision note (0.1.3):** Corrects the publication artifact assembly. The previously delivered 36-page PDF ended in the middle of the proof of Theorem 3.5.30 because the export input was incomplete. This revision preserves the mathematical content of assembled Markdown version 0.1.2, adds explicit author attribution to the source document, and requires the PDF to be regenerated from the complete file. No new mathematical result or independent certification is claimed.

The source baseline is identified by version and immutable Git blob. Earlier source versions are mentioned only where necessary to explain a corrected historical proof or editorial change. Such historical notes do not replace review against the current baseline.

Reviewers are invited to identify precise errors, missing hypotheses, invalid inferences, counterexamples, ambiguous notation, unsupported citations, or translation mismatches. See [REVIEWER_GUIDE.md](../../REVIEWER_GUIDE.md).

---

<!-- Assembled from TRANSLATION_PART_01.md -->

## 1. Purpose and correction of the initial semantics

The central concept of NEC is **inevitability**. The necessity of an individual transition is a narrower formal property and must not be substituted for the inevitability of an outcome, event, or process.

A local question may ask whether the immediate transition from a state \(x\) to a state \(y\) is the same in every model of a specified class. This is a legitimate question about a single step. However, even a unique immediate transition does not prove that a later outcome is inevitable: the subsequent trajectory may branch. Conversely, one and the same outcome may be inevitable even when there are many different paths leading to it.

Accordingly, NEC distinguishes:

1. **Necessity of an immediate transition** — a property of a single step.
2. **Inevitability of an outcome** — a property of all admissible maximal histories; a bounded horizon is a separate qualification.
3. **Inevitability of an event or process** — a property stating that an event occurs or that a process passes through a specified region or sequence of stages.
4. **Inevitability relative to a model or class of models** — a claim made within a formally specified domain of admissible histories.
5. **Objective inevitability** — a claim about reality that cannot be obtained without a separate justification of the adequacy and completeness of the model.

The term *necessity* is retained where the subject is genuinely a formal relation of necessity within a specified class of models. It is not used as a synonym for the central concept of NEC.

## 2. A basic model of histories

Let a transition system be given by

\[
K=(S,R,S_0),
\]

where \(S\) is a set of states, \(R\subseteq S\times S\) is the immediate-transition relation, and \(S_0\subseteq S\) is the set of admissible initial states.

An admissible history is a finite or infinite sequence of states

\[
\pi=s_0,s_1,s_2,\ldots
\]

such that, for every adjacent pair of indices \(i\), the relation \(R(s_i,s_{i+1})\) holds. The set of histories beginning at a fixed state \(s\) is denoted by \(Paths_K(s)\). A global history of the model additionally begins at a state in \(S_0\).

The primary semantics of NEC uses all maximal histories, including finite terminal histories. Semantics restricted to infinite histories and semantics over a fixed horizon are separate refinements. A dead end must not be silently treated either as success or as an infinite self-loop.

For a finite horizon \(h\in\mathbb N\), let \(Paths_K^h(s)\) denote the set of admissible prefixes consisting of exactly \(h\) transitions from \(s\). The horizon is part of the inevitability claim, not merely a technical detail of its computation.

---

<!-- Assembled from TRANSLATION_PART_02.md -->

## 3. Inevitability of an outcome

Let \(G\subseteq S\) be the set of states regarded as the target outcome.

### Definition 3.1. Inevitability of reaching G on prefixes of length h

\[
Inev_K^h(s,G)\iff Paths_K^h(s)\ne\varnothing
\land
\forall\pi\in Paths_K^h(s):\exists j\in\{0,\ldots,h\}:\pi_j\in G.
\]

Here, \(Paths_K^h(s)\) contains all admissible finite prefixes having exactly \(h\) transitions; they need not be extended to infinite histories. Thus, the definition checks only branches that admit at least \(h\) transitions. A finite maximal history that terminates before \(h\) is not included in this set; a finite maximal history of exactly \(h\) transitions may be included. Definition 3.2 below applies to the primary semantics, which accounts for all finite and infinite maximal histories. Non-emptiness excludes vacuous truth caused by the absence of prefixes of the specified length.

### Definition 3.2. Inevitability of reaching G on all maximal histories

A history may be finite or infinite. Every infinite history is maximal with respect to length. A finite history \(\pi=s_0,\ldots,s_n\) is maximal if and only if \(s_n\) has no admissible successor. Let \(MaxPaths_K(s)\) denote the set of all maximal histories from \(s\). The meaningful definition of inevitability separately requires this set to be non-empty; in an arbitrary state space, the existence of a maximal history must not be silently assumed without suitable continuation or choice conditions.

\[
MaxInev_K(s,G)\iff MaxPaths_K(s)\ne\varnothing
\land
\forall\pi\in MaxPaths_K(s):\exists j\in Dom(\pi):\pi_j\in G.
\]

\(Dom(\pi)\) is the set of state indices of a history: for a finite history \(s_0,\ldots,s_n\), it is \(\{0,\ldots,n\}\); for an infinite history, it is \(\mathbb N\). Thus, a finite termination counts as successful if the target was reached at or before the terminal state. A finite maximal history that terminates outside \(G\) is a counterexample.

For a finite horizon, define \(MaxPrefixes_K^h(s)\) as the set of prefixes obtained from each maximal history: the first \(h\) transitions if the history is at least that long, or the entire finite history if it terminates earlier. Then

\[
MaxInev_K^h(s,G)\iff MaxPrefixes_K^h(s)\ne\varnothing
\land\forall\sigma\in MaxPrefixes_K^h(s):
\exists j\in Dom(\sigma):\sigma_j\in G.
\]

This definition does not discard short finite terminal branches.

**Normative choice for the NEC core.** The primary property of outcome inevitability in NEC is \(MaxInev_K(s,G)\) from Definition 3.2. For a set of initial states \(S_0\), it is applied to every initial state:

\[
MaxInev_K(S_0,G)\iff S_0\ne\varnothing\land\forall s\in S_0:MaxInev_K(s,G).
\]

Definition 3.1 (a fixed horizon over histories of length \(h\)) and Definition 3.3 (infinite histories only) are separate properties and do not replace the primary semantics. Definition 3.4 specifies stable residence and is likewise not synonymous with reaching the target. If \(MaxPaths_K(s)=\varnothing\), a positive conclusion is prohibited: the model does not guarantee the existence of the outcomes under consideration.

### Definition 3.3. Inevitable finite-time reachability without a uniform finite bound among infinite histories

\[
Inev_K(s,G)\iff Paths_K^\omega(s)\ne\varnothing
\land\forall\pi\in Paths_K^\omega(s):\exists j\ge0:\pi_j\in G.
\]

This means that every admissible infinite history eventually reaches \(G\). This definition alone does not imply the existence of a single finite \(h\) that works for all histories.

### Definition 3.4. Inevitable residence in G after horizon h on infinite histories

\[
StableInev_K^h(s,G)\iff Paths_K^\omega(s)\ne\varnothing
\land\forall\pi\in Paths_K^\omega(s):\forall j\ge h:\pi_j\in G.
\]

Non-emptiness of the set of infinite histories is explicit. Finite maximal histories are not evaluated by this infinite-tail property; they require a separate terminal property. Reaching the target and remaining in it are different properties. Entering \(G\) and subsequently leaving it does not establish stable inevitability.

### Definition 3.5. Inevitability of one outcome

Reaching a target set \(G\) describes the inevitability of an event or a state property. A different research question arises when admissible scenarios may pass through different states and perform different actions while producing the same final outcome.

To describe this case explicitly, introduce a set of outcomes \(\Omega\) and a symbol \(\bot\), meaning that the outcome is undefined or not obtained for the history in question. For a fixed system and initial state, define an outcome function:

\[
Out_K^s:MaxPaths_K(s)\longrightarrow\Omega\cup\{\bot\}.
\]

The function \(Out_K^s\) is part of the model of the problem under study. It must uniquely specify the outcome associated with every maximal history. For finite computations, the outcome is usually determined by the terminal state; for infinite histories, the method of determining the outcome must be specified separately. A finite outcome must not be silently assigned to an infinite history.

An outcome \(r\in\Omega\) is inevitable from \(s\) if

\[
OutcomeInev_K(s,r)\iff
MaxPaths_K(s)\ne\varnothing
\land\forall\pi\in MaxPaths_K(s):Out_K^s(\pi)=r.
\]

The set of outcomes admitted by the model from \(s\) is

\[
Outcomes_K(s)=\{Out_K^s(\pi):\pi\in MaxPaths_K(s)\}.
\]

Consequently, \(r\) is the unique inevitable outcome if and only if

\[
Outcomes_K(s)=\{r\}.
\]

The value \(\bot\) is included in the outcome set on the same footing as other values. Therefore, even one maximal history on which the outcome is not obtained or is undefined excludes the inevitability of every \(r\in\Omega\).

### Lemma 3.5.1. Uniqueness of an inevitable outcome

If \(r,q\in\Omega\), \(r\ne q\), and \(MaxPaths_K(s)\ne\varnothing\), then \(OutcomeInev_K(s,r)\) and \(OutcomeInev_K(s,q)\) cannot both hold.

**Proof.** At least one maximal history \(\pi\) exists. The first assertion would imply \(Out_K^s(\pi)=r\), while the second would imply \(Out_K^s(\pi)=q\). This contradicts \(r\ne q\) and the fact that \(Out_K^s\) is a function. \(\square\)

**Example: \(2+3\).** Suppose admissible computational scenarios may differ in their intermediate actions and states, but the outcome function of every maximal history returns \(5\). Then

\[
Outcomes_K(s)=\{5\},\qquad OutcomeInev_K(s,5).
\]

The inevitability of outcome \(5\) does not require a unique computational path.

**Connection with Definition 3.2.** If, for an outcome \(r\), there is a set of states \(G_r\subseteq S\) such that for every maximal history

\[
Out_K^s(\pi)=r\iff
\exists j\in Dom(\pi):\pi_j\in G_r,
\]

then

\[
OutcomeInev_K(s,r)\iff MaxInev_K(s,G_r).
\]

Thus, the inevitability of one outcome is a special case of inevitability of reaching a target property when the outcome is correctly represented by states of the model.

In general, these notions must not be identified. All scenarios may inevitably pass through one event and then terminate with different outcomes. Conversely, the same outcome may be produced by different paths without there being a single common intermediate state that represents the outcome itself.

### Countermodel 3.5.2. The outcome may depend on the order of states, not on the set of visited states

Consider a system with states \(s,a,b,t\) and transitions

\[
s\to a,\quad s\to b,\quad
a\to b,\quad b\to a,\quad
a\to t,\quad b\to t,
\]

where \(t\) is terminal.

It has two maximal histories:

\[
\pi_0=(s,a,b,t),\qquad\pi_1=(s,b,a,t).
\]

Define the outcome function so that \(Out(\pi_0)=0\), \(Out(\pi_1)=1\), and \(Out(\pi)=\bot\) for any other maximal history.

The sets of visited states are identical:

\[
\{\pi_0(j):j\in Dom(\pi_0)\}
=
\{\pi_1(j):j\in Dom(\pi_1)\}
=
\{s,a,b,t\}.
\]

Therefore, for any set of states \(G_0\), either both histories visit \(G_0\), or neither does. No \(G_0\) can be chosen so that \(\pi_0\) reaches \(G_0\) while \(\pi_1\) does not. Hence, in this model, the condition \(Out(\pi)=0\) cannot be represented by reaching a set of states.

The countermodel shows that a history-dependent outcome may contain information about the order in which a scenario proceeds, which cannot be recovered solely from the set of visited states. Therefore, reduction to \(MaxInev_K(s,G_r)\) is not general and requires a separate representability condition.

### Theorem 3.5.3. Exact criterion for representing an outcome by a target set of states

Fix a system \(K\), an initial state \(s\), and an outcome \(r\in\Omega\). Define

\[
\mathcal P_r=\{\pi\in MaxPaths_K(s):Out_K^s(\pi)=r\},
\qquad
\mathcal N_r=\{\pi\in MaxPaths_K(s):Out_K^s(\pi)\ne r\},
\]

and let \(V(\pi)=\{\pi_j:j\in Dom(\pi)\}\) be the set of states visited by history \(\pi\). Define the set of states that occur on no negative history:

\[
E_r=S\setminus\bigcup_{\pi\in\mathcal N_r}V(\pi).
\]

Then there exists a set \(G_r\subseteq S\) such that, for all maximal histories from \(s\),

\[
Out_K^s(\pi)=r\iff
\exists j\in Dom(\pi):\pi_j\in G_r,
\]

if and only if every history with outcome \(r\) visits at least one state in \(E_r\):

\[
\forall\pi\in\mathcal P_r:\quad V(\pi)\cap E_r\ne\varnothing.
\]

**Proof.**

**Necessity.** Suppose such a set \(G_r\) exists. No history in \(\mathcal N_r\) can visit \(G_r\), since it would then reach the target set, which by the equivalence would imply outcome \(r\). Therefore,

\[
G_r\subseteq E_r.
\]

Every history \(\pi\in\mathcal P_r\) must visit \(G_r\), and therefore also visits \(E_r\).

**Sufficiency.** Suppose every history in \(\mathcal P_r\) visits \(E_r\). Choose \(G_r=E_r\). By the definition of \(E_r\), no history in \(\mathcal N_r\) visits \(G_r\). By assumption, every history in \(\mathcal P_r\) visits \(G_r\). The required equivalence follows. \(\square\)

The theorem gives an exact criterion for fixed \(K,s,r\), without assuming that the graph is finite, that histories are finite, or that \(G_r\) is computable. It characterizes the existence of a set of states; it does not by itself assert that this set is effectively describable, decidable, or Presburger-definable. Such additional requirements need separate conditions.

---

<!-- Assembled from TRANSLATION_PART_03.md -->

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

---

<!-- Assembled from TRANSLATION_PART_04.md -->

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

---

<!-- Assembled from TRANSLATION_PART_05.md -->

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

---

<!-- Assembled from TRANSLATION_PART_06.md -->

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

---

<!-- Assembled from TRANSLATION_PART_07.md -->

### 3.5.18. Signed increments and preservation of non-negativity: connection with vector addition systems

Consider a class separate from those in Theorems 3.5.14–3.5.17. Let \(Q\) be finite, \(x\in\mathbb N^d\), and let every rule \(e=(q,v,q')\) have a fixed vector \(v\in\mathbb Z^d\). A rule is enabled at configuration \((q,x)\) if and only if \(x+v\in\mathbb N^d\); the resulting configuration is \((q',x+v)\). No additional coordinate tests are present in this model.

This model is a vector addition system with states (VASS); a VAS without control states is a special case. The Parikh-theorem argument from Theorem 3.5.14 does not directly apply: the language of admissible rule sequences is not, in general, merely the path language of a finite automaton, because whether the next rule is enabled depends on the accumulated counter vector.

**Exact dimensional boundary.** Two models must be distinguished; they must not be grouped under the undifferentiated phrase “VAS/VASS”:

- For VASS with finite control, reachability sets are effectively semilinear in dimensions at most two; a VASS with a non-semilinear reachability set already exists in dimension three.
- For VAS without finite control, the classical Hopcroft–Pansiot result establishes effective semilinearity through dimension five and gives a non-semilinear example in dimension six.

Thus, the “five/six” boundary applies to VAS, not to general VASS. For the finite-control model considered here, the correct boundary for the general positive statement is “two/three”.

**Exact VASS equivalence.** For a rule with fixed thresholds \(x_i\ge c_i\) and increment \(v_i\in\mathbb Z\), its enabling condition consists of two requirements: \(x_i\ge c_i\) and \(x_i+v_i\ge0\). For each coordinate, set

\[
a_i=\max(c_i,-v_i,0),\qquad b_i=a_i+v_i.
\]

Then \(a_i,b_i\in\mathbb N\), and the rule is enabled exactly when \(x\ge a\), mapping \(x\) to \(x-a+b=x+v\). This is a standard VASS transition with input vector \(a\) and output vector \(b\). Conversely, every VASS transition with input vector \(a\) and output vector \(b\) is expressed by the fixed test \(x\ge a\) and increment \(v=b-a\). Therefore, finite-control systems with fixed thresholds and signed increments have exactly the expressive power of VASS.

Even if a strictly positive threshold is required in every coordinate, VASS can be reproduced by the shift \(y=x+\mathbf1\) and tests \(y_i\ge1\): the condition \(y+v\ge\mathbf1\) is equivalent to \(x+v\ge\mathbf0\). Thus, forbidding zero thresholds does not change this equivalence and does not restore general semilinearity.

Known VASS results give the exact dimensional boundary for the general class: reachability sets are effectively semilinear in dimensions at most two; a non-semilinear example exists in dimension three.

**Exact qualification.** Decidability of the general VASS reachability problem is not the same as semilinearity of its reachability set. Non-semilinearity does not imply that the set is non-computable or that point membership is undecidable. To transfer a result to \(E_r\), the reduction conditions in Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 and the outcome function \(Out_K^s\) must be checked separately.

Theorem 3.5.18 establishes a negative boundary for universal effective-semilinearity claims: for finite-control signed-increment systems, it already occurs in dimension three. This does not mean that every three-dimensional system is non-semilinear, nor does it exclude positive subclasses or individual instances with semilinear reachability sets.

### 3.5.19. Threshold tests and zero tests: separating the operations

Suppose a finite set of rules uses fixed tests \(x_i\ge c\), where \(c\in\mathbb N\) is a specification constant. Each such local condition is Presburger-definable. However, Presburger-definability of an individual transition relation does not imply Presburger-definability of its transitive closure or reachability set. Therefore, no general positive result follows from the syntactic form of the local conditions alone.

The following must be distinguished:

1. **Positive threshold** \(x_i\ge c\) with fixed \(c>0\). It checks for a minimum available reserve and is not, by itself, a zero test.
2. **Zero test** \(x_i=0\), equivalent to \(\neg(x_i\ge1)\). It checks the absence of a resource and is a substantially stronger control primitive.
3. **Range test** \(a\le x_i\le b\) and negation of a positive threshold. These may include an exact zero test and must be classified by the actual available predicates, not by the label “threshold”.

Two independent unbounded counters with increment, decrement when positive, and exact zero-test operations can simulate a two-counter Minsky machine. Therefore, in the full class of such programs, reachability of a halting configuration is undecidable. Consequently, there can be no effective universal procedure that, for every instance, constructs an equivalent Presburger formula for its reachability set and thereby decides membership.

This negative statement applies to a class with the ability to perform two independent zero tests and sufficient finite control. It does not automatically transfer to one zero test, one counter, bounded counters, or narrower syntactic fragments.

**Clarification following Theorem 3.5.22 and Theorem 3.5.18.** For fixed thresholds with signed increments and no zero tests, the class is exactly reducible to VASS: the threshold and non-negativity-preservation condition combine into a finite input reserve for each transition. Therefore, effective semilinearity is guaranteed in dimensions at most two, while a non-semilinear example already exists in dimension three. The open questions concern narrower structural subclasses within VASS, not these general dimensional boundaries.

### 3.5.20. Transferring negative results to E_r

A negative result about reachability is not, by itself, a negative result about \(E_r\). A correct reduction requires constructing an NEC system from an instance of the machine and effectively defining the outcome so that:

- the set of maximal histories is non-empty;
- reaching the target outcome occurs if and only if the original machine reaches its halting configuration, or an additional construction is used to turn reachability into inevitability;
- finite dead ends, infinite histories, and the semantics of \(\bot\) are handled exactly as in Definition 3.5.2;
- the construction of \(Out_K^s\) is total and effective;
- a hypothetical procedure for \(E_r\) would genuinely yield a decision procedure for the original problem.

Theorem 3.5.23 below gives an explicit reduction from a non-semilinear VASS reachability set to a non-semilinear, and therefore non-Presburger-definable, set \(E_r\). This reduction does not transfer undecidability of membership: VASS reachability is decidable, so membership in the constructed \(E_r\) remains decidable. Non-semilinearity must not be replaced by a claim of non-computability or undecidable membership.

### 3.5.21. Summary boundary of the investigated classes

| Transition structure | Status of reachability set | Status of E_r |
|---|---|---|
| Fixed nonnegative increments, unconditional rules | Effectively semilinear | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| Same increments with finite modular guards | Effectively semilinear | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| Same increments with fixed coordinate resets to constants | Effectively semilinear | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| VAS without finite control, signed increments | Effectively semilinear through dimension 5; a non-semilinear example exists in dimension 6 | Transfer requires a separate proof |
| VASS with finite control, signed increments | Effectively semilinear through dimension 2; a non-semilinear example exists in dimension 3 | Presburger-definable through dimension 2; the general claim is refuted in dimension 3 by Theorem 3.5.23 |
| Fixed positive thresholds \(x_i\ge c\) with fixed nonnegative increments | Effectively semilinear (Theorem 3.5.22) | By Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 under their assumptions |
| Fixed thresholds with signed increments, without zero tests | Exactly equivalent to VASS: effectively semilinear through dimension 2; semilinearity is not guaranteed in dimension 3 | Presburger-definable through dimension 2; the general claim is refuted in dimension 3 by Theorem 3.5.23 |
| Flat finite-control systems with fixed thresholds and signed increments | Effectively Presburger-definable in every finite dimension | Effectively Presburger-definable under Theorem 3.5.11 and Corollaries 3.5.12–3.5.13 |
| Two independent zero tests with counter increments/decrements | Reachability is undecidable in the general class | Negative transfer to E_r requires an explicit reduction |
| Variable thresholds, coordinate comparisons, resets to other coordinates | Not classified by this section | Open |

**Review qualification.** This table is a summary of claims whose supporting results are not all reviewed yet. In particular, the VASS-to-\(E_r\) reduction in Theorem 3.5.23, the flat-system result in Theorem 3.5.24, and the fixed-threshold result in Theorem 3.5.22 remain separate review obligations. Corollary 3.5.13 now uses relative Presburger-definability in S. Whenever a specialized state space is Presburger-definable, the relative and ambient notions coincide by the equivalence proved in source version 0.3.80. The finite-control and counter-system applications summarized above therefore retain their ordinary ambient Presburger conclusions under their stated state-space definitions.

## External references checked

1. J. Leroux and G. Sutre. “Reachability in Two-Dimensional Vector Addition Systems with States: One Test Is for Free.” CONCUR 2020, LIPIcs 171, Article 37. DOI: 10.4230/LIPIcs.CONCUR.2020.37. The introduction explicitly distinguishes semilinearity for 2-VASS from non-semilinearity in general for 3-VASS, and records undecidability for VASS with zero tests on both counters.
2. J. E. Hopcroft and J.-J. Pansiot. “On the Reachability Problem for 5-Dimensional Vector Addition Systems.” Theoretical Computer Science 8(2), 1979, pp. 135–159. DOI: 10.1016/0304-3975(79)90041-0. The result establishes effective semilinearity through dimension five and a non-semilinear example in dimension six.
3. M. L. Minsky. *Computation: Finite and Infinite Machines*. Prentice-Hall, 1967. Two-counter machine undecidability reference.

---

<!-- Assembled from TRANSLATION_PART_08.md -->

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

---

<!-- Assembled from TRANSLATION_PART_09.md -->

### Theorem 3.5.26. Impossibility of a general algorithm

There is no single algorithm that, given an arbitrary countable computable finitely branching transition system \(K\), an initial state \(s\), a total computable outcome function \(Out_K^s\) determined by the first transition of each maximal history, an outcome \(r\), and a state \(x\), decides whether \(x\) belongs to \(E_r\).

Moreover, this remains true even under all of the following restrictions:

- there are exactly two transitions from \(s\);
- the outcome function reads only the first transition and returns one of two fixed values;
- all other transitions of the system are effectively computable;
- every state has at most two immediate successors.

**Proof.** Reduce the halting problem for Turing machines to the stated membership problem.

Let \(M\) be an arbitrary deterministic Turing machine. We effectively construct a system \(K_M\). Its states include:

- an initial state \(s\);
- a terminal state \(g\);
- a state \(b\);
- input-selection states \(u_n\), for every \(n\in\mathbb N\);
- configurations of the deterministic computation of \(M\) on input \(n\);
- a separate terminal state \(t_n\), for every \(n\in\mathbb N\).

There are exactly two transitions from the initial state:

\[
s\to g,\qquad s\to b.
\]

State \(g\) is terminal. From \(b\), there is a transition to \(u_0\). For every \(n\),

\[
u_n\to u_{n+1},
\qquad
u_n\to c_{M,n,0},
\]

where \(c_{M,n,0}\) is the initial configuration of the computation of \(M\) on input \(n\). Thus, the system can either continue selecting the next input or select a particular \(n\) and start its deterministic computation.

The computation configurations transition according to the steps of \(M\). If \(M\) halts on input \(n\), its final configuration transitions to \(t_n\). State \(t_n\) is terminal. If \(M\) does not halt, the corresponding computation branch is infinite.

Choose two distinct outcomes \(r\) and \(q\), and define

\[
Out_{K_M}^s(\pi)=
\begin{cases}
r,&\text{if the first transition of }\pi\text{ is }s\to g,\\
q,&\text{if the first transition of }\pi\text{ is }s\to b.
\end{cases}
\]

This function is total on all maximal histories and is computed after reading exactly one transition. The system is computable and finitely branching: every state has at most two successors.

For every \(n\), the state \(t_n\) is reachable from \(b\) if and only if \(M\) halts on input \(n\). Every maximal history passing through \(b\) has outcome \(q\ne r\); the unique history through \(g\) has outcome \(r\). Therefore,

\[
t_n\notin E_r
\iff
M(n)\text{ halts},
\]

or, equivalently,

\[
t_n\in E_r
\iff
M(n)\text{ does not halt}.
\]

If the proposed general membership algorithm existed, applying it to \(K_M,s,r,t_n\) would decide whether \(M\) halts on input \(n\). This is impossible. Hence, no such general algorithm exists. \(\square\)

**Consequence for the constructive NEC method.** Finite observation of the outcome does not, by itself, ensure decidability of \(E_r\). It effectively reduces the problem to reachability from a finite set of negative boundary sources, as established by Theorems 3.5.11–3.5.12, but it does not solve that reachability problem automatically. A restriction on the class of transition systems is necessary to control reachability.

Theorem 3.5.25 does not contradict this result: it gives an algorithm for a special class of systems with fixed increments, fixed lower thresholds, and finite control. Theorem 3.5.26 proves that without restrictions of this kind, no general algorithm exists, even when the outcome computation is maximally simple.

**What this theorem is not.**

The theorem does not assert undecidability of \(E_r\) for VASS or for classes covered by the positive NEC results. It does not assert that every particular \(E_r\) is undecidable. It establishes the non-existence of one algorithm that works for all computable finitely branching systems with a total outcome determined by the first transition.

### Theorem 3.5.27. Constructive decidability of membership in the inevitable outcome for VAS-reducible systems

Theorem 3.5.25 decides Presburger-definability, but this is not the only way to obtain a constructive decision procedure. For systems in the same class, a more general result is available: membership in the reachability cone, and therefore in the corresponding inevitable-outcome set, is decidable independently of whether that set is Presburger-definable.

**Theorem 3.5.27.** Let \(K\) be a finite-control system on \(Q\times\mathbb N^d\) with fixed signed increments and fixed lower thresholds, as in Theorem 3.5.25. Let \(B\subseteq Q\times\mathbb N^d\) be a finite effectively specified set of sources. Then there is a single algorithm that, given the description of \(K\), the set \(B\), and a target configuration \(x\), decides

\[
x\in Cone_K(B)
\iff
\exists u\in B:\ Reach_K^*(u,x).
\]

The algorithm is effectively constructed from the input system by reduction to the reachability problem for a Petri net. Therefore, under the assumptions of Theorems 3.5.11–3.5.12 and effective computation of the finite observation bound \(N\), there is a single algorithm deciding membership \(x\in E_r\) for the entire specified class of systems.

**Proof.** Use the exact encoding of transitions by a Petri net constructed in the proof of Theorem 3.5.25. Control places encode the finite control state, and separate places encode counter values. For each source \(u=(q,a)\in B\), add a transition from a new initial place. This transition consumes the unique initial token and creates the marking encoding exactly the configuration \((q,a)\). After this transition, the initial place cannot be used again. Therefore, all subsequent reachable valid markings correspond exactly to configurations reachable from one of the sources in \(B\).

Associate with a target configuration \(x=(q',z)\) the marking containing one token in the control place \(p_{q'}\), zero tokens in the other control places, and counter vector \(z\). Exactness of the transition encoding, established in Theorem 3.5.25, gives

\[
x\in Cone_K(B)
\iff
m_x\text{ is reachable from }m_{\mathrm{init}}
\text{ in the constructed Petri net}.
\]

The reachability problem between two Petri-net markings is decidable [Mayr 1984; Kosaraju 1982; Leroux, *Vector Addition Systems Reachability Problem*]. Apply a uniform decision algorithm for this problem to the effectively constructed net and target marking. This decides membership in \(Cone_K(B)\).

Now apply the constructive form of the criterion in Theorems 3.5.11–3.5.12. After the uniform observation bound \(N\) has been found, the finite sets \(F_N^-\) and \(B_N^-\) are effectively computable. For a given \(x\),

\[
x\in E_r
\iff
x\notin F_N^-
\land
x\notin Cone_K(B_N^-).
\]

The first condition is checked against a finite set; the second is decided by the reachability procedure just constructed. Therefore, membership in \(E_r\) is decidable. The search for \(N\) terminates under the promise that the outcome computation is total, as in Theorem 3.5.9. This proves the theorem. \(\square\)

**Separation of algorithmic roles.**

1. The VAS reachability algorithm decides membership of a particular target configuration in the cone. It provides decidability of \(E_r\) in the specified class even when the cone is non-semilinear.
2. The GRE23 algorithm answers a different question: whether the reachability set is semilinear; in the positive case, it provides a finite semilinear presentation. Its effective geometric decomposition must not be treated as a substitute for a point-membership solver.
3. If GRE23 returns a negative answer, this means that no Presburger formula exists. It does not mean that membership is undecidable. The membership solver in this theorem continues to work.

Thus, for the specified class, NEC obtains two distinct constructive results: an algorithm deciding membership in \(E_r\) in every instance, and, additionally, a finite Presburger formula when the set is semilinear. A single representation should not be required to provide properties that are mathematically distinct.

**Exact boundary.** The theorem does not extend the system class beyond fixed signed increments, fixed lower thresholds, and finite control. It does not provide a general solver for arbitrary computable systems and does not contradict Theorem 3.5.26. It shows that, for this class, the additional condition “the cone is Presburger-definable” is not required for membership decidability; that condition is required only to obtain a Presburger formula.

**References.**

- E. W. Mayr. “An Algorithm for the General Petri Net Reachability Problem.” *SIAM Journal on Computing* 13(3), 1984, pp. 441–460. DOI: https://doi.org/10.1137/0213029
- S. R. Kosaraju. “Decidability of Reachability in Vector Addition Systems.” STOC 1982, pp. 267–281. DOI: https://doi.org/10.1145/800070.802201
- J. Leroux. “Vector Addition Systems Reachability Problem (A Simpler Solution).” Turing-100, EPiC Series 10, pp. 214–228. Theorem 3.2: decidability of VAS reachability. https://vprover.floc-conference.org/publications/paper/Blr/download
- R. Guttenberg, M. Raskin, J. Esparza. “Geometry of Reachability Sets of Vector Addition Systems.” CONCUR 2023, LIPIcs 279, Article 6. DOI: https://doi.org/10.4230/LIPIcs.CONCUR.2023.6

**What this theorem is not.**

The theorem does not assert that GRE23 itself decides membership of an arbitrary point; that every decidable set \(E_r\) has a Presburger formula; that the VAS reachability algorithm is practically fast; that arbitrary computable systems admit this reduction; or that a negative semilinearity result means membership is undecidable.

---

<!-- Assembled from TRANSLATION_PART_10.md -->

### 3.5.28. Constructive decidability with hierarchical zero tests

The restriction to one zero test can be weakened. A broader class exists: vector addition systems with hierarchical zero tests. In this class, several counters may be tested, but only under a strict ordering condition on the tests.

**Definition.** Let the counters be \(x_1,\ldots,x_d\). A transition of level \(i\), where \(0\le i\le d\), is enabled only if

\[
x_1=x_2=\cdots=x_i=0.
\]

After this test, the transition performs a fixed counter update that preserves non-negativity. At level \(i=0\), there are no zero tests. At level \(i>0\), the tested coordinates are not an arbitrary selection: the entire prefix of coordinates from the first through the \(i\)-th is tested. Transitions at the same or different levels may have different update vectors.

In an equivalent Petri-net model, a transition is specified by an input vector \(u\), an output vector \(v\), and a level \(i\). For the tested coordinates \(j\le i\), the input weight is zero; for the remaining coordinates, input and output weights are arbitrary finite values. The transition is enabled if the first \(i\) counters are zero and the current marking covers the input vector. The result is \(m-u+v\). This permits ordinary resource requirements and hierarchical zero tests to be specified simultaneously.

**Theorem 3.5.28.** For a finite-control system with finitely many counters and transitions of the hierarchical form above, the problem

\[
x\in Cone_K(B)
\]

is decidable for every finite effectively specified source set \(B\) and target configuration \(x\). A uniform algorithm can be effectively constructed from the system, sources, and target. Consequently, under the assumptions of Theorems 3.5.9 and 3.5.11, membership \(x\in E_r\) is also decidable.

**Proof.** Encode finite control by additional control places in a Petri net. For every control state \(q\in Q\), add a separate place \(p_q\). In every valid marking, exactly one control place contains one token. A transition from \(q\) to \(q'\) consumes one token from \(p_q\) and produces one token in \(p_{q'}\). Place all control places after all counters participating in hierarchical tests, so they are not included in the tested prefixes.

Translate an original transition of level \(i\) into a Petri-net transition with the same input and output weights on the counters, a zero test on the first \(i\) counters, and the indicated movement of the control token. This is an exact encoding: enabledness, counter updates, and control state are preserved. Invalid control configurations are unreachable from a valid initial marking.

For a finite source set \(B\), introduce a new initial control place. For each \(u=(q,a)\in B\), add a transition with no zero test that consumes the initial token, creates a control token in \(p_q\), and sets the counters to the values in \(a\). The initial place is empty afterward, so the source is selected exactly once. The reachable markings after source selection correspond exactly to configurations reachable from some element of \(B\).

Reachability for VAS with hierarchical zero tests is decidable. This result was proved by Reinhardt for Petri nets with hierarchical inhibitor arcs; an alternative proof is given in Chapter 5 of Rémi Bonnet's thesis, *Theory of Well Structured Transition Systems and Extended Vector Addition Systems* (2012). In that thesis, Definition 5.1 gives the hierarchical-zero-test model and Theorem 15 in Section 5.2.6 establishes reachability decidability. Therefore, reachability of the encoded target marking is decidable, and membership in \(Cone_K(B)\) is decidable.

By Theorems 3.5.11–3.5.12, after the finite observation bound \(N\) has been obtained effectively, membership in \(E_r\) reduces to checking the finite set \(F_N^-\) and one membership query in \(Cone_K(B_N^-)\). Therefore, membership in \(E_r\) is decidable. \(\square\)

**What is extended.**

- A finite number of tested counters is allowed, rather than only one.
- A counter with index \(i\) may be tested for zero only together with all counters of smaller index.
- Transitions at different levels may have different update vectors and different input/output weights.
- Finite control and a finite set of initial sources are preserved by additional control places.
- The result gives a membership solver for the cone and for \(E_r\), but does not assert that these sets are Presburger-definable.

**Boundary.** Independent zero tests on two arbitrary counters are not hierarchical and permit simulation of Minsky machines. Reachability for that general class is undecidable. The hierarchy is not a cosmetic restriction: the nesting of the tests is what preserves the proved decidability result.

**References.**

- K. Reinhardt. “Reachability in Petri Nets with Inhibitor Arcs.” *Electronic Notes in Theoretical Computer Science* 223 (2008), pp. 239–264. Reachability result for hierarchical inhibitor arcs.
- R. Bonnet. *Theory of Well Structured Transition Systems and Extended Vector Addition Systems*. PhD thesis, 2012, Chapter 5, Definition 5.1 and Theorem 15 in Section 5.2.6. https://lsv.ens-paris-saclay.fr/Publis/PAPERS/PDF/bonnet-phd13.pdf

**What this theorem is not.**

The theorem does not assert decidability for arbitrarily arranged inhibitor arcs; does not allow independent zero tests without hierarchy; does not assert Presburger-definability of the reachability set or \(E_r\); does not establish practical efficiency of the algorithm; and does not remove the impossibility of a general solver for arbitrary computable systems established in Theorem 3.5.26.

### 3.5.29. Constructive decidability with hierarchical zero tests and resets

Theorem 3.5.28 allows hierarchical zero tests. The next extension adds counter resets: operations that, when a transition fires, forcibly set a selected coordinate to zero.

**Definition.** Consider a finite Petri net with a set of places \(P\), transitions \(T\), an initial marking \(M_0\), and a total order \(\prec\) on places. Ordinary arcs have finite nonnegative weights. There are two kinds of special input arcs:

- an inhibitor arc from place \(p\) to transition \(t\) permits \(t\) only when \(M(p)=0\);
- a reset arc from place \(p\) to transition \(t\) sets the value of place \(p\) to zero when \(t\) fires.

The net satisfies the hierarchy condition if, for every transition \(t\) and every place \(p\) with a special arc into \(t\), every place \(q\prec p\) also has a special arc into the same transition. The special-arc type at the lower place may differ from the type at \(p\). Ordinary output arcs retain standard Petri-net semantics. For each place-transition pair, exactly one input-arc type is specified: ordinary, inhibitor, or reset. Thus, a reset arc is not combined at the same place and transition with an ordinary input weight or an inhibitor arc. The theorem applies only to systems whose transitions admit this exact encoding; it does not cover arbitrary simultaneous combinations of a lower threshold and a reset on the same coordinate.

This class is called a Petri net with hierarchical inhibitor and reset arcs (HIRPN).

**Theorem 3.5.29.** The reachability problem for HIRPN is decidable. Consequently, for a finite-control system effectively encoded by such a net, membership in the reachability cone from a finite source set \(B\) is decidable. Under Assumptions 1 and 3 of Theorem 3.5.9 and decidability of the corresponding reachability cone by Theorems 3.5.11–3.5.12, membership in the corresponding inevitable-outcome set \(E_r\) is also decidable.

**Proof.** For finite control, add one control place for each control state. In every valid marking, exactly one control place contains one token. A transition from \(q\) to \(q'\) consumes the token from \(p_q\) and produces it in \(p_{q'}\). Place all new control places above all original counter places in the total order. Control places participate only in ordinary input and output arcs; no special arcs are added to them. Thus, no new place becomes lower than an original place with a special arc, and the hierarchy condition is preserved.

Ordinary counter operations are encoded by ordinary input and output arcs. A zero test is encoded by an inhibitor arc. A counter reset is encoded by a reset arc. If the original system satisfies the stated hierarchy condition, the resulting net belongs to HIRPN. The encoding preserves transition enabledness and the value of every coordinate after each step. The following invariant holds: after source selection, every reachable valid marking has exactly one control token; it identifies the unique control state, and the marking of the original places equals the counter vector of the original system. Therefore, transitions from other control states are disabled, and each permitted original step corresponds to exactly one firing of the encoded transition.

For a finite source set \(B\), create a separate initial place with one token. Place it above all original places in the order and use it only in an ordinary source-selection arc. For every \(u=(q,a)\in B\), add a separate ordinary transition. It consumes the initial token, creates one token in \(p_q\), and places exactly the values in vector \(a\) into the counter places. The initial token is not restored, so exactly one source is selected. Before a control token is selected, operational transitions are disabled; after selection, the initial token is absent, so another source cannot be selected. Every operational transition requires the control token for its current state. Together with the invariant above, this means that all and only subsequent reachable markings encode states reachable from the selected source. The target marking for \(x=(q_x,a_x)\) contains one token in \(p_{q_x}\), counter vector \(a_x\), zero in all other control places, and zero in the initial place. Reaching this marking is therefore equivalent to reaching \(x\) from the union of sources \(B\).

Akshay, Chakraborty, Das, Jagannath, and Sandeep prove reachability decidability for HIRPN in Theorem 4.2. They reduce every transition with reset arcs to a finite gadget using hierarchical inhibitor arcs while preserving reachability between the original markings. Therefore, reachability of the encoded target marking is decidable, and membership in \(Cone_K(B)\) is decidable.

Finally, by Theorems 3.5.11–3.5.12, after the finite observation bound \(N\) has been obtained effectively, membership in \(E_r\) reduces to checking the finite set \(F_N^-\) and one membership query in \(Cone_K(B_N^-)\). Thus, membership in \(E_r\) is decidable. \(\square\)

**What is extended.**

- Hierarchical zero tests are retained.
- Reset operations that set selected places to zero are permitted.
- On lower places in the hierarchy, special arcs may be either inhibitor or reset arcs.
- Finite control and a finite set of sources are preserved.
- Decidability concerns exact target-marking reachability and therefore applies to the cone-membership and \(E_r\)-membership solvers.

**Boundary.** The theorem does not permit arbitrary resets outside the hierarchy. It also does not extend to arbitrary transfer operations that move all contents of one counter to another. Transfer arcs have separate restrictions and results; they cannot automatically be included in HIRPN. In particular, the CONCUR 2017 results establish undecidability of reachability for the class with hierarchical inhibitor and transfer arcs (HITPN). Reset and transfer are different operations with different decidability boundaries.

**References.**

- S. Akshay, S. Chakraborty, A. Das, V. Jagannath, S. Sandeep. “On Petri Nets with Hierarchical Special Arcs.” CONCUR 2017, LIPIcs 85, Article 40. Definitions 3.1–3.2, Table 1, and Theorem 4.2. DOI: https://doi.org/10.4230/LIPIcs.CONCUR.2017.40
- R. Bonnet. *Theory of Well Structured Transition Systems and Extended Vector Addition Systems*. 2012, Chapter 5, Definition 5.1 and Theorem 15. https://lsv.ens-paris-saclay.fr/Publis/PAPERS/PDF/bonnet-phd13.pdf

**What this theorem is not.**

The theorem does not assert decidability for arbitrary resets; does not allow transfer arcs without additional restrictions; does not assert Presburger-definability of the reachability set or \(E_r\); does not provide a general algorithm for arbitrary computable systems; and does not mean that every counter-reset operation preserves decidability.

### 3.5.30. Constructive decidability with hierarchical transfers and a destination restriction

Theorem 3.5.29 permits hierarchical inhibitor and reset arcs. The next positive class additionally permits transferring all contents of one place to another, but only while preserving the hierarchy and satisfying a special restriction on the destination place.

**Definition.** Consider a finite Petri net with a total order on its places and three kinds of special input arcs:

- an inhibitor arc from place \(p\) to transition \(t\): the transition is enabled only when the marking of \(p\) is zero;
- a reset arc from place \(p\) to transition \(t\): when the transition fires, the marking of \(p\) becomes zero;
- a transfer arc from place \(p\), through transition \(t\), to place \(p'\): when the transition fires, all contents of \(p\) are moved to \(p'\).

**Hierarchical condition.** If a special arc enters transition \(t\) from place \(p\), then a special arc must also enter the same transition from every place \(q\) lower than \(p\) in the specified total order. The special-arc type at a lower place may differ.

**Transfer-destination restriction.** In the notation of the primary source, this is

\[
F(p,t)=S_{p'}\Longrightarrow F(p',t)\in\mathbb N.
\]

A value in \(\mathbb N\) denotes an ordinary Petri-net arc or the absence of an arc. Thus, the destination \(p'\) cannot be the source of a special input arc into the same transition \(t\): inhibitor, reset, and transfer arcs from \(p'\) to \(t\) are forbidden.

The class of nets satisfying both conditions is denoted HIRcTPN.

**Theorem 3.5.30.** For HIRcTPN, exact reachability of a specified marking is decidable. Therefore, for a finite-control system effectively encoded by an HIRcTPN, membership in the reachability cone from a finite effectively specified source set \(B\) is decidable. Under Assumptions 1 and 3 of Theorem 3.5.9, decidability of \(Cone_K(B_N^-)\) implies decidability of the corresponding inevitable-outcome set \(E_r\).

**Proof.**

1. **Encoding finite control.** Add a separate control place for every control state. In each valid marking, exactly one control place contains one token. A transition from \(q\) to \(q'\) consumes this token from \(p_q\) and produces it in \(p_{q'}\). Place all new control and service places, including the source-selection place, above all original places in the total order. They participate only in ordinary input and output arcs. They are not sources or destinations of special arcs. Thus, adding finite control preserves both the hierarchy and the transfer-destination restriction.

2. **Encoding operations and exact step correspondence.** Ordinary counter operations are encoded by ordinary input and output arcs. Zero tests are encoded by inhibitor arcs, resets by reset arcs, and whole-place transfers by transfer arcs. Special arcs remain only on the original counter places. The HIRcTPN condition is checked against the finite description of the original transitions.

   Let \(Enc(q,a)\) denote the full marking with one token in control place \(p_q\), counter vector \(a\), zero in all other control places, and zero in the source-selection place. For every original transition \(\tau\) from \(q\) to \(q'\), the corresponding Petri-net transition is enabled at \(Enc(q,a)\) if and only if \(\tau\) is enabled in the original system. Ordinary input arcs check lower bounds on counters; inhibitor arcs check zero; reset arcs zero the corresponding coordinates; transfer arcs move all contents of the source to the destination. An ordinary input arc from the transfer destination is checked against the marking before the transfer, as required by Petri-net semantics. After firing, the result is exactly \(Enc(q',a')\), where \(a'\) is the result of the original operation. Thus, \(Enc\) gives an exact correspondence between steps in both directions. By induction on path length, reachability of an original configuration is equivalent to reachability of its full target marking.

3. **Reducing a finite source set to one initial marking.** Create a new source-selection place with one token. It is also placed above all original places and participates only in ordinary arcs. For every source \(u=(q,a)\in B\), add a separate ordinary transition. It consumes the source-selection token, creates one token in control place \(p_q\), and sets the counters to vector \(a\). The source-selection token is not restored, so exactly one source is selected. Before the control token is selected, operational transitions are disabled; after selection, the source-selection token is absent, so a second source cannot be selected. Every operational transition requires the control token for its current state. Together with the exact step correspondence in item 2, induction shows that all and only subsequent reachable markings encode configurations reachable from the selected source. Therefore, the union of the reachable markings corresponds exactly to the union of the reachability sets from sources in \(B\). A target state \(x=(q_x,a_x)\) is encoded by the full marking with one token in \(p_{q_x}\), counter vector \(a_x\), zero in all other control places, and zero in the source-selection place.

4. **Applying the external theorem.** Akshay, Chakraborty, Das, Jagannath, and Sandeep prove decidability of exact reachability for HIRcTPN in Theorem 4.2. Their proof reduces transitions with reset and transfer arcs to finite net fragments while preserving reachability between the original markings. The transfer-destination restriction is necessary for this construction: it prevents tokens added by a transfer from changing special tests of the same transition. An ordinary input arc from the destination is permitted: its required tokens are consumed by the preparation transition \(t_S\) before the transfer occurs. A special input arc from the destination is forbidden because the transfer could change the outcome of the special test on the final transition of the gadget. This is exactly the distinction captured by
   \[
   F(p,t)=S_{p'}\Longrightarrow F(p',t)\in\mathbb N.
   \]
   Therefore, reachability of the encoded target marking is decidable, and membership in \(Cone_K(B)\) is decidable.

5. **Returning to the inevitable outcome.** By Theorem 3.5.11, after the finite observation bound \(N\) has been obtained effectively, the complement of \(E_r\) is represented by the union of the finite set \(F_N^-\) and the cone \(Cone_K(B_N^-)\). The finite set can be checked directly, and cone membership is decided by the HIRcTPN algorithm. Therefore, membership in \(E_r\) is decidable.

Thus, the result concerns exact reachability and membership in \(E_r\), but does not assert Presburger-definability of the reachability set or \(E_r\). \(\square\)

**What is extended.**

- Transfer arcs that move all contents of a source place to a destination place are permitted.
- Transfer arcs must respect the same overall hierarchy as inhibitor and reset arcs.
- The transfer destination cannot have a special input arc into the same transition.
- Finite control and a finite set of initial sources are preserved.

**Boundary.** The transfer-destination restriction cannot be removed: it is required by the reduction in Theorem 4.2. Arbitrary transfer arcs, including HIRTPN without this restriction, are not included. Decidability of HIRcTPN must not be transferred to HITPN, where the combination of hierarchical inhibitor and transfer arcs permits undecidable reachability. Reset, transfer, and ordinary counter decrement remain distinct operations.

**Reference.**

- S. Akshay, S. Chakraborty, A. Das, V. Jagannath, S. Sandeep. “On Petri Nets with Hierarchical Special Arcs.” CONCUR 2017, LIPIcs 85, Article 40. Definitions 3.1, 3.2, and 3.4; Lemma 4.1; Theorem 4.2. DOI: https://doi.org/10.4230/LIPIcs.CONCUR.2017.40

**What this theorem is not.**

The theorem does not assert decidability for arbitrary transfer arcs; does not remove the hierarchy condition; does not permit the transfer destination to have a special input arc into the same transition; does not assert Presburger-definability of the reachability set or \(E_r\); does not provide a general solver for arbitrary computable systems; and does not mean that a software implementation of the algorithm is part of the internal software implementation.

---

<!-- Assembled from TRANSLATION_PART_11.md -->

## 4. Inevitability of an event and a process

An event can be represented by a predicate \(E\) over states or over transitions. For a state predicate, primary inevitability means that every admissible maximal history contains at least one state satisfying \(E\). For a transition event \(E\subseteq R\), every admissible maximal history must contain at least one edge from \(E\). A finite maximal history that terminates before the event is a counterexample. Every assertion about the inevitability of an event or process additionally requires \(MaxPaths_K(s)\ne\varnothing\); an empty class of maximal histories does not yield a positive result.

A process may require not one occurrence but compliance with an ordered sequence of stages. For a finite sequence of state sets \(G_1,\ldots,G_n\), the process is inevitable if every admissible maximal history contains indices \(j_1<\cdots<j_n\) such that

\[
\pi_{j_k}\in G_k.
\]

A finite maximal history that fails to pass through all stages in the specified order is a counterexample. This definition does not assert that trajectories coincide or that the stages are reached at the same times.

More complex process properties, including recurrence, infinite continuation, and branching event order, require a separate language of history properties. They are not included in the minimal core of this version.

## 5. Inevitability is not the same as uniqueness of the next transition

### Countermodel 5.1. A unique first step but an avoidable later outcome

Let the states be \(s,a,g,b\), with transitions

\[
s\to a,\quad a\to g,\quad a\to b,\quad g\to g,\quad b\to b.
\]

There is exactly one immediate successor of \(s\), namely \(a\). Therefore, the first transition is unique. But outcome \(g\) is not inevitable: the admissible history

\[
s,a,b,b,\ldots
\]

does not reach it.

### Countermodel 5.2. An inevitable outcome with a non-unique path

Let

\[
s\to a,\quad s\to b,\quad a\to g,\quad b\to g,\quad g\to g.
\]

The first transition is not unique, but every infinite history from \(s\) reaches \(g\) within at most two transitions. The outcome \(g\) is inevitable within horizon \(2\), although the path to it is not unique.

Therefore, local uniqueness of a transition is neither a sufficient nor a necessary condition for inevitability of an outcome.

## 6. Model-relative inevitability and classes of models

For a nonempty class of models \(M\) with consistent identification of states and goals, define

\[
Inev_M^h(s,G)\iff\forall m\in M:\ Inev_{K_m}^h(s,G).
\]

This is inevitability relative to the entire specified class of models. If only a finite sample \(M'\subset M\) has been checked, the result applies only to \(M'\). To transfer the result to a theory \(T\), it must be justified that the model class is exactly \(Mod(T)\), or that the proof covers the entire class.

Within one model, every admissible maximal history may reach \(G\), while an extension of the model may add a new maximal history that avoids \(G\). The earlier inevitability then remains valid only relative to the older, narrower model.

### Countermodel 6.1. Inevitability in an incomplete model disappears under extension

In model \(K_1\), only \(s\to g\) and \(g\to g\) are permitted, so \(g\) is inevitably reached in one step. The extended model \(K_2\) retains these edges but adds \(s\to b\) and \(b\to b\). There is now a history that avoids \(g\). The inevitability conclusion was valid in \(K_1\), but it does not transfer to the extended class of admissible histories.

**Publication qualification.** The source's final sentence in this section refers to a separately named internal project concept. That name and its external dependencies are omitted here. The self-contained mathematical requirement is retained: the model class must include all relevant admissible continuations and must not exclude an alternative merely because it is absent from the chosen encoding. The treatment of the named concept remains on hold pending the separate scope review of Section 9.

## 7. Avoidance and changing the conditions

The word “avoid” is ambiguous. At least three different operations must be distinguished:

1. **Choosing another admissible history** while keeping \(K\) and the initial state \(s\) unchanged.
2. **Changing the initial state or external conditions**, which means moving to a different problem \(K'\) or a different \(s'\).
3. **An agent action** that changes the available set of continuations depending on the agent's strategy and the environment's responses.

Primary inevitability \(MaxInev_K(s,G)\) means that no admissible maximal history avoids \(G\), for fixed \(K\) and \(s\). It does not mean that the outcome cannot be prevented by changing the conditions of the problem itself. The auxiliary semantics \(Inev_K(s,G)\) from Definition 3.3 quantifies only over infinite histories and must not replace the primary semantics over maximal histories.

For systems with agents, the actions of the controller and the environment must be separated. For example, the assertion “the agent can ensure \(G\)” has the structure of an existential quantification over agent strategies such that all admissible environment responses reach \(G\). The assertion “\(G\) is inevitable independently of the agent” has a different quantifier structure. These notions must not be conflated; game semantics is not introduced here until a concrete need for it arises.

## 8. Probability does not replace inevitability

The probability of reaching \(G\) being equal to one is not automatically the same as structural inevitability over all admissible histories. A probabilistic model may assign probability zero to some admissible histories. In that case, the event occurs almost surely, but there still exists a formally admissible history that avoids it.

Structural inevitability requires the absence of every admissible avoiding history. Almost-sure inevitability requires the set of avoiding histories to have measure zero. These are different criteria. If NEC uses probabilistic models, the relationship between these criteria must be proved under explicit assumptions about the measure and the set of admissible histories.

---

<!-- Assembled from TRANSLATION_PART_12.md -->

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

---

<!-- Assembled from TRANSLATION_PART_14.md -->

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

---

<!-- Assembled from TRANSLATION_PART_13.md -->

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

---

## Review status and limitations

- This is a preliminary working translation, not a final publication.
- Independent mathematical peer review has not been completed.
- Independent translation review has not been completed.
- Internal scoped checks recorded in the review ledger are conditional and do not certify the complete paper.
- The Constraint Field discussion is a requirements contract, not a completed formal definition.
- The publication does not claim a universal decision procedure for arbitrary computable systems.
- A public repository does not itself grant a reuse license. See [LICENSE_STATUS.md](../../LICENSE_STATUS.md).

Corrections and counterexamples are welcome through GitHub Issues. Please provide the exact section, theorem, definition, or line; the assumptions used; and a reproducible argument or counterexample where possible.
