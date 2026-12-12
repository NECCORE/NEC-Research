# NEC-027 — Inevitability Semantics
## Working Translation, Part 11

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Translated material:** Sections 4–8  
**Mathematical review:** Scoped semantic checks completed; see MATHEMATICAL_REVIEW.md.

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

## Translation record

- Sections 4–8 translated from source version 0.3.77; source-baseline metadata reconciled to 0.3.80.
- Event predicates, transition events, ordered process stages, and the finite/infinite maximal-history distinction are preserved.
- Countermodels 5.1, 5.2, and 6.1 were checked against their transition graphs.
- The named internal concept referenced in Section 6 is omitted pending the separate Section 9 scope review; its general mathematical requirement is retained in self-contained form.
- Independent translation review: pending.
- This file is not approved for release.
