# Git History Rewrite and Disclosure Record

## Latest operation — 12 December 2026

The project owner previously approved rewriting the publication repository history. A later sequence of repository edits accumulated additional commits and introduced an unreviewed Gemini source bundle into the tracked publication tree. Before public visibility, the reachable history was sanitized again.

- Repository: `NECCORE/NEC-Research`
- Branch: `main`
- Previous head: `2e2d34bf60d01776c774cce8e870fdcfe42b9149`
- Previous reachable commit count: 95
- Removed from the publication tree: `PUBLICATIONS/NEC-027/NEC-027_SOURCE_PACKAGE_FOR_GEMINI.zip`
- New history: one parentless root commit containing the reviewed current publication tree
- Current refs after rewrite: one branch (`main`); no tags
- Repository visibility: private (unchanged)

The removed archive contained stale preliminary 0.1.0 copies and duplicate source/review/rights bundles. It was not identified as an approved publication artifact in the publication dossier. It has been excluded from the new root tree and therefore from the reachable `main` history.

## Disclosure checks

The current tracked text files were checked for credential patterns, local infrastructure paths, excluded implementation identifiers, malformed text remnants, and stale draft-file references. No matches were found in the targeted scan. The current publication tree contains the NEC-027 English review text, its fourteen translation parts, mathematical and translation review records, publication policies, and applicable licensing notices.

This is a targeted disclosure check, not a guarantee that every possible secret or third-party rights issue has been discovered. The Part 07 comparison table remains subject to the documented source-relationship and attribution review.

## What the rewrite achieves

- The new `main` history starts at one parentless commit.
- The unreviewed Gemini bundle and its historical copies are no longer reachable from `main`.
- The current publication tree is retained without the bundle.
- The repository remains private pending the project owner's visibility decision.

## Residual GitHub limitation

A force update changes Git references; it does not guarantee immediate physical deletion of unreachable Git objects, cached commit URLs, forks, or backup copies. Old commits and blobs may remain accessible by known SHA for some time. If an old URL remains accessible and removal is required, contact GitHub Support and request cleanup of cached references and unreachable objects.

## What this document is not

This document is not a guarantee that GitHub has physically erased every unreachable object, cached URL, fork, or backup. It is not a scientific peer-review certificate, legal opinion, or authorization to change repository visibility.
