# NEC-027 v0.1.3 LaTeX source provenance reconciliation

**Purpose:** Record recovery and verification of the original release-candidate LaTeX source accompanying the already published Zenodo PDF. This record does not change the paper, PDF, or version.

## Recovered source

- File: NEC-027_v0.1.3.tex
- Recovered from: /root/NEC-027-LATEX-WORK/release-candidate/
- SHA-256: dc50e3c68d4803ad0561ab8462869a2de619d9f8979bef190ccb0ab08695ef7e
- Size: 149,041 bytes
- Lines: 3,752
- The repository copy was verified byte-for-byte against the recovered file.
- No external input, include, graphics, or bibliography dependencies were declared in the source.
- A targeted scan found no private host paths, private network addresses, or common credential markers.

## Link to the published PDF

- PDF: NEC-027_PRELIMINARY_REVIEW_v0.1.3_LATEX.pdf
- SHA-256: 7a2bb80ac762bf03f3ac26424e2e016c48e960d6e6b0ffa0eeffcdfe2dd2568d
- MD5: c6c3ccb38a95a370ea34320ceaaece66
- Size: 242,692 bytes
- Pages: 41
- The archived build/NEC-027_v0.1.3.log records release-candidate/NEC-027_v0.1.3.tex as the XeLaTeX input and records output to build/NEC-027_v0.1.3.pdf.
- The archived build PDF and the release-candidate PDF were compared byte-for-byte; cmp returned success and both have the Zenodo SHA-256 above.

## Checksum discrepancy

The archived audit/RELEASE_SHA256SUMS.txt, audit/SECOND_BUILD_SHA256SUMS.txt, and audit/SECOND_BUILD_AUDIT.txt list TeX SHA-256 3c10e2f2d299824204c0c90778bda8ee152745a5867f758ace1fc5eb823d81db. That value does not match the recovered source file, whose actual SHA-256 is dc50e3c68d4803ad0561ab8462869a2de619d9f8979bef190ccb0ab08695ef7e.

The discrepancy is retained transparently. The archived build log identifies the recovered path as the compiler input, and the archived output PDF is byte-identical to the published Zenodo PDF. The old checksum value is not represented as the hash of the recovered file. The PDF itself has not been regenerated, modified, or replaced.

## Status

The recovered .tex is included as the release-candidate source associated with the exact published PDF. This establishes artifact provenance through the available build log and byte comparison; it is not an independent reproducibility certification. The paper remains a preliminary working translation and has not completed independent mathematical peer review or independent translation review.
