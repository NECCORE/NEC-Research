# NEC-027 Mathematical Review Ledger

## Review identity

- Source: canonical Russian document **NEC-027 — Семантика неизбежности**
- Source version: `0.3.80`
- Source Git blob SHA returned by GitHub: `7f514897a4630f2b4c203a0dc1fbe8c2d9246117`
- Source commit: `ffbfe71244eec7e0dc6864ea2c15db9e00db3d1a`
- Review baseline: immutable source blob above
- Review status: **IN PROGRESS**
- Release status: **NOT APPROVED**

This ledger tracks independent mathematical examination. A listed item is not verified merely because it appears here or because related software tests pass.

## Status vocabulary

- `NOT REVIEWED` — no independent proof audit completed.
- `IN REVIEW` — proof and assumptions are currently being examined.
- `VERIFIED` — independently checked by a reviewer who did not prepare the result, against the exact stated hypotheses.
- `VERIFIED*` — scoped internal check under the explicit qualifications recorded for that item; not independent peer review and not blanket certification.
- `DEFECT FOUND` — a mathematical or formal defect has been identified.
- `BLOCKED` — verification depends on an unresolved premise, unavailable source, or missing clarification.
- `EXCLUDED` — intentionally outside the approved publication scope.

Several individual results are marked `VERIFIED*` under explicit assumptions. This denotes scoped internal checking only. It does not mean that an independent external reviewer has verified those results.

## Definition, lemma, theorem, and countermodel ledger

| Source item | Subject | Status | Review note |
|---|---|---|---|
| Section 2 and Definitions 3.1–3.5 | Base transition system, finite/infinite histories, maximality, horizon properties, outcome function | VERIFIED* | Definitions are internally coherent under the stated sequence/domain conventions; non-emptiness and finite terminal histories are explicit |
| Lemma 3.5.1 | Uniqueness of an inevitable outcome | VERIFIED* | Follows from non-empty maximal-history domain and single-valued outcome function |
| Countermodel 3.5.2 | Outcome depends on history order | VERIFIED* | Two finite maximal histories have identical visited-state sets but different outcomes |
| Theorem 3.5.3 | Exact state-set representability criterion | VERIFIED* | Both directions checked under the stated definitions |
| Corollaries 3.5.4–3.5.5 | Consequence and finite-family check | VERIFIED* | Direct consequence; finite algorithm and complexity checked |
| Theorem 3.5.6 | Representability in the history tree | VERIFIED* | Both directions checked under the stated history-tree construction |
| Theorem 3.5.7 | Effective openness and co-enumerability | VERIFIED* | Conditional on complete effective enumeration of admissible finite prefixes and maximal continuation |
| Counterexample 3.5.8 | Arbitrary outcome functions can make E_r undecidable | VERIFIED* | x_n membership encodes the complement of an arbitrary set A through a noncomputable outcome function |
| Theorem 3.5.9 | Finite observation and decidability of E_r | VERIFIED* | Compactness, finite branching, effective successors, and promised totality checked |
| Counterexample 3.5.10 | Decidable E_r need not be Presburger-definable | VERIFIED* | Transition graph, E_r characterization, and non-periodicity argument checked |
| Theorem 3.5.11 | Reduction to finite reachability boundary sources | VERIFIED* | Both inclusions checked under finite branching and totality assumptions |
| Theorem 3.5.12 | Decidability equivalence with the finite-source cone | VERIFIED* | Correct as a fixed-instance, non-uniform equivalence; not a uniform transformation |
| Counterexample after Corollary 3.5.12 | Non-uniformity of the reverse reduction | VERIFIED* | Internal scoped check: the computable finitely branching construction makes reachability of x from u equivalent to halting while E_r remains {y}; not independent peer review |
| Corollary 3.5.13 | Relative Presburger equivalence with the finite-source cone | VERIFIED* | Both directions follow from Theorem 3.5.11 using complements relative to S and finite exceptional sets; no Presburger-definability assumption on S is needed. The source proves that relative and ambient definability coincide when S is Presburger-definable. |
| Theorem 3.5.14 | Finite-control additive systems | VERIFIED* | Regular path languages and effective Parikh-image construction checked |
| Theorem 3.5.15 | Finite modular guards | VERIFIED* | Finite residue-control expansion checked |
| Corollary 3.5.16 | Unconditional rules as m=1 | VERIFIED* | Direct specialization of Theorem 3.5.15 |
| Theorem 3.5.17 | Fixed coordinate resets | VERIFIED* | Corrected initial-mode automaton is now integrated in source version 0.3.77; prior 0.3.76 defect remains in audit history |
| Theorem 3.5.18 | Signed increments and VAS/VASS boundaries | VERIFIED* | VASS dimension 2/3 and VAS dimension 5/6 boundaries checked against primary literature |
| Theorem 3.5.19 | Fixed positive thresholds versus zero tests | VERIFIED* | Threshold-to-VASS equivalence and two-counter Minsky reduction checked |
| Sections 3.5.20–3.5.21 | Transfer requirements and class summary | VERIFIED* | Qualified summary checked against the reviewed reductions and model classes |
| Theorem 3.5.22 | Fixed thresholds with nonnegative increments | VERIFIED* | Finite saturation abstraction and effective weighted-automaton proof checked |
| Theorem 3.5.23 | Transfer of VASS non-semilinearity to E_r | VERIFIED* | One-step outcome assignment and finite-boundary reduction checked |
| Theorem 3.5.24 | Flat control graphs | VERIFIED* | Flatness definition and Comon–Jurski relational counter-system result checked |
| Theorem 3.5.25 | Presburger-definability decision for signed-increment systems | VERIFIED* | Petri-net encoding and GRE23 semilinearity algorithm checked |
| Theorem 3.5.26 | General impossibility of deciding E_r | VERIFIED* | Halting reduction checked under the stated computability and branching assumptions |
| Theorem 3.5.27 | Constructive membership for VAS-reducible systems | VERIFIED* | Petri-net reachability reduction and finite-boundary application checked |
| Theorem 3.5.28 | Hierarchical zero tests | VERIFIED* | Matches Bonnet Definition 5.1; reachability decidability checked |
| Theorem 3.5.29 | Hierarchical inhibitor and reset arcs (HIRPN) | VERIFIED* | Definition and reachability result match Akshay et al., Theorem 4.2 |
| Theorem 3.5.30 | Hierarchical transfer arcs with destination restriction (HIRcTPN) | VERIFIED* | Definition 3.4, destination restriction, and reachability result checked |
| Section 4 | Event and process inevitability | VERIFIED* | State predicates, transition predicates, ordered stage sequence, and finite maximal counterexamples checked |
| Countermodels 5.1–5.2 | Local step uniqueness versus later inevitability | VERIFIED* | Both finite-control graphs and their maximal histories checked |
| Section 6 and Countermodel 6.1 | Model-relative inevitability and model extension | VERIFIED* | Universal quantification over a nonempty model class and the extension countermodel checked |
| Section 7 | Avoidance and changing conditions | VERIFIED* | Distinguishes path choice, changed model/initial state, and agent/environment strategy without conflating quantifiers |
| Section 9 | Role of Constraint Field | VERIFIED* | Minimum formalization obligations are coherent; the section is a requirements list, not a completed definition |
| Section 10 | Transition-coverage and encoding-completeness contract | VERIFIED* | Edge inclusion/equality implications checked, including preservation of terminal states and nonempty infinite-history classes |
| Section 8 | Probability versus structural inevitability | VERIFIED* | Almost-sure occurrence and universal path inevitability correctly distinguished |
| Section 11 | Internal cross-references | EXCLUDED | References to other internal NEC documents and historical APIs are outside the authorized publication scope |
| Definition 12.1 | Reachability without prior target visit | VERIFIED* | Exact path-prefix and target-avoidance convention checked |
| Theorem 12.2 | Finite-state criterion for MaxInev | VERIFIED* | Both directions checked, including finite dead ends, cycles before first target, and cycles after target |

