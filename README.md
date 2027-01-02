# TFFrohmanianTether

[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-pending%20Depositor-lightgrey)](paper/TFFrohmanianTether-paper.pdf)

[![Kernel certificate](https://github.com/BenFrohman/TFFrohmanianTether/actions/workflows/kernel-certificate.yml/badge.svg?branch=main)](https://github.com/BenFrohman/TFFrohmanianTether/actions/workflows/kernel-certificate.yml) [![Lean header](https://github.com/BenFrohman/TFFrohmanianTether/actions/workflows/lean-header.yml/badge.svg?branch=main)](https://github.com/BenFrohman/TFFrohmanianTether/actions/workflows/lean-header.yml) [![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE) [![ORCID](https://img.shields.io/badge/ORCID-0009--0006--7068--3718-brightgreen.svg)](https://orcid.org/0009-0006-7068-3718)

Lean 4 check of one claim about the Frohmanian Symplectic Tether (TF): **the displayed TF 2-form is not antisymmetric.**

## What is proved

The papers (May 2026 drafts, quoted with their sha256 in [`TFFrohmanianTether/Semantics.lean`](TFFrohmanianTether/Semantics.lean)) describe TF as a "bilinear antisymmetric correction" with associated 2-form
$TF(\delta u, \delta v) = \int \omega \cdot (\delta u \times \delta v)\, d\lambda - \kappa \int |\omega|^2 (\delta u \cdot \delta v)\, d\lambda$.

The Truth Gate lock transcribes that claim pointwise as `paper_claim`:
for every real $\kappa$ and all $\omega, \delta u, \delta v \in \mathbb{R}^3$, $TF(\delta u,\delta v) = -TF(\delta v,\delta u)$.

Lean proves it is **false** (`paper_claim_refuted : ¬ paper_claim`, from the explicit witness in `TF_not_antisymmetric`), and `intended_correspondence : formal_claim ↔ paper_claim` with `formal_claim := False`. This is a refutation of the stated property, not a regularity result.

Other modules: `Basic.lean` (dot/cross product algebra, `TF_split`, `TF_not_symmetric`), `Direction.lean` (direction lemmas such as `antiparallel_direction_gap`, `projected_TF_adds_nothing_along_H`), `AxiomAudit.lean`.

No Zenodo record cites this repository directly yet.

## How to reproduce

One command, from a clone (needs [elan](https://github.com/leanprover/elan); it installs `leanprover/lean4:v4.30.0-rc1` from `lean-toolchain`):

```bash
lake exe cache get && lake build
```

The dependency lock file is `lake-manifest.json`. The **Lake manifest** CI workflow regenerates it with `lake update` whenever the lakefile or toolchain changes.

## What CI checks

- **Kernel certificate** (`.github/workflows/kernel-certificate.yml`): installs the pinned toolchain with elan, records the toolchain and the sha256 of `lake-manifest.json`, runs `lake build`, scans every tracked `.lean` file and the full build log for `sorry`/`admit`/`native_decide`/`axiom` (no skip lists), runs `#print axioms` (`collectAxioms`) on every theorem, and replays every module through Lean's external kernel checker. The raw logs are uploaded as the `kernel-certificate` artifact of each run. Only that official CI artifact counts as a certificate.
- **Lean header** (`.github/workflows/lean-header.yml`): every Lean file starts with the copyright block (`scripts/lean_header.py --check .`).
- **Lake manifest** (`.github/workflows/lake-manifest.yml`): regenerates the lock file with `lake update` when the lakefile or toolchain changes.

Accepted axioms: `propext`, `Classical.choice`, `Quot.sound` only.

## License and citation

Lean code: Apache License 2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)). Papers: CC BY 4.0.

Copyright (c) 2026 Benjamin Stanley Frohman ([ORCID 0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718)), Independent Researcher, Texas, United States.

## Paper and Certificate

- **Full Paper (LaTeX + Lean 4):** [paper/TFFrohmanianTether-paper.pdf](paper/TFFrohmanianTether-paper.pdf)
- **Pure Lean 4 Source & CI Certificate:** [paper/TFFrohmanianTether-lean-certificate.pdf](paper/TFFrohmanianTether-lean-certificate.pdf)
- **Signed Manifest:** [paper/SHA256SUMS](paper/SHA256SUMS) and [paper/SHA256SUMS.sig](paper/SHA256SUMS.sig)
- **Zenodo Paper DOI:** Pending Zenodo Depositor publication.
- **License:** Paper CC BY 4.0 (© 2027 Benjamin Stanley Frohman); code Apache-2.0. Grok AI helped with scaffolding, not as a co-author.
