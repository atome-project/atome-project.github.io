+++
title = "Publications"
description = "Preprints, technical monographs, and BibTeX entries for the ATOME Project."
+++

## Preprints & Monographs

1. **ATOME: Formally Verified, GPU-Native Multiphysics for Fast Reactors (`atome_paper`)** — Covers the OxCaml nuclear data pipeline, 3D Hex-Z/XYZ/RZ `SP3`/NEM solvers, `1:64`-FP64 Blackwell `sm_120` performance, and 93-replica live JEFF-3.3 coupled BEPU on Superphénix.
2. **Layered Formal Verification of a Multi-Physics Nuclear Solver (`atome_verification_paper`)** — Details the 5-layer proof architecture (OxCaml, Rocq/Flocq/Interval, Creusot/Why3, Kani CBMC, symbolic C++20 `ExprDag`, `CheckedLaunch`, and live GPU sanitization) with explicit TCB boundaries.
3. **ATOME-MC: GPU-Native Continuous-Energy Monte Carlo Transport (`atome_mc_paper`)** — Presents the zero-spill `sm_120` CUDA architecture (`96 B/particle` SoA, deterministic reduction), ICSBEP/Superphénix/fusion validation protocol, and `Schema 3.0.0-ce` ingestion.
4. **Superphénix Multiphysics Simulation Monograph (`ATOME-REPORT-01`)** — Complete 9-chapter reproducible results report generated directly from CSV scorecards via Typst.

## BibTeX

```bibtex
@misc{gosso2026atome,
  author       = {Gosso, Ugo},
  title        = {ATOME: Formally Verified, GPU-Native Multiphysics for Fast Reactors},
  year         = {2026},
  howpublished = {\url{https://github.com/atome-project}},
  note         = {v0.2.0}
}
```
