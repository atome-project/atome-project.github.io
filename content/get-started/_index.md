+++
title = "Get Started"
description = "Build, verify, and run ATOME v0.2.0 repositories locally or on Colab GPUs."
+++

## Clone Sibling Repositories

All ATOME repositories expect to live as siblings under one workspace directory:

```bash
mkdir -p atome-project && cd atome-project
for repo in atome-core atome-ndgen atome-nuclear atome-results atome-mc atome-astro; do
  git clone --depth 1 "https://github.com/atome-project/${repo}.git"
done
```

## Run Full Local Verification

```bash
# Foundation (Rocq + Creusot + Kani + Rust checks)
(cd atome-core && make check-all)

# Native OxCaml nuclear data compiler (Schema 3.0.0)
(cd atome-ndgen && dune runtest)

# Reactor physics engine (14 crates, 14 Rocq modules, 73 theorems)
(cd atome-nuclear && make check-all)

# Benchmarks, BEPU, C5G7 2D, VERA P1-P5, BEAVRS & Typst monographs
(cd atome-results && make check-all && make docs)
```

## Licenses

- **Source code:** [MIT License](https://opensource.org/licenses/MIT)
- **Documentation & reports:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
