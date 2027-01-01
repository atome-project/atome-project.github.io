+++
title = "Get Started"
description = "Install ATOME v0.2.0 crates from crates.io, clone tagged sibling repositories, and run local verification suites."
+++

## 1. Install Rust Crates (`v0.2.0` on crates.io)

All 17 publishable Rust crates from `atome-core` and `atome-nuclear` are live at `0.2.0` on [crates.io](https://crates.io/teams/github:atome-project:atome-project):

```sh
# Verified physics-agnostic numerical foundation
cargo add atome-kernel@0.2.0

# Public reactor physics facade (select family features as needed)
cargo add atome-sdk@0.2.0 --features sfr
cargo add atome-sdk@0.2.0 --features pwr,htgr,msr,cuda
```

| Repository | Crates | Published `0.2.0` Crates |
| :--- | :--- | :--- |
| **`atome-core`** | 4 | [`atome-kernel`](https://crates.io/crates/atome-kernel), [`atome-mesh`](https://crates.io/crates/atome-mesh), [`atome-uq`](https://crates.io/crates/atome-uq), [`atome-viz`](https://crates.io/crates/atome-viz) |
| **`atome-nuclear`** | 13 | [`atome-nuclear-kernel`](https://crates.io/crates/atome-nuclear-kernel), [`atome-data`](https://crates.io/crates/atome-data), [`atome-io`](https://crates.io/crates/atome-io), [`atome-neutronics`](https://crates.io/crates/atome-neutronics), [`atome-th`](https://crates.io/crates/atome-th), [`atome-depletion`](https://crates.io/crates/atome-depletion), [`atome-cuda`](https://crates.io/crates/atome-cuda), [`atome-sfr`](https://crates.io/crates/atome-sfr), [`atome-pwr`](https://crates.io/crates/atome-pwr), [`atome-htgr`](https://crates.io/crates/atome-htgr), [`atome-msr`](https://crates.io/crates/atome-msr), [`atome-sdk`](https://crates.io/crates/atome-sdk), [`atome-cli`](https://crates.io/crates/atome-cli) |

*(Note: `atome-mc-kernel` remains frozen at `0.1.0`; `atome-continuous-mc`, `atome-reactor-rt`, `atome-mc`, `atome-astro`, and `atome-results` are git-only workspaces; `atome-ndgen` is OxCaml.)*

## 2. Clone `v0.2.0` Source Workspaces

All repositories expect to live as siblings under one workspace directory:

```sh
mkdir -p atome-project && cd atome-project
for repo in atome-core atome-ndgen atome-mc atome-astro atome-nuclear atome-results; do
  git clone --branch v0.2.0 --depth 1 "https://github.com/atome-project/${repo}.git"
done
```

## 3. Run Local Verification

```sh
# Verified foundation (9 Rocq modules, 274+35 Creusot, 21 Kani, 176 tests)
(cd atome-core && make check-all)

# Native OxCaml nuclear data compiler (130 OxCaml + QCheck tests)
(cd atome-ndgen && dune runtest)

# Physics-agnostic MC substrate (7 Rocq modules, 185 Creusot, 19 Kani)
(cd atome-mc && make check-all)

# Astrophysics & GRRT engine (8 Rocq modules, 22 Creusot, 26 Kani, 10/10 Faial .cu)
(cd atome-astro && make check-all)

# Reactor physics engine (15 crates, 14 Rocq modules, 73 theorems, 55 Kani)
(cd atome-nuclear && make check-all)

# Benchmarks & studies (12 crates, scorecard, 8 Typst PDF reports)
(cd atome-results && make check-all && make docs)
```

## 4. Toolchain, Contact & Licenses

- **Rust:** `>= 1.89` (edition 2024, resolver 3). Default workspace builds are pure CPU Rust; `--features cuda` enables `cudarc`.
- **OxCaml (`atome-ndgen`):** `5.4.0+ox` (standard OCaml cannot compile `atome-ndgen`).
- **System HDF5 (`atome-io`):** `libhdf5` and `pkg-config` (`brew install hdf5 pkg-config` on macOS, `apt install libhdf5-dev pkg-config` on Debian/Ubuntu).
- **Formal verification containers:** Pre-built `linux/amd64` images at `ghcr.io/atome-project/{rocq:9.3.1,creusot-why3:0.16,faial-drf:2026.12}`.
- **Contact:** [contact@atome-project.org](mailto:contact@atome-project.org)
- **Source code:** [MIT License](https://opensource.org/licenses/MIT) · **Documentation & reports:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
