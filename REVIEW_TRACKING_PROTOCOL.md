# Review Submission and Tracking Protocol

**Publication:** NEC-027 v0.1.3  
**DOI:** https://doi.org/10.5281/zenodo.25110158  
**Status:** Preliminary; independent peer review has not been completed.

## Purpose

This protocol explains how external findings are received, recorded, examined, answered, and linked to publication changes. It does not certify the paper or imply that any reviewer has accepted an invitation.

## Where to submit

Use [Issue #1 — Call for independent review](https://github.com/NECCORE/NEC-Research/issues/1) as the primary entry point. Open a separate issue for a distinct substantive finding when that makes discussion and resolution clearer. Do not submit credentials, private contact details, or unrelated internal NEC material.

## Required information

A useful finding identifies:

1. The exact publication version and, where relevant, the PDF or source checksum.
2. The section, definition, lemma, theorem, equation, or source line.
3. The exact statement being examined.
4. The assumptions and quantifier scope used.
5. The alleged defect, ambiguity, missing hypothesis, or question.
6. A counterexample, proof sketch, citation, or reproducible artifact where possible.
7. The reviewer's relevant expertise and any conflict of interest.

For translation findings, identify both the English passage and the corresponding Russian source passage.

For formal verification artifacts, disclose the prover and version, imported libraries, axioms, admitted statements, and any remaining obligations. A formalization of a different statement does not verify the published statement.

## Finding lifecycle

- OPEN — received; awaiting initial classification.
- TRIAGED — category and scope identified.
- UNDER REVIEW — substantive examination is in progress.
- CONFIRMED — the finding has been independently reproduced or established.
- NOT REPRODUCED — the reported defect could not be reproduced; this is not automatically a rejection.
- ACCEPTED FOR CORRECTION — a correction is approved for preparation.
- ANSWERED — a reasoned response is recorded without changing the publication.
- RESOLVED — examination is complete and the response and rationale are recorded.
- DEFERRED — more information or examination is required.
- OUT OF SCOPE — outside this publication's declared scope; the reason must be stated.

A finding is not silently erased because it is disputed, rejected, or not reproduced. Status changes must retain their discussion history and rationale.

## Review independence

A reviewer must explicitly agree to review. Relevant expertise and conflicts of interest must be disclosed. A person who prepared or corrected a particular proof is not an independent reviewer of that same proof. Reviewer status is never inferred from a name appearing in a candidate list or from an unanswered invitation.

## Final review report

A report should identify the reviewer, relevant expertise, exact version and scope examined, method, findings, limitations, date, and permission to publish the report. "No error found" means only that no error was identified within the stated scope and method; it is not proof that the entire document is correct.

## Publication changes

The published v0.1.3 edition is not silently overwritten. Any correction must be recorded as a new version, with a change log and a clear link to the prior DOI/version. Findings, author responses, and review reports remain part of the public history, subject to privacy and publication permissions.

## What this protocol is not

This protocol is not a peer-review certificate, a guarantee that every submission will be accepted, or a claim that NEC-027 is correct.
