# NEC-027 — Inevitability Semantics
## Working Translation, Part 10

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Theorems 3.5.28–3.5.30  
**Mathematical review:** Scoped internal checks completed; see MATHEMATICAL_REVIEW.md.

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

## Translation record

- Theorems 3.5.28–3.5.30 translated from source version 0.3.77.
- The hierarchical zero-test model was checked against Bonnet's Definition 5.1 and Chapter 5, Theorem 15 (Section 5.2.6).
- HIRPN and HIRcTPN definitions and reachability results were checked against Akshay et al., CONCUR 2017, Definitions 3.1–3.4, Lemma 4.1, and Theorem 4.2.
- The transfer-destination restriction and the role of ordinary input arcs at the destination are preserved explicitly.
- Independent translation review: pending.
- This file is not approved for release.
