# ATOME Project Website Plan (`atome-project.org`)

## 1. Goals
- Present the ATOME open-source scientific computing ecosystem clearly to reactor physicists, formal-methods researchers, and GPU engineers.
- Publish strictly live, verified benchmark and proof counts pulled from CI and Drive-archived logs (never placeholder or unverified claims).
- Keep the site fast, static, zero-JS-framework, accessible, and light/dark theme adaptive via **Zola `0.23.6`**.

## 2. Information Architecture (6 Sections)
1. **Home (`/`)** — Positioning, headline verified metrics (Superphénix GPU speed, NJOY-free parity, 5-layer proof stack, Interstellar GRRT A100/L4), ecosystem cards.
2. **Architecture (`/architecture/`)** — Multi-repository layout (`atome-core`, `atome-ndgen`, `atome-nuclear`, `atome-mc`, `atome-astro`, `atome-results`, `atome-proof-layering`, `atome-ci-images`), OxCaml → Rust → CUDA pipeline.
3. **Verification (`/verification/`)** — 5-layer proof stack diagram (Rocq/Flocq/Interval, Creusot/Why3, Kani CBMC, `ExprDag` opgraph, `CheckedLaunch` + Faial + `compute-sanitizer`), TCB boundaries, zero `#[trusted]` production policy.
4. **Benchmarks (`/benchmarks/`)** — Superphénix 919-SA 33G (`0.748 s` Blackwell, 93-replica BEPU), NJOY-free `atome-ndgen` parity (`+22.9 pcm` SPX, OpenMC CE+URR), C5G7 2D heterogeneous 7G, VERA P1–P5 & MIT BEAVRS, Interstellar Kerr black hole (A100 `3840x2160` 512 spp in `58.74 s`, 360-frame 1080p orbit at `73.9 Mrays/s`).
5. **Publications (`/publications/`)** — Three preprints (`a-gpu-native-fast-reactor-multiphysics-solver-with-formally-verified-numerical-kernels`, `a-multi-layer-formal-verification-strategy-for-gpu-native-reactor-multiphysics-and-certified-mixed-precision-kernels`, `atome-mc-an-event-based-blackwell-gpu-continuous-energy-monte-carlo-transport-engine-on-jeff-3-3-4-0`) + Superphénix monograph, BibTeX entries, provenance & Software Heritage / Zenodo roadmap.
6. **Get Started (`/get-started/`)** — `v0.2.0` quick-start commands across repos, toolchain matrix, MIT/CC-BY-4.0 licenses, contributing links.

## 3. Visual System
- **Aesthetic:** Technical-editorial scientific monograph (deep slate-navy `#0b1020` / `#f8fafc`, crisp indigo-cyan accent `#2563eb` / `#38bdf8`, amber warning accent `#d97706`, hairline borders).
- **Typography:** System geometric sans (`Inter`, `-apple-system`, sans-serif) for prose and display; monospace (`JetBrains Mono`, `ui-monospace`) for metrics, code, and tables.
- **Responsive:** CSS Grid with graceful single-column collapse below `768px`, no horizontal overflow, sticky translucent header with light/dark CSS `color-scheme` support.

## 4. Deployment
- GitHub Actions workflow (`.github/workflows/deploy.yml`) builds with Zola and deploys to GitHub Pages.
- Custom domain target: `atome-project.org` (configure `CNAME` once DNS is locked).