## Completed review findings

### Lemma 3.5.1 — verified under the stated definitions

The proof follows directly from the non-emptiness of the maximal-history set and the single-valuedness of the outcome function: one maximal history cannot be assigned two distinct outcomes. This is conditional on Definition 3.5 and is not an independent verification of the underlying history semantics.

### Countermodel 3.5.2 — verified

The transition graph has the two stated finite maximal histories ending at the terminal state and also admits infinite alternating histories. The outcome assignment gives distinct outcomes to the two finite histories and `⊥` to all other maximal histories. Since the two selected histories have exactly the same visited-state set, every state-target predicate classifies them identically. It therefore cannot represent the outcome distinction. The presence of the additional infinite histories does not affect this argument.

### Theorem 3.5.3 — verified under the stated definitions

The necessity direction is valid: if a state set `G_r` characterizes exactly the histories with outcome `r`, no negative history can visit `G_r`; hence `G_r ⊆ E_r`. Every positive history must therefore intersect `E_r`.

The sufficiency direction is valid: choosing `G_r = E_r` excludes every negative history by construction and includes every positive history exactly under the theorem's stated intersection condition. The argument does not require finite state space, finite histories, or computability of `G_r`.

**Qualification:** this verifies the theorem's set-theoretic equivalence conditional on the source definitions of `MaxPaths_K(s)`, `Out_K^s`, and `E_r`. It does not independently verify those foundational definitions or any effective/decidability claim. The result is therefore marked `VERIFIED*`, not as a blanket certification of the surrounding section.

### Theorem 3.5.6 — verified under the stated history-tree construction

