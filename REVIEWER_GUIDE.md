# Independent Reviewer Guide

## Purpose

This repository invites independent mathematical and translation review of **NEC-027 — Inevitability Semantics**. The current English text is a preliminary working translation. It has not completed independent peer review.

## What reviewers are asked to examine

1. Definitions, domains, state spaces, and quantifier scope.
2. The exact hypotheses of each theorem, lemma, and corollary.
3. Proof steps, including both directions of equivalences.
4. Counterexamples, degenerate cases, terminal histories, and infinite histories.
5. Computability and decidability claims, including uniformity qualifications.
6. External references and whether the cited results imply the claims attributed to them.
7. Translation fidelity against the identified Russian source baseline.
8. Whether any claim relies on an unstated assumption or an excluded dependency.

## How to submit a review

Open a GitHub Issue in this repository. Use a title that identifies the exact result, for example:

- `[PROOF DEFECT] Theorem 3.5.27 — missing hypothesis`
- `[COUNTEREXAMPLE] Definition 3.1 — finite maximal histories`
- `[TRANSLATION] Section 4 — ambiguity in event semantics`
- `[REFERENCE] Theorem 3.5.29 — cited reachability result`

Include the exact file and section/theorem identifier, the passage under review, the assumptions used, the objection or proposed correction, a complete counterexample or proof sketch where possible, and references or formalization artifacts where relevant.

For formal verification submissions, identify the prover and version, imported libraries, axioms, and any admitted or unproved statements. A successful formalization of a different statement does not verify the published statement.

## Review status vocabulary

- **OPEN** — received and awaiting triage.
- **UNDER REVIEW** — being examined.
- **CONFIRMED** — the objection or result has been independently reproduced.
- **RESOLVED** — a correction or reasoned response has been recorded.
- **NOT REPRODUCED** — the claim could not be independently reproduced; this is not automatically a rejection.

## Independence and attribution

Reviewers should disclose relevant conflicts of interest and whether they contributed to the source or translation. Reviews may be attributed by name or submitted anonymously where GitHub permits, but anonymous submissions may limit follow-up.

## What this guide is not

This guide is not a claim that NEC-027 is correct, a promise that every submission will be accepted, or a substitute for a reviewer's own standards of proof.
