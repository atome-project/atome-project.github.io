+++
title = "Benchmarks"
description = "Verified v0.2.0 GPU, CPU, nuclear data parity, OpenMC continuous-energy, thermal lattice, and relativistic ray tracing benchmarks."
+++

All figures below come directly from locked `v0.2.0` scorecards (`atome-results`: `PASS=26, FAIL=0`) and archived CPU/GPU campaign CSVs.

## 1. Superphénix 919-SA 33G Core & Live JEFF-3.3

| Benchmark | Hardware | Result |
| :--- | :--- | :--- |
| Full-core 33G SP3 (live JEFF-3.3) | Blackwell `sm_120` (G4) | **0.748&nbsp;s** (0.759&nbsp;s synthetic) |
| `gpu-kernels-bench` 33G SP3 | Blackwell `sm_120` (G4) | **0.799&nbsp;s** (1,180.3&nbsp;GB/s) |
| CPU–GPU `k_eff` parity (`cuda-verify-oracle`) | G4 vs. CPU oracle | **2.40e-14** (adjoint 9.79e-9&nbsp;pcm) |
| 93-replica live JEFF-3.3 BEPU (single-lane) | Blackwell `sm_120` (G4) | **410.4&nbsp;s** |
| 93-replica batched Tier 2b BEPU, Regime A | G4 (extreme preset) | **72.96&nbsp;GiB / 299.8&nbsp;s** (3.22&nbsp;s/rep) |
| 93-replica batched Tier 2b BEPU, Regime B | G4 (extreme preset) | **61.96&nbsp;GiB / 117.2&nbsp;s** (1.26&nbsp;s/rep) |
| 93-replica batched Tier 2b BEPU (VRAM check) | A100-SXM4-80GB | **61.34–72.15&nbsp;GiB** live |
| 5-seed live JEFF-3.3 UQ (5×93 = 465 reps) | Blackwell `sm_120` (G4) | Pooled σ(k<sub>hot</sub>) = 856.2&nbsp;pcm |
| Voronoi pin-cutout UQ (Cluster B solidus) | Blackwell `sm_120` (G4) | 6/93 → 2/93 (ΔT = -46.3 ± 1.8&nbsp;K) |
| Native `--no-njoy` vs. NJOY2016 (3D 919-SA) | CPU / A100 / G4 | **+22.9&nbsp;pcm** (6.6× faster build) |
| Ozaki INT8 `atg_s6_tc` | Blackwell `sm_120` (G4) | **1.62×** (1,193.3&nbsp;GF/s, err = 1.30e-13) |
| NVRTC `--fmad=false` `spx33g_sp3` delta | G4 / A100 | **+4.1% / -0.1%** |
| `compute-sanitizer` 4-tool sweep | G4 / A100 | **16/16 CLEAN** |

## 2. OpenMC 0.15.3 CE (3.02B Histories) & Thermal Lattice Validation

| Benchmark | Reference | Result |
| :--- | :--- | :--- |
| SPX CMP, 3D DGFEM-P1 S<sub>N</sub> S<sub>4</sub>P<sub>3</sub> (Tri(2)×40L) | OpenMC 1.037984 ± 2.6&nbsp;pcm | **-0.17&nbsp;pcm** (0.43% C<sub>3</sub> MOX RMS, PASS) |
| SPX Nominal (Tri(2) NEM) & CMP effects | OpenMC 0.15.3 CE | -17.4&nbsp;pcm; 21-SCP -1.09%, Na +1.52%, KD +0.33% |
| OpenMC CE+URR Jezebel (PU-MET-FAST-001) | `atome-ndgen` `3.0.0-ce` | **+0.5 ± 52.6&nbsp;pcm** |
| OpenMC CE+URR Godiva (HEU-MET-FAST-001) | `atome-ndgen` `3.0.0-ce` | **+71.0 ± 58.5&nbsp;pcm** |
| OECD/NEA C5G7 2D (7G MOX, 2D MOC) | MCNP 1.18655 ± 0.00006 | **1.186427** (-12.30&nbsp;pcm, 36,456 FSRs) |
| MIT BEAVRS HZP Cycle 1 (193-FA PWR) | Measured ARO 975.0&nbsp;ppm | **978.41&nbsp;ppm** |
| Thermal depletion (8-ring Gd<sub>2</sub>O<sub>3</sub> + branch table) | Off-grid PCHIP | atom err = 5.43e-16, interp = 14.539&nbsp;pcm |
| SPX heterogeneous SPH equivalence (`cmp_het` / `cmp_het_ari`) | 25 fixed-point iters | +0.0000&nbsp;pcm (+591.2&nbsp;pcm → 3.21e-6 err) |

