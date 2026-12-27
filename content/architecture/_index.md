+++
title = "Architecture"
description = "Multi-repository layout spanning OxCaml nuclear data, verified Rust kernels, CUDA solvers, Monte Carlo transport, and GRRT rendering."
+++

The ATOME ecosystem is organized into decoupled, independently verifiable repositories under [`github.com/atome-project`](https://github.com/atome-project), each pinned to reproducible toolchains and strict style/audit walls.

| Repository | Language / Stack | Role |
| :--- | :--- | :--- |
| **`atome-core`** | Rust, Rocq, Creusot, Kani | Physics-agnostic verified foundation (`atome-kernel`, `atome-mesh`, `atome-uq`, `atome-viz`) |
| **`atome-ndgen`** | OxCaml `5.4.0+ox`, Rocq | Native ENDF-6 compiler (`RECONR`, `BROADR`, `PURR`, `GROUPR`, `ERRORR`, `THERMR`) emitting Schema 3.0.0 HDF5 |
| **`atome-nuclear`** | Rust, CUDA, Rocq, Creusot | 14-crate reactor physics engine (`SP3`/`P1`, NEM, DGFEM, 2D/1D MOC, CRAM-16, PCQM, subchannel TH, `atome-continuous-mc`) |
| **`atome-mc`** | Rust, CUDA, Rocq, Creusot | Verified GPU-native Monte Carlo transport kernel & runtime (`96 B/particle` SoA) |
| **`atome-astro`** | Rust, CUDA | Relativistic Kerr/Schwarzschild black-hole GRRT Woodcock renderer |
| **`atome-results`** | Rust, Typst | Reproducible benchmark suites (Superphénix, C5G7 2D, VERA P1–P5, BEAVRS, Phénix, ASTRID, EBR-II, MSRE) |
| **`atome-proof-layering`** | Rocq, Creusot, Kani, C++20 | Standalone 3-layer formal verification demonstrator |
| **`atome-ci-images`** | Docker, GHCR | Reproducible CI images (`creusot-why3:0.16`, `faial-drf:2026.12`) |

## End-to-End Data & Solver Flow

1. **Evaluated nuclear data (`ENDF-6`) → `atome-ndgen`:** Phantom-typed OxCaml modules enforce dimensional safety (`barn`, `cm_inv`, `kelvin`, `ev`, `s_inv`) and directed group indices, writing SHA-256-sealed Schema `3.0.0` (MG) and `3.0.0-ce` (CE + `MF=7`) HDF5 bundles.
2. **Core & lattice solvers (`atome-nuclear`):** Verified `atome-nuclear-kernel` contracts back Carlvik/Tone resonance self-shielding, 2D/1D MOC with mixed boundary conditions, 3D Hex-Z/XYZ/RZ `SP3` & `NEM`, `180`-nuclide CRAM-16 depletion, and wire-wrapped subchannel thermal-hydraulics.
3. **GPU execution (`atome-cuda` / `atome-mc-cuda`):** Zero external `cuSPARSE`/`cuBLAS` dependencies. Every kernel launch passes through `CheckedLaunch` descriptors verified against `.cu` source annotations.
4. **Reproducible monographs (`atome-results` & `atome-articles`):** Automated CSV scorecards feed Typst manuscripts with zero manual number transcription.
