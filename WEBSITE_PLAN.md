# ATOME Project Website Plan (`atome-project.org`)

## 1. Goals
- Present the frozen `v0.2.0` ATOME open-source scientific computing ecosystem clearly to reactor physicists, formal-methods researchers, and GPU engineers.
- Publish strictly live, verified benchmark and proof counts pulled from `v0.2.0` tags, CI, and archived scorecards (no placeholder or unverified claims).
- Keep the site ultra-fast, static, zero-JS, accessible, and strictly light-mode via **Zola `0.23.6`**.

## 2. Information Architecture (8 Sections)
1. **Home (`/`)** — Positioning, **Publications** section first (`ATOME-REPORT-01` via Zenodo concept DOI `10.5281/zenodo.25893612`), verified `v0.2.0` highlights table, ecosystem repository index.
2. **Architecture (`/architecture/`)** — Multi-repository layout (`atome-core`, `atome-ndgen`, `atome-mc`, `atome-nuclear`, `atome-astro`, `atome-results`, `atome-proof-layering`, `atome-ci-images`), ASCII data flow, OxCaml → Rust → CUDA pipeline.
3. **Verification (`/verification/`)** — 5-layer proof stack table, per-repository proof ledger (separating the 4 verified production repos + `atome-ndgen` from `atome-proof-layering`), TCB boundaries and explicit non-goals.
4. **Benchmarks (`/benchmarks/`)** — Superphénix 919-SA 33G (`0.748 s` Blackwell `sm_120`, 93-replica BEPU), OpenMC `0.15.3` CE (`3.02B` histories, `DGFEM-P1` `-0.17 pcm`), C5G7 2D, BEAVRS, Apple M2 CPU Pass 3 PMU & NVIDIA L4 Pass 2 microbenchmarks, and A100 Kerr GRRT (`58.74 s` 4K).
5. **Technical Docs (`/docs/`)** — Inline browser links to the `5` selected `v0.2.0` PDFs hosted in `static/docs/v0.2.0/` (`ATOME-SPEC-01`, `ATOME-SPEC-02`, `ATOME-GUIDE-01`, `ATOME-BENCH-01`, and `ATOME-STUDY-MC`).
6. **Publications (`/publications/`)** — Lists `ATOME-REPORT-01` (Superphénix multiphysics verification & simulation monograph) via its Zenodo concept DOI (`10.5281/zenodo.25893612`, always resolving to the latest version), with scope and reproduction links, plus a placeholder for future preprints and journal articles.
7. **How to Cite (`/cite/`)** — BibTeX & Typst Hayagriva citation metadata for the `v0.2.0` software ecosystem (`atome-project2026`) and `ATOME-REPORT-01` (`gosso_atome_report_01`, concept DOI `10.5281/zenodo.25893612`), GitHub org link, and crates.io team link.
8. **Get Started (`/get-started/`)** — All `17` published `0.2.0` crates on crates.io (`github:atome-project:atome-project`), pinned `v0.2.0` sibling clone commands, local verification suites, toolchain matrix, MIT/CC-BY-4.0 licenses.

## 3. Visual System (Almost Web 1.0, Light Default)
- **Aesthetic:** Plain academic hypertext monograph on pure light mode (`#ffffff` background, `#111111` ink, `#0033cc` underlined links, `#f6f6f4` code/table header surface, `#cccccc` hairline rules). Zero gradients, zero drop shadows, zero dark-mode override, zero JavaScript.
- **Branding:** Authentic paper-template engraved SVGs (`static/img/logo_atome_horizontal.svg` in header, `static/img/logo_atome_icon.svg` as favicon).
- **Typography:** **Atkinson Hyperlegible** (Google Fonts) for body prose; **JuliaMono** (jsDelivr WOFF2) for code and tabular numbers.
- **Syntax Highlighting:** Zola `0.23.6` Giallo with `theme = "github-light"` (`style = "inline"`).
- **Layout:** Centered `860px` single-column layout; horizontal table scrolling enabled below `720px`.

## 4. Deployment
- GitHub Actions workflow (`.github/workflows/deploy.yml`) downloads pinned **Zola `0.23.6`**, runs `zola check && zola build`, and deploys `public/` to GitHub Pages.
- Custom domain: **`atome-project.org`** (`static/CNAME`). Enable GitHub Pages (`Source: GitHub Actions`), set the custom domain, configure apex `A` records + HTTPS in repository settings.
- Contact email: **`contact@atome-project.org`** (footer, `/cite/`, and `/get-started/`).
