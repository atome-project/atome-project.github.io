+++
title = "Benchmarks"
description = "Verified GPU, CPU, nuclear data parity, thermal lattice, and relativistic ray tracing benchmarks."
+++

All figures on this page are drawn directly from archived CI and GPU campaign logs.

## Superphénix 919-SA 33-Group Core & Live JEFF-3.3

| Benchmark | Hardware | Result |
| :--- | :--- | :--- |
| Full-core 33G `SP3` (live JEFF-3.3) | Blackwell `sm_120` (G4) | **`0.748 s`** (`0.759 s` synthetic) |
| CPU–GPU `k_eff` parity | G4 vs. CPU oracle | **`4.00e-15`** |
| Discrete adjoint mismatch | 919-SA 33G | **`2.89e-9 pcm`** |
| 93-replica live JEFF-3.3 BEPU (single-lane) | Blackwell `sm_120` | **`410.4 s`** (`σ(k) = 826 pcm`) |
| 93-replica Tier 2b BEPU (batched, `237k` sc) | Blackwell / A100-80GB | **`72.72 GiB` / `320.0 s`** |
| Native `--no-njoy` vs. NJOY2016 parity | 3D 919-SA 33G | **`+22.9 pcm`** (`6.6×` faster build) |
| NVRTC `--fmad=false` `spx33g_sp3` delta | G4 / A100 | **`+4.1%` / `-0.1%`** |
| `compute-sanitizer` 4-tool sweep | G4 / A100 | **`16/16` CLEAN** |

## OpenMC Continuous-Energy & Thermal Lattice Validation

| Benchmark | Reference | Result |
| :--- | :--- | :--- |
| OpenMC CE+URR `Jezebel` (`PU-MET-FAST-001`) | `atome-ndgen` Schema 3.0.0-ce | **`+0.5 ± 52.6 pcm`** |
| OpenMC CE+URR `Godiva` (`HEU-MET-FAST-001`) | `atome-ndgen` Schema 3.0.0-ce | **`+71.0 ± 58.5 pcm`** |
| `atome-ndgen` `MF=7` `H_in_H2O` + Tone/Carlvik | `test_subgroup` / `test_thermr_heatr` | **`< 1e-12`** reciprocity & conservation |
| OECD/NEA C5G7 2D (heterogeneous 7G MOX, 2D MOC) | MCNP `1.18655 ± 0.00006` | **`1.186427`** (**`-12.30 pcm`**, `36,456` FSRs, `32,796` rays, `149` iters, `asm=[1.7340, 0.8835, 0.8835, 0.4990]`; `--fast`: `-141.94 pcm` in `96.3 s`) |
| MIT BEAVRS HZP Cycle 1 (193-FA PWR) | Quarter-core 256 cells | **`978.41 ppm`** (measured ARO `975.0 ppm`, `-12.0 pcm/ppm`) |
| Thermal lattice depletion (8-ring `Gd2O3` + `BranchTable`) | Off-grid PCHIP (`UO2`/`MOX`/`Gd`) | **`atom_err = 5.43e-16`**, **`interp_err = 14.539 pcm`** (`gate=true`) |
| Superphénix `cmp_het`/`cmp_het_ari` SPH equivalence | 25 fixed-point iterations | **`err = +0.0000 pcm`** (`worth = -5179.58 pcm`) |

## Interstellar Kerr Black-Hole GRRT (`atome-astro`)

Live run archived from **NVIDIA A100-SXM4-40GB (`sm_80`)**:

| Mode | Resolution & SPP | Elapsed | Throughput |
| :--- | :--- | :--- | :--- |
| CPU–GPU parity triptych | `512 × 384`, `8 spp` | — | `max_abs_diff = 4.408e-14` |
| Convergence sweep | `640 × 360`, `1..256 spp` | — | `28053.97 → 28001.58` |
| 4K Hero still (bloom) | `3840 × 2160`, `512 spp` | **`58.74 s`** | **`72.30 Mrays/s`** |
| 360-frame cinematic orbit | `1920 × 1080`, `256 spp`, `24 fps` | ~43 min | **`73.6–74.3 Mrays/s`** (`~7.18 s/frame`) |
