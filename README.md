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

Cite the linked paper and identify the exact artifact version using its release tag or commit. Each paper's README lists the rights holders and any exceptions to these terms.

- **Software and formal proofs.** The [MIT License](LICENSE) covers original Lean formalizations, research code, verification scripts, and accompanying software documentation unless a file or paper directory specifies different terms. Include the copyright and permission notices in copies or substantial portions of the software.
- **Papers, figures, and research results.** We use [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) for original material identified as CC BY 4.0 in each release. Give appropriate credit, link the license, and indicate any changes. The MIT license does not cover these materials.
- **Third-party material.** Datasets, dependencies, and other third-party works retain their own terms. Follow the original provider's license and any notices included with the release.
