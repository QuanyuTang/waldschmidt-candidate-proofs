# Waldschmidt Candidate Proofs

**Status: AI-assisted candidate proofs — private research archive.**

This repository preserves three research manuscripts addressing problems in Waldschmidt's survey of open Diophantine problems. The initial drafts were generated with AI assistance and, as reported by the authors, have passed multiple rounds of adversarial AI checking and subsequent revision. They are archived as candidate proofs for further mathematical scrutiny, not as independently verified results. Successful AI checks and LaTeX compilation do not establish mathematical correctness.

## Archived manuscripts

Snapshot: 2026-12-13 (v3 drafts).

| Manuscript | LaTeX source | Compiled PDF |
| --- | --- | --- |
| Modular values, logarithms, and Bertrand's conjectures | [3.25_v3.tex](3.25_v3.tex) | [3.25_v3.pdf](3.25_v3.pdf) |
| Uniform polynomial bounds for Hilbert irreducibility under GRH | [3.26_v3.tex](3.26_v3.tex) | [3.26_v3.pdf](3.26_v3.pdf) |
| A conditional proof of Waldschmidt's quantitative density conjecture for abelian varieties | [4.19_v3.tex](4.19_v3.tex) | [4.19_v3.pdf](4.19_v3.pdf) |

The original LaTeX contents are preserved without modification. The upload suffix `(1)` has been removed from the filenames of the second and third manuscripts. Any hypotheses and conditional aspects of the proposed results remain as stated in the respective manuscripts.

## Compilation

All three manuscripts were successfully compiled with `latexmk` and `pdfLaTeX`. To rebuild the PDFs in a TeX Live environment with the required packages installed, run:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error 3.25_v3.tex
latexmk -pdf -interaction=nonstopmode -halt-on-error 3.26_v3.tex
latexmk -pdf -interaction=nonstopmode -halt-on-error 4.19_v3.tex
```

The archived PDFs are the outputs of this snapshot's compilation. Recompilation in a different environment or at a different time may produce different PDF bytes.

## Integrity and versioning

[`SHA256SUMS.txt`](SHA256SUMS.txt) records SHA-256 checksums of the archived files, excluding the checksum manifest itself. Verify them from the repository root with:

```sh
sha256sum -c SHA256SUMS.txt
```

These checksums identify the exact file contents of this snapshot; they do not certify the validity of any proof. The `.gitattributes` file disables Git line-ending normalization for the archived text files to help preserve their byte-level integrity during Git operations.

This repository is intended for private research archiving and version tracking. Future revisions should be recorded in new commits and tagged snapshots.
