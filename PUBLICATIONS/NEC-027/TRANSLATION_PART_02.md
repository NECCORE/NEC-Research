# NEC-027 — Inevitability Semantics
## Working Translation, Part 02

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Definitions 3.1–3.5, Lemma 3.5.1, Countermodel 3.5.2, and Theorem 3.5.3  
**Mathematical review:** Theorem 3.5.3 has a scoped internal check; all other items remain pending.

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

## Translation record

- Source sections: opening of Section 3 through Theorem 3.5.3.
- The source text is translated without importing internal NEC references.
- Theorem 3.5.3 has a scoped internal proof check recorded as VERIFIED* in the review ledger.
- All other statements in this part remain pending mathematical review.
- Independent translation review: pending.
- This file is not approved for release.
