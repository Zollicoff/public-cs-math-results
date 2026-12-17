# Computer science and mathematics results

Lean proofs, verification code, and supporting materials for papers in computer science and mathematics. Each entry links a specific arXiv version to the files that accompany it.

## Paper index

No results have been published here yet. The first entry will include the paper title, authors, arXiv link, and a link to the corresponding files.

## Repository map

Each paper has a stable directory under `papers/`. Within it, `v1/`, `v2/`, and later directories follow the version numbers on arXiv.

| Path within a paper version | Contents |
| --- | --- |
| `README.md` | Citation, scope of the result, prerequisites, and verification instructions |
| `lean/` | Lean project with pinned toolchain and dependencies, when applicable |
| `code/` | Supporting programs and instructions for reproducing calculations |
| `evidence/` | Shareable certificates, measurements, or other inputs needed for the checks |
| `SHA256SUMS` | Checksums for the files in that version |

Only applicable components are included. Start with the paper's README to see which claims are formally verified, which depend on stated assumptions, and which checks use saved evidence.

## Citation and reuse

Cite the linked paper and identify the exact artifact version using its release tag or commit. Consult the terms in each paper directory before reusing code, proofs, or data. The paper and its supporting materials may have different licenses.
