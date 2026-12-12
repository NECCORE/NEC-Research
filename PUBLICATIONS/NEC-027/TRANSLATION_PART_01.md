# NEC-027 — Inevitability Semantics

**Source version:** 0.3.80  
**Source blob:** 7f514897a4630f2b4c203a0dc1fbe8c2d9246117  
**Translation status:** Partial working translation; not approved for release  
**Source language:** Russian  
**Publication language:** English

> Editorial note: This file contains only the translated opening sections. It is not a complete publication. Internal cross-references have not been carried into the publication text; any resulting dependency must be resolved before the relevant claim can be released.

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

## Translation record

- Sections translated: 1–2.
- Source sections: 1–2 of NEC-027, version 0.3.77; source-baseline metadata reconciled to 0.3.80.
- Editorial change: removed the internal document identifiers from the opening comparison and retained the self-contained mathematical distinction between immediate-transition necessity and outcome inevitability.
- Mathematical review: pending.
- Independent translation review: pending.
