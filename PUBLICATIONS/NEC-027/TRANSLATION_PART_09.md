# NEC-027 — Inevitability Semantics
## Working Translation, Part 09

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Theorem 3.5.26 and Theorem 3.5.27  
**Mathematical review:** Both results have scoped internal checks recorded in MATHEMATICAL_REVIEW.md.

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

## Translation record

- Theorems 3.5.26–3.5.27 translated from source version 0.3.77.
- The halting reduction and the Petri-net reachability reduction were independently checked.
- The distinction between point-membership decidability and Presburger-definability is preserved.
- Independent translation review: pending.
- This file is not approved for release.