## 3a. Apple M2 CPU Pass 3 PMU Microbenchmarks

All 15/15 Apple M2 hardware PMU thresholds pass (`xctrace`).

| Layer | Headline Kernel | Pass 3 Result | Architectural State |
| :--- | :--- | :--- | :--- |
| **`atome-core`** | `tdma_solve_batch4` | 3.13&nbsp;µs (4 sys) | 5.093 IPC, 66.7% Useful, 3.1×/sys |
| **`atome-ndgen`** | `broadr_point_sigma1_64` | 101.7&nbsp;µs (50.35×) | 5.778 IPC, 69.1% Useful (Pu-241) |
| **`atome-mc`** | `bank_compact_into` (256k) | 285.0&nbsp;M/s | dTLB 0.379&nbsp;MPKI, 0.17&nbsp;MPMI flushes, 0.9% disc. |
| **`atome-nuclear`** | `continuous_mc_godiva` (8T) | 10.14M&nbsp;p/s | 3.72× 8T scaling, 1T: 3.405 IPC |
| **`atome-astro`** | `kerr_grrt` / `karras` / `lbvh` | 342.1 / 0.38 / 2.89&nbsp;ms | 2.08× (0-ULP) / 4.44× / 2.36× |

## 3b. NVIDIA L4 (`sm_89`) Pass 2 GPU Microbenchmarks

All 234/234 kernel entry points across 22 `.cu` files compile with 0&nbsp;B register spill stores/loads (48/48 NCU kernels with 0 live spills).

| Kernel / Metric | L4 Pass 2 Result | Scope / Baseline |
| :--- | :--- | :--- |
| `atg` `dense_128x128` (`s4_tc`) | **6.22×** | vs. FP64 on L4 |
| `tde_stream` | **45.73×** | vs. Pass 1 GPU |
| `kerr_grmhd_mad` | **4.5×** | vs. M2 CPU Pass 3 |
| `spx-cmp-het` MC (1M&nbsp;hist.) | **2.51M&nbsp;p/s** | 0-ULP parity vs. CPU |
| `ptxas` spill audit (22 `.cu` files) | **234/234 at 0&nbsp;B** | 48/48 NCU live spills = 0 |

## 4. Relativistic Astrophysics (`atome-astro`, A100-SXM4-40GB `sm_80`)

| Mode | Resolution & SPP | Elapsed | Throughput / Parity |
| :--- | :--- | :--- | :--- |
| Kerr CPU–GPU parity triptych | 512×384, 8&nbsp;spp | — | max abs diff = 4.408e-14 (0-ULP op-graph) |
| 4K hero still (bloom) | 3840×2160, 512&nbsp;spp | **58.74&nbsp;s** | **72.30&nbsp;Mrays/s** |
| 360-frame cinematic orbit | 1920×1080, 256&nbsp;spp, 24&nbsp;fps | ~43&nbsp;min | **73.6–74.3&nbsp;Mrays/s** (~7.18&nbsp;s/frame) |
| True IMAX 18K renders | 18K full-frame (58B rays) | — | A100 archived; LBVH/SPH/TDE verified |

**Go deeper:** See <a href="/docs/v0.2.0/atome-bench-01-benchmarks.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-BENCH-01</code></a> (full cross-hardware benchmark report) and <a href="/docs/v0.2.0/atome-study-mc.pdf" target="_blank" rel="noopener noreferrer"><code>ATOME-STUDY-MC</code></a> (MC CPU/GPU scaling &amp; `ptxas` audit), or browse [Technical Docs](/docs/).