For any target-node set `A`, the histories reaching it are exactly the union of cylinders `[h]` for `h∈A`, hence form an open set. Conversely, every open set in the stated prefix topology is such a union and is represented by choosing its defining prefixes as target nodes. The correspondence between maximal branches of the history tree and maximal histories of the original system holds because its nodes are precisely finite prefixes of maximal histories: finite maximal branches terminate only at terminal histories, while infinite branches determine infinite histories.

**Qualification:** this checks the topological equivalence conditional on the source's definition of `T_s` and the history-tree construction. It does not verify any later rank characterization or the omitted internal dependency paragraph.

### Theorem 3.5.7 — review opened

The enumeration argument is being checked against the exact meaning of “finite prefixes of histories,” the construction of cylinders, and the existence of maximal continuations for admissible finite prefixes. No correctness status is assigned yet. The distinction matters because an enumerated finite extension must genuinely occur on a negative maximal history for the reverse inclusion in the proof.

### Theorem 3.5.7 — verified under the effective-prefix interpretation

The proof is valid provided “finite prefixes are effectively enumerable” means that all finite admissible transition prefixes from the fixed initial state are effectively enumerable. For any such prefix, either its last state is terminal or it has a successor. Because the successor relation is effectively enumerable, a successor can be found by search whenever one exists; repeating this construction yields a maximal continuation. Thus every enumerated admissible finite extension lies on at least one maximal history. If its cylinder is contained in the negative class, all states in that extension occur on negative maximal histories. Conversely, openness supplies a negative cylinder prefix along any negative maximal history, and the finite extension reaching a chosen occurrence of a state is eventually enumerated. This establishes both inclusions.

**Qualification:** the source should state this interpretation explicitly. If “effectively enumerable finite prefixes” does not guarantee complete enumeration of all admissible finite paths, or if arbitrary extensions need not have maximal continuations under the adopted foundations, the proof requires an additional hypothesis. The status VERIFIED* is conditional on the interpretation above.

### Theorem 3.5.9 — verified under the stated effective finite-branching assumptions

The space of maximal histories of a finitely branching tree is compact when finite terminal histories are represented by the specified repeated end marker. The total oracle computation halts on every maximal history, so the cylinders on which its output is determined by a finite prefix form an open cover. Compactness gives a finite subcover and therefore a uniform finite observation bound.

The proposed search for that bound is effective under the promise of totality: for a candidate horizon, there are finitely many admissible prefixes and terminal histories up to that horizon. Partial-oracle simulation either halts using only known symbols, requests a symbol beyond the candidate prefix, or would run forever without further queries. The last case contradicts totality on any maximal continuation of that prefix. Hence the search eventually finds a valid horizon.

After classification of the finite horizon prefixes, a state occurs on some negative maximal history exactly when it is already in a negative prefix or is reachable from the last nonterminal state of one. The reachability decision procedure therefore decides the complement of E_r and hence E_r.

**Qualification:** this is a promise result. It does not decide whether an arbitrary oracle program is total on all maximal histories. It also relies on the finite-branching and effective-successor assumptions to ensure a finite set of prefixes at every fixed horizon and the existence of maximal continuations.

### Counterexample 3.5.10 — verified

The transition relation has exactly the two stated maximal histories: one terminal positive branch and one infinite branch whose second coordinate doubles at every step. The negative branch visits exactly (0,0) and (2,2^n) for n in N, so the stated complement is E_r. Membership in this set is decidable by checking whether the state is (0,0) or whether its first coordinate is 2 and its second coordinate is a power of two. The slice at first coordinate 2 is the complement of the powers of two. Since unary Presburger-definable sets are ultimately periodic and the powers of two are not ultimately periodic, neither is their complement. Thus E_r is decidable but not Presburger-definable.

### Theorem 3.5.11 — verified under the inherited assumptions

The equality
\[
S\setminus E_r=F_N^-\cup Cone_K(B_N^-)
\]
is valid. Any negative maximal history is classified by its finite horizon prefix; a state on that history is either already in the prefix or reachable from its final nonterminal state. Conversely, a state in a negative prefix is on a negative maximal continuation, and a state reachable from a negative prefix boundary can be extended to a maximal history because the system is finitely branching with effectively enumerable successors. The finite-branching assumption and promised totality inherited from Theorem 3.5.9 are essential to the effective construction of the horizon and finite boundary sets.

### Theorem 3.5.12 — verified as a non-uniform equivalence for fixed sets

Since \(F_N^-\) is finite and effectively specified, the identity in Theorem 3.5.11 implies that \(E_r\) is decidable exactly when the fixed cone \(Cone_K(B_N^-)\) is decidable. The reverse direction uses the finite exceptional set \(C_N=F_N^-\cap Cone_K(B_N^-)\). Its finiteness makes it decidable for each fixed instance by hard-coding its elements, but does not supply a uniform algorithm to recover those elements from the system description. The source's later uniformity warning is therefore necessary and correct.

