+++
title = "Architecture"
description = "Multi-repository layout spanning OxCaml nuclear data, verified Rust kernels, CUDA solvers, Monte Carlo transport, and relativistic astrophysics."
+++

The ATOME ecosystem is partitioned into decoupled, independently verifiable repositories under [github.com/atome-project](https://github.com/atome-project). Physics-agnostic mathematical and Monte Carlo substrates stay isolated from domain engines, and all six software repositories are frozen at `v0.2.0`.

## Repositories

| Repository | Version & Stack | Role |
| :--- | :--- | :--- |
| [`atome-core`](https://github.com/atome-project/atome-core) | `v0.2.0` · 4 crates on crates.io | Verified numerical foundation: CSR/BSR, adjoints, geometry, TDMA, Brent, Anderson, UQ/Wilks. |
| [`atome-ndgen`](https://github.com/atome-project/atome-ndgen) | `v0.2.0` · OxCaml `5.4.0+ox` | Native ENDF-6 compiler (`RECONR`, `BROADR`, `PURR`, `GROUPR`, `ERRORR`, `THERMR`) emitting SHA-256 HDF5. |
| [`atome-mc`](https://github.com/atome-project/atome-mc) | `v0.2.0` · 3 crates, Rust/CUDA | Verified MC substrate: 96&nbsp;B/particle SoA bank, `SplitMix64`, Woodcock tracking, canonical reductions. |
| [`atome-nuclear`](https://github.com/atome-project/atome-nuclear) | `v0.2.0` · 15 crates, 13 on crates.io | Nuclear/fusion engine: SP3/P1, NEM, DGFEM-P1, MOC, CRAM-16, PCQM, subchannel TH, `atome-sdk`/`cli`/`cuda`. |
| [`atome-astro`](https://github.com/atome-project/atome-astro) | `v0.2.0` · 4 crates, Rust/CUDA | Schwarzschild/Kerr GRRT, cosmological lensing, LBVH/SPH/VolRT galaxies, and stellar transients. |
| [`atome-results`](https://github.com/atome-project/atome-results) | `v0.2.0` · 12 crates, 8 PDFs | Benchmarks, dual-oracle validation, scorecards (`PASS=26, FAIL=0`), and Typst reports. |
| [`atome-specs`](https://github.com/atome-project/atome-specs) | `v0.2.0` · Typst, 2 PDFs | Continuous physics (`ATOME-SPEC-01`) and numerics/API (`ATOME-SPEC-02`) specifications. |
| [`atome-proof-layering`](https://github.com/atome-project/atome-proof-layering) | Standalone · Rocq/Creusot/Kani/C++20 | Self-contained 3-layer formal verification demonstrator. |
| [`atome-ci-images`](https://github.com/atome-project/atome-ci-images) | Docker · GHCR containers | Version-pinned CI images (`rocq:9.3.1`, `creusot-why3:0.16`, `faial-drf:2026.12`, `kani`). |

## Data and Solver Flow

```text
ENDF-6 evaluations (JEFF-3.3 / ENDF/B-VIII.1 / JENDL-5)
  └─▶ atome-ndgen (OxCaml 5.4.0+ox) ──▶ SHA-256 HDF5 (Schema 3.0.0 / 3.0.0-ce)
                                            │
atome-core (kernel, mesh, uq, viz) ─────────┼──▶ atome-nuclear (15 crates, CUDA)
atome-mc   (kernel, adapter, cuda) ─────────┼──▶ atome-continuous-mc (CE MC, CUDA)
                                            └──▶ atome-astro (rt, galaxy, stars, CUDA)
                                                      │
                                                      ▼
                                            atome-results (12 crates, scorecards, 8 PDFs)
```

1. **Evaluated nuclear data (ENDF-6) → `atome-ndgen`:** Phantom-typed OxCaml modules enforce physical units (barn, cm<sup>−1</sup>, K, eV, s<sup>−1</sup>) and directed group indices, writing SHA-256-sealed Schema `3.0.0` (multigroup) and `3.0.0-ce` (continuous-energy + thermal scattering) HDF5 bundles.
2. **Core and domain solvers (`atome-nuclear`, `atome-mc`, `atome-astro`):** Verified kernel crates (`atome-kernel`, `atome-nuclear-kernel`, `atome-mc-kernel`, `atome-astro-kernel`) keep core discrete, indexing, and algebraic invariants pure and zero-dependency; outer crates handle I/O, meshes, HDF5 (`libhdf5` in `atome-io`), and domain physics.
3. **GPU execution (`atome-cuda`, `atome-mc-cuda`, `atome-astro`):** Zero `cuSPARSE`/`cuBLAS` dependencies. CUDA kernel sources are header-free C++20 `.cu` files, compiled with NVRTC (strict IEEE-754 rounding without FMA contraction in `atome-mc-cuda`) and guarded by fail-closed launch-descriptor checks verified against `.cu` source annotations.
4. **Reproducible monographs (`atome-results`):** Automated CSV scorecards and parity ledgers feed 8 Typst PDF reports with zero manual transcription of measured numbers.

## Reference Specifications

For full derivations and API contracts, see <a href="/docs/v0.2.0/atome-spec-01-physics.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-SPEC-01</code> (Physics)</a>, <a href="/docs/v0.2.0/atome-spec-02-numerics.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-SPEC-02</code> (Numerics &amp; API)</a>, and <a href="/docs/v0.2.0/atome-guide-01-handbook.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-GUIDE-01</code> (Handbook)</a>, or browse [Technical Docs](/docs/).
