+++
title = "Verification"
description = "Five-layer formal verification stack spanning OxCaml types, Rocq/Flocq proofs, Creusot/Why3, Kani CBMC, symbolic C++20 op-graphs, Faial DRF, and GPU sanitizers."
+++

No single verifier simultaneously covers dependent floating-point error analysis, Rust borrow semantics, multicore nuclear-data pipelines, and CUDA shared-memory kernels. ATOME separates obligations across five orthogonal layers.

## Five-Layer Verification Stack

| Layer | Mechanism | Scope & Guarantees |
| :--- | :--- | :--- |
| **Layer&nbsp;0** | **OxCaml `5.4.0+ox` types & modes** | Phantom physical dimensions, directed group indices, OxCaml `portable` mode for thread safety, zero-allocation hot kernels, and 130/130 OxCaml + property tests (`atome-ndgen`). |
| **Layer&nbsp;1** | **Rocq `9.3.1` + Flocq `4.2.2` + Interval** | Real/IEEE-754 arithmetic, rounding bounds, overflow guards, symplectic/Kerr/Woodcock invariants, and permutation-invariant reductions (0 Admitted, 0 custom axioms). |
| **Layer&nbsp;2** | **Creusot `0.16` / Why3** | Deductive verification of pure zero-dependency Rust kernel crates with deterministic Why3 replay and zero unchecked escapes in production crates. |
| **Layer&nbsp;3** | **Kani `0.68.0` & C++20 op-graph** | Bounded symbolic IEEE-754 model checking plus strict non-FMA symbolic expression-DAG equivalence and 100% mutation-kill checks against live `.cu` kernels. |
| **Layer&nbsp;4** | **Checked launches, Faial & sanitizers** | Launch-descriptor checks matched to `.cu` annotations, static CUDA data-race freedom (Faial), and live `compute-sanitizer` sweeps (234/234 kernels at 0&nbsp;B spills). |

## Per-Repository Proof Ledger (`v0.2.0`)

The four verified production repositories and `atome-ndgen` are listed separately from the standalone `atome-proof-layering` demonstrator so no proof count is double-counted.

| Repository | Rocq (L1) | Creusot (L2) | Kani (L3) | GPU & Runtime Checks |
| :--- | :--- | :--- | :--- | :--- |
| **`atome-core`** | 9 mod · 201&nbsp;Qed. | 274 + 35 isol. | 21 | 0 `unsafe` workspace-wide |
| **`atome-nuclear`** | 14 mod · 106&nbsp;Qed. | 140 + 24 isol. | 55 | 112/112 checked launches, 80 Faial, 6/6 `.cu` (14/14 negative tests) |
| **`atome-mc`** | 7 mod · 156&nbsp;Qed. | 185 (0 unchecked) | 19 | 2/2 `.cu` Faial, 407 op-graph checks, 8/8 mutation-kill |
| **`atome-astro`** | 8 mod · 88&nbsp;Qed. | 22 (0 unchecked) | 26 | 10/10 `.cu` Faial, 9/9 0-ULP, 22/22 mutation-kill |
| **`atome-ndgen`** | — (OxCaml only) | — | — | 130/130 OxCaml + property tests |
| *`atome-proof-layering`* | 9 mod · 214&nbsp;Qed. | 68 (34 + 34) | 7 | 7/7 op-graph mutation-kill (demonstrator) |

**Exact audited breakdowns:**
- **Layer 1 audited headline theorems:** `atome-core` 60/60, `atome-nuclear` 73/73, `atome-mc` 84/84, `atome-astro` 60/60, `atome-proof-layering` 60/60 (all 0 Admitted, 0 custom axioms). Rocq was removed from `atome-ndgen`.
- **Layer 2 isolated crates:** `atome-core` includes 35 Creusot files in isolated `simd_lane`; `atome-nuclear` includes 24 in isolated `host_audit`.
- **Layer 3 Kani per-crate counts:** `atome-core` (18 kernel + 3 `simd_lane`), `atome-nuclear` (37 kernel + 2 data + 13 continuous-mc + 3 `host_audit`), `atome-mc` (11 kernel + 3 adapter + 5 cuda), `atome-astro` (6 kernel + 5 rt + 8 galaxy + 7 stars).
- **Production totals (4 verified repos, excluding demonstrator and isolated `simd_lane`/`host_audit`):** 38 Rocq modules (551 Qed., 0 Admitted), 621 production Creusot proof files (0 unchecked escapes), and 121 Kani harnesses (including isolated `simd_lane`/`host_audit` checks).

## Trusted Computing Base & Explicit Non-Goals

- **Bridge semantics:** Connections between Layer 1, Layer 2, and Layer 3 are CI-checked traceability bijections (`doc/BRIDGE-MAP.md`) plus symbolic DAG/branch-trace parity — **not** a mechanized compiler-correctness proof down to GPU PTX.
- **Residual TCB:** Rocq kernel and allowlisted standard-library classical-reals / `coq-interval` primitives (0 custom axioms); `rustc`/LLVM, `creusot-std`, Why3, Alt-Ergo/Z3/CVC5; CBMC unwind bounds; CUDA driver, NVRTC/PTXAS, and GPU silicon.
- **Isolated `unsafe` FFI:** Confined strictly to `atome-io/src/hdf5.rs` (`libhdf5`) and CUDA bindings (`atome-cuda` / `atome-mc-cuda`). `atome-core`, `atome-kernel`, `atome-nuclear-kernel`, `atome-mc-kernel`, and `atome-astro` forbid `unsafe` code at the crate root.
- **Faial coverage note:** In `atome-astro`, 55/68 kernels pass strict zero-alarm Faial checks and the remaining 13/68 data-dependent indirect-index/bijection kernels pass Faial true-race analysis with zero confirmed data races.
- **Out of scope:** Continuous full-core PDE/ODE discretization convergence and regulatory qualification (ASME NQA-1 / ISO 19443).

**Go deeper:** See <a href="/docs/v0.2.0/atome-spec-02-numerics.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-SPEC-02</code></a> (Chapter 7 formal verification census) and <a href="/docs/v0.2.0/atome-study-mc.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-STUDY-MC</code></a> (MC 0-ULP parity &amp; L4 GPU silicon cert), or browse [Technical Docs](/docs/).