### Corollary 3.5.13 — verified under relative Presburger-definability

The source now defines a set \(A\subseteq S\) to be relatively Presburger-definable in \(S\) when there is an ambient Presburger formula \(\varphi(x)\) such that \(A=\{x\in S:\varphi(x)\}\). This is the correct notion for the theorem because all relevant sets, including \(E_r\), \(F_N^-\), \(C_N\), and \(Cone_K(B_N^-)\), are subsets of the state space \(S\).

Let \(C_N=F_N^-\cap Cone_K(B_N^-)\). Theorem 3.5.11 gives
\[
S\setminus E_r=F_N^-\cup Cone_K(B_N^-)
\]
and hence
\[
Cone_K(B_N^-)=((S\setminus E_r)\setminus F_N^-)\cup C_N.
\]
Every finite subset of the effectively coded state space is relatively Presburger-definable: a finite disjunction of equalities to its code tuples defines it on \(S\). Relative Presburger-definability is closed under Boolean operations on subsets of \(S\). Therefore, if the cone is relatively definable, the first equality gives relative definability of \(S\setminus E_r\), and its relative complement gives relative definability of \(E_r\). Conversely, if \(E_r\) is relatively definable, the second equality and closure under finite set difference and union give relative definability of the cone. Both implications are valid without assuming that \(S\) itself is Presburger-definable.

The repair changes the semantic label of the property, not the underlying reachability identity. The earlier counterexample \(S=\{2^n:n\in\mathbb N\}\) no longer contradicts the result: \(E_r=S\) is relatively Presburger-definable in \(S\) by the formula \(0=0\), while the empty cone is relatively definable by \(0=1\).

**Uniformity qualification retained.** The equivalence concerns definability of fixed subsets in a fixed instance. It does not yield a uniform algorithm transforming a formula for one set into a formula for the other across arbitrary system descriptions. The finite exceptional set \(C_N\) may still encode noncomputable information uniformly across instances.

### Theorems 3.5.14–3.5.17 — verified under their specialized state-space assumptions

**Theorem 3.5.14.** For each finite-control source and target control state, the sequences of control edges form a regular language. Since each edge contributes a fixed nonnegative vector, the reachable counter vectors are the image of the Parikh image under a fixed additive map. Parikh's theorem gives semilinearity, and the construction is effective. Finite unions over control states and the finite source set preserve effective semilinearity.

**Theorem 3.5.15.** The finite modular guard can be incorporated into the finite control by storing the current residue vector modulo the common modulus. Each original transition becomes finitely many guarded finite-control edges updating the residue state and retaining the same nonnegative weight. Paths in the expanded finite graph correspond exactly to valid original paths. The same Parikh-image argument applies.

**Corollary 3.5.16.** The unconditional case is the specialization \(m=1\).

**Theorem 3.5.17 — source defect corrected in version 0.3.77.** In source version 0.3.76, the automaton started in state P and immediately accumulated increments. A later selected reset could not erase those earlier contributions; the path with increment +1 followed by reset to 0 was a counterexample to the proof construction. The source proof has now been replaced in version 0.3.77 by an automaton that nondeterministically chooses at the beginning between a no-reset mode N and a reset-expected mode W. Mode W ignores all actions until the last reset is selected; mode C counts the reset constant and subsequent increments. The corrected proof establishes both directions of the exact path/weight correspondence and is now part of the canonical source. The historical defect remains recorded here for audit purposes.

**Scope qualification:** The specialized theorems 3.5.14, 3.5.15, and 3.5.17 use \(S=Q\times\mathbb N^d\) with finite \(Q\), so their state spaces are Presburger-definable in the ambient sense. Their earlier proofs therefore remain valid under the stronger ambient notion as well as under the corrected relative notion.

### Theorem 3.5.18 — verified against primary literature

The two model classes are correctly distinguished. For finite-control VASS, reachability sets are effectively semilinear in dimension at most two, while non-semilinear reachability sets occur in dimension three. Leroux and Sutre's CONCUR 2020 paper states this distinction explicitly in its introduction. For VAS without finite control, Hopcroft and Pansiot establish effective semilinearity through dimension five and give a non-semilinear example in dimension six. These are different dimension bounds for different models and must not be conflated.

The threshold-to-VASS translation is exact coordinatewise: the original enabling conditions \(x_i\ge c_i\) and \(x_i+v_i\ge0\) combine to \(x_i\ge\max(c_i,-v_i,0)\). The resulting input and output vectors are nonnegative and preserve the update \(x_i\mapsto x_i+v_i\). The reverse encoding is immediate.

### Theorem 3.5.19 — verified under the stated two-counter model

A finite-control machine with two independent unbounded counters, increment/decrement operations, and exact zero tests can simulate a two-counter Minsky machine. The reachability problem for this general class is therefore undecidable. The cited CONCUR 2020 primary paper explicitly records undecidability of VASS with zero tests on both counters by direct simulation of two-counter Minsky machines. The result must remain scoped to two available zero tests and sufficient finite control; it does not automatically transfer to a single zero test or narrower subclasses.

### Theorem 3.5.22 — verified under its stated nonnegative-increment restriction

The finite abstraction \(\alpha_i(x_i)=\min(x_i,C_i)\) is exact for all fixed threshold guards because each threshold is at most \(C_i\). With nonnegative increments, the saturated value updates deterministically as \(\min(C_i,\alpha_i+v_i)\). The product of the finite control state and all saturated coordinates is finite. Every path in the resulting weighted finite automaton corresponds to an admissible original path, and its accumulated nonnegative weight plus the source vector gives the exact final counter vector. The Parikh-image argument yields effective semilinearity. The specialized state space \(Q\times\mathbb N^d\) is Presburger-definable, The specialized state space \(Q\times\mathbb N^d\) is Presburger-definable in the ambient sense. The transfer to \(E_r\) is therefore valid under both ambient and relative Presburger-definability.

### Theorem 3.5.23 — verified

The construction adds two fresh control states and two outgoing transitions from the new initial configuration: one immediate positive-result terminal branch and one branch entering the original VASS initial configuration with the negative result fixed by the first transition. The result function is total and depends only on the first transition. The negative boundary source set is the original VASS initial configuration, and the negative boundary prefix contributes only the new initial state and that source. The reachability cone from the source is exactly the original VASS reachability set. The complement of \(E_{r_0}\) is therefore the union of that reachability set and one fresh singleton. Since the constructed state space has finite control over \(\mathbb N^d\), it is Presburger-definable; Presburger-definability of \(E_{r_0}\) would imply Presburger-definability of the original non-semilinear VASS reachability set, a contradiction. Membership remains decidable because VASS reachability is decidable.

### Theorem 3.5.24 — verified against the cited flat relational counter-system result

The stated graph condition matches the flatness definition in Demri's counter-system notes: every control state belongs to at most one simple cycle, and there is at most one transition between any two control states. Each transition in the NEC class is a relational counter-system transition: the fixed threshold tests, affine updates \(x'_i=x_i+v_i\), and non-negativity conditions are conjunctions of permitted difference/constant constraints. Comon–Jurski's Theorem 1.4.3 gives an effectively computable Presburger formula for reachability between each pair of control states. The finite-source cone is a finite disjunction of these formulas with the source vectors substituted. The specialized state space \(Q\times\mathbb N^d\) is Presburger-definable, so the transfer to \(E_r\) is valid.

### Theorem 3.5.25 — verified under the GRE23 semilinearity algorithm

The finite-control signed-increment system with fixed lower thresholds is encoded as an ordinary Petri net by adding one control place per finite control state and preserving exactly one control token. For each rule, the input vector is \(a_i=\max(c_i,-v_i,0)\), and the output vector is \(b_i=a_i+v_i\). This makes the Petri transition enabled exactly when the original threshold and non-negativity conditions hold, and it updates counters by \(v_i\). A fresh initial place and one initialization transition per source in \(B\) encode a finite set of initial configurations. No transition recreates the fresh initial token, so the net reachability set is exactly the encoded cone plus the single fresh initial marking.

The encoding is a finite-control embedding. Slicing by the unique control token and projecting to counter coordinates preserve semilinearity; adding or removing one singleton does not change semilinearity. Hence the Petri-net reachability set is semilinear exactly when \(Cone_K(B)\) is semilinear. Guttenberg–Raskin–Esparza provide an effective decomposition of VAS reachability sets and explicitly derive a decision algorithm for semilinearity. In the positive case the decomposition yields a finite union of linear sets; in the negative case it identifies a non-semilinear component. This decides the cone property. Since the specialized state space \(Q\times\mathbb N^d\) is Presburger-definable, the corrected form of the \(E_r\)-transfer criterion applies.

### Theorem 3.5.26 — verified

The reduction from the halting problem is effective. The initial state has exactly two successors, and the outcome is determined by that first transition. The branch through \(b\) enumerates input values \(n\), either continuing to \(u_{n+1}\) or starting the deterministic computation of \(M(n)\). The state \(t_n\) is reachable from \(b\) exactly when \(M(n)\) halts. All histories through \(b\) have outcome \(q\ne r\), while the unique history through terminal \(g\) has outcome \(r\). Hence \(t_n\notin E_r\) exactly when \(M(n)\) halts. Every state has at most two successors, and the transition system is computable and finitely branching. A hypothetical uniform membership algorithm would decide the halting problem.

### Theorem 3.5.27 — verified

The Petri-net encoding from Theorem 3.5.25 preserves each transition's enabling condition and update. A fresh initial place selects exactly one source from the finite set \(B\), and the target marking encodes the specified target configuration. Petri-net/VAS reachability therefore decides membership in \(Cone_K(B)\). The finite-observation boundary from Theorem 3.5.11 then reduces membership in \(E_r\) to a finite-set check and one cone-membership query. The theorem does not require semilinearity of the cone; this correctly separates point-membership decidability from Presburger-definability.

### Theorem 3.5.28 — verified against the hierarchical-zero-test model

The definition matches Bonnet's Definition 5.1: a transition of level \(i\) is enabled only when the first \(i\) counters are zero and the updated vector remains nonnegative. The finite-control encoding adds control places after all counter places, so they do not enter any tested prefix. Each transition preserves its zero-test level, counter update, and control-state change. Bonnet's Chapter 5, Theorem 15 (Section 5.2.6) establishes decidability of reachability for VAS with hierarchical zero-tests; the thesis also attributes the original result to Reinhardt. The resulting exact-reachability solver applies to the finite source cone and then to \(E_r\).

**Citation normalization:** the reference should be written as “Bonnet, Chapter 5, Theorem 15 (Section 5.2.6), based on the hierarchical-zero-test model of Definition 5.1,” rather than the ambiguous label “Theorem 5.15.”

### Theorem 3.5.29 — verified against HIRPN

The source class is exactly a Petri net with hierarchical inhibitor and reset pre-arcs (HIRPN), with one total order on places and the condition that every lower place has a special incoming arc whenever a higher place has one. The finite-control encoding places new control places above all counter places and uses only ordinary arcs on them, preserving the hierarchy. The source paper's Theorem 4.2 establishes reachability decidability for HIRPN. The reduction from finite sources to one initial marking and the final target marking preserve exact reachability.

### Theorem 3.5.30 — verified against HIRcTPN

The source destination restriction is exactly Akshay et al.'s Definition 3.4:
\[
F(p,t)=S_{p'}\Longrightarrow F(p',t)\in\mathbb N.
\]
It permits an ordinary input arc from the destination place but forbids an inhibitor, reset, or transfer special arc from that destination into the same transition. The source's transfer-gadget explanation matches the primary paper: ordinary input tokens at the destination are consumed by the preparatory transition before transfer; the transfer then moves all tokens from the source; the later inhibitor check from the source ensures it has been emptied. A special arc from the destination would interfere with the gadget, which is why the restriction is required. The paper's Theorem 4.2 proves reachability decidability for HIRcTPN. The finite-control and finite-source encodings add only ordinary arcs and new places above the original places, preserving both hierarchy and the destination restriction.

### Section 2 and Definitions 3.1–3.5 — verified under the stated sequence conventions

The base model \(K=(S,R,S_0)\) consistently distinguishes states, one-step transitions, and admissible initial states. A history is a finite or infinite sequence whose adjacent states satisfy \(R\). The finite-horizon set contains exactly the prefixes with the specified number of transitions. The maximal-history definition correctly includes infinite histories and finite histories ending at a state with no successor. The primary inevitability definition explicitly requires a non-empty set of maximal histories, avoiding vacuous truth. The separate infinite-history and stable-tail properties are not conflated with the primary finite-and-infinite maximal-history semantics. The outcome function is total on the specified maximal-history domain and explicitly includes \(\bot\).

**Qualification:** this check concerns the internal coherence of the definitions as written. It does not impose a global existence theorem for maximal histories in arbitrary transition systems; the source correctly keeps non-emptiness as an explicit condition. The global initial-state version also explicitly excludes an empty \(S_0\).

### Sections 4–8 — verified at the stated semantic level

**Section 4.** State events are predicates on states; transition events are subsets of the transition relation. In either case, a finite maximal history terminating before the event is a counterexample. A finite ordered process \(G_1,\ldots,G_n\) is correctly expressed by strictly increasing history indices \(j_1<\cdots<j_n\). The section correctly leaves repeated, branching, and more complex temporal properties outside the minimal language.

**Section 5.** Countermodel 5.1 has one immediate successor but admits an infinite maximal history that avoids the later target. Countermodel 5.2 has two immediate successors, but every maximal history reaches the target within two transitions. These establish that immediate-step uniqueness is neither sufficient nor necessary for outcome inevitability.

**Section 6.** The class-level property quantifies universally over a nonempty class of models with consistent state/goal identification. A finite sample proves the property only for that sample. Countermodel 6.1 correctly shows that adding a new admissible branch can destroy inevitability that held in a smaller model.

**Section 7.** The section distinguishes choosing another history under fixed \(K,s\), changing the model or initial conditions, and an agent strategy interacting with an environment. These operations have different quantifier structures; the text correctly avoids introducing a game semantics without a concrete need.

**Section 8.** Probability one is not equivalent to structural inevitability: a measure may assign zero probability to a formally admissible avoiding history. Structural inevitability quantifies over all admissible histories, while almost-sure inevitability concerns the measure of the avoiding set. The distinction is correct and appropriately conditional on an explicitly defined measure.

### Definition 12.1 and Theorem 12.2 — verified for finite graphs

The set \(AvoidReach_K(s,G)\) contains exactly states reachable by a finite path that has not visited \(G\), including the zero-length path at \(s\) when \(s\notin G\). If \(s\in G\), it is empty.

For a finite graph, \(MaxInev_K(s,G)\) is equivalent to:
1. every state in \(AvoidReach_K(s,G)\) has a successor; and
2. the subgraph induced by \(AvoidReach_K(s,G)\) is acyclic.

Necessity of the first condition follows because an avoiding terminal state yields a finite maximal counterexample. Necessity of the second follows because an avoiding reachable cycle yields an infinite maximal counterexample. For sufficiency, an avoiding finite maximal history violates the first condition; an avoiding infinite history in a finite graph repeats a state and yields a cycle, violating the second. Since the graph is finite and nonempty, at least one maximal history exists. The additional counterexample correctly shows why cycles reachable only after first entering \(G\) do not refute inevitability.

A positive natural-number ranking that strictly decreases on every edge within the avoiding subgraph exists exactly when that finite subgraph is acyclic; together with the no-dead-end condition, it provides a finite certificate of inevitability.

**Scope restriction:** Section 12 implementation paths, API names, test counts, and engineering details are excluded from the publication. Only the mathematical definition, theorem, proof, and counterexample are candidates for translation.

### Sections 9–10 — verified as semantic requirements and a finite coverage contract

**Section 9.** The section does not provide a completed formal definition of Constraint Field. It correctly states the minimum obligations that any later formalization must discharge: state space and identity, initial conditions, transition relation, admissible finite and infinite histories, horizon and terminal semantics, environmental and agent changes, and completeness relative to the subject theory. These are necessary modeling obligations, not a claim that the named field has already been formally constructed. The publication must preserve this open status.

**Section 10.** With the same finite state carrier, the three cases are correctly distinguished:
- \(R_{ref}=R_{enc}\): exact transition representation.
- \(R_{ref}\subseteq R_{enc}\): conservative edge extension. Every reference path is an encoded path, but for inclusion of maximal histories the terminal-state set must also be preserved. Otherwise, a finite reference-maximal history may cease to be maximal in the encoded model.
- \(R_{ref}\not\subseteq R_{enc}\): at least one reference transition is missing; a positive inevitability conclusion on the smaller encoded graph is unsafe.

For the primary maximal-history semantics, same carrier, same initial state, edge inclusion, and equal terminal-state sets imply \(H_{real}\subseteq H_{enc}\). Therefore, inevitability on all encoded maximal histories implies inevitability on all reference maximal histories. The reverse implication does not follow because added transitions may introduce an avoiding history.

For the infinite-history-only auxiliary semantics, non-emptiness of the reference class of infinite histories must be established separately. An encoded extension may add a cycle and thereby create infinite histories where the reference model had none; without this condition, the implication could be vacuous on the reference side.

The formula in Section 10.1 is a direct consequence of universal quantification over an included nonempty class of histories. The section correctly warns that relation inclusion cannot be inferred from schema similarity and that a finite comparison proves only a relationship between the two supplied finite relations, not completeness of the reference model relative to the real world or subject theory.

**Scope:** implementation function names and code details in this section are excluded from the publication. The mathematical coverage contract is retained.

## Resolved editorial numbering issue

The historical source had a gap between Theorems 3.5.25 and 3.5.27. The available source history did not establish why the number 3.5.26 was absent. The editorial resolution was to renumber the five existing results formerly numbered 3.5.27–3.5.31 as Theorems 3.5.26–3.5.30. No theorem statement, assumption, proof, or mathematical content was changed. The review ledger below preserves the fact that the initial review was performed against the earlier labels; the current theorem table and proof sections use the normalized labels.

## Mandatory proof protocol

For every item, the review must record:

1. exact statement and all quantified domains;
2. every hypothesis actually used;
3. definitions and notation required to read the statement independently;
4. proof checked line by line, including both directions of equivalences;
5. edge cases: empty sets, terminal states, finite and infinite histories, non-total relations, and non-termination;
6. effective/computability assumptions where an algorithm is claimed;
7. external results and exact theorem numbers, with primary-source verification;
8. conclusion and any corrected statement, without silently changing the source.

## Scope restrictions

- Review only NEC-027 and the minimum mathematical material required to verify it.
- Do not import or disclose other internal NEC documents, unpublished axioms, internal implementation material, implementation code, private APIs, or engineering mechanisms.
- Section 12 implementation details are excluded. The mathematical statement of Theorem 12.2 may be reviewed independently of its reference implementation.
- Sections 9–10 have been reviewed and translated as a self-contained requirements/coverage contract.
- Section 11 internal cross-references are not publication dependencies unless replaced by self-contained proofs or independently accessible primary sources.
- Section 14 remains an internal work checklist and is not part of the paper.

## Review log

| Date | Action | Result |
|---|---|---|
| 2026-12-03 | Created theorem-by-theorem review ledger against source blob `8822687721a138cb9219ffb7448178ff4175eebc` | Initial ledger created; superseded by source 0.3.77 after the reset-proof correction |
| 2026-12-03 | Reviewed Section 2 and Definitions 3.1–3.5 | VERIFIED* under the stated finite/infinite sequence and maximality conventions |
| 2026-12-03 | Checked Lemma 3.5.1 and Countermodel 3.5.2 | VERIFIED* under the stated outcome-function semantics |
| 2026-12-03 | Checked Theorem 3.5.3 | VERIFIED* under the stated definitions |
| 2026-12-03 | Checked Theorem 3.5.6 | VERIFIED* under the stated history-tree and prefix-topology definitions |
| 2026-12-03 | Reviewed Theorem 3.5.7 | VERIFIED* conditional on effective enumeration of all admissible finite prefixes and maximal continuation |
| 2026-12-03 | Reviewed Theorem 3.5.9 | VERIFIED* under finite branching, effective successors, and promised totality |
| 2026-12-03 | Reviewed Counterexample 3.5.10 | VERIFIED*; decidability and non-Presburger-definability argument checked |
| 2026-12-03 | Reviewed Theorem 3.5.11 | VERIFIED* under the inherited finite-branching and totality assumptions |
| 2026-12-03 | Reviewed Theorem 3.5.12 | VERIFIED* as a non-uniform equivalence for fixed sets |
| 2026-12-03 | Reviewed original Corollary 3.5.13 | DEFECT FOUND: relative complement was treated as ambient Presburger-definable without a condition on S |
| 2026-12-03 | Reviewed Theorems 3.5.14–3.5.16 | VERIFIED*; specialized state space Q×N^d satisfies the missing condition and weighted-automaton proofs check out |
| 2026-12-03 | Reviewed Theorem 3.5.17 | Source proof defect found; corrected finite-state construction recorded in PROOF_REPAIR_3.5.17.md and theorem statement marked VERIFIED* |
| 2026-12-03 | Reviewed Counterexample 3.5.8 and Corollaries 3.5.4–3.5.5 | VERIFIED* under the stated outcome and finite-family assumptions |
| 2026-12-03 | Reviewed Theorems 3.5.18–3.5.19 | VERIFIED* against primary VAS/VASS and two-counter zero-test sources |
| 2026-12-03 | Reviewed Sections 3.5.20–3.5.21 | VERIFIED* as qualified transfer conditions and a summary of reviewed classes |
| 2026-12-03 | Reviewed Theorems 3.5.22–3.5.25 | VERIFIED*; saturation abstraction, VASS reduction, flatness theorem, and GRE23 Petri-net encoding checked |
| 2026-12-03 | Reviewed results then numbered 3.5.27–3.5.31 (now 3.5.26–3.5.30) | VERIFIED* under finite-branching, Petri-net, hierarchy, and transfer-destination assumptions |
| 2026-12-03 | Reviewed Sections 4–8 | VERIFIED* for event/process, local-versus-global, model-relative, avoidance, and probability semantics |
| 2026-12-03 | Reviewed Sections 9–10 | VERIFIED* as an open formalization contract and finite transition/history coverage condition |
| 2026-12-03 | Reviewed Definition 12.1 and Theorem 12.2 | VERIFIED* for finite graphs, including terminal and cycle counterexamples |
| 2026-12-03 | Scoped Section 11 and Section 14 | EXCLUDED from publication edition; internal cross-references and work checklist are not included |
| 2026-12-03 | Corrected canonical source theorem 3.5.17 | Source version 0.3.77; corrected initial-mode automaton integrated and translation part 06 rebased |
| 2026-12-03 | Sampled historical source versions for the numbering gap | Gap confirmed in 0.3.32, 0.3.75, 0.3.76, and 0.3.77; origin was not established |

## What this ledger is not

This ledger is not a peer-review certificate, not evidence that any theorem is correct, and not authorization to publish.
| 2026-12-03 | Corrected Corollary 3.5.13 in canonical source | Version 0.3.80; relative Presburger-definability explicitly defined; both implications checked from Theorem 3.5.11 |
| 2026-12-03 | Expanded Theorem 3.5.26 source-history audit | All three listed branches, 112 file-specific commits, issue/PR search, tag refs, and releases checked; no origin established |
| 2026-12-03 | Added ambient/relative Presburger equivalence lemma to canonical source | Source version 0.3.80; this explicitly justifies finite-control applications of Corollary 3.5.13 |
| 2026-12-03 | Normalized theorem numbering in canonical source and publication translation | Former results 3.5.27–3.5.31 are now 3.5.26–3.5.30; mathematical content unchanged; source baseline 0.3.80 |
