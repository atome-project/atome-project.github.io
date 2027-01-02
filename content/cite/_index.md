+++
title = "How to Cite"
description = "BibTeX and Typst (Hayagriva YAML) citation metadata for the ATOME Project software ecosystem (v0.2.0) and technical reports."
+++

If you use the ATOME Project software ecosystem (`v0.2.0`) in your research or engineering work, please cite it using either the **BibTeX** or **Typst (Hayagriva YAML)** entry below.

## Software Ecosystem (v0.2.0)

### BibTeX

```bibtex
@software{atome-project2026,
  author       = {Gosso, Ugo},
  title        = {ATOME: Formally Verified, GPU-Native Scientific Simulation Ecosystem},
  year         = {2026},
  version      = {0.2.0},
  url          = {https://atome-project.org},
  howpublished = {\url{https://github.com/atome-project}},
  note         = {v0.2.0; source code MIT, documentation CC-BY-4.0}
}
```

### Typst (Hayagriva YAML)

```yaml
atome-project2026:
  type: repository
  author:
    - Gosso, Ugo
  title: "ATOME: Formally Verified, GPU-Native Scientific Simulation Ecosystem"
  date: 2026
  edition: "0.2.0"
  url: "https://github.com/atome-project"
  note: "v0.2.0; https://atome-project.org; source code MIT, documentation CC-BY-4.0"
```

In a Typst document, cite it with `@atome-project2026` and load the YAML file:

```typst
We use the ATOME ecosystem @atome-project2026.

#bibliography("references.yml")
```

## Technical Report: ATOME-REPORT-01

The Zenodo concept DOI (`10.5281/zenodo.25893612`) always resolves to the latest released version of `ATOME-REPORT-01`.

### BibTeX

```bibtex
@techreport{gosso_atome_report_01,
  author      = {Gosso, Ugo},
  title       = {ATOME-REPORT-01: Multiphysics Verification and Full-Core Simulation of the Superphénix Fast Reactor},
  institution = {ATOME Project},
  publisher   = {Zenodo},
  year        = {2027},
  doi         = {10.5281/zenodo.25893612},
  url         = {https://doi.org/10.5281/zenodo.25893612},
  note        = {Zenodo concept DOI (resolves to latest version); CC-BY-4.0}
}
```

### Typst (Hayagriva YAML)

```yaml
gosso_atome_report_01:
  type: report
  author:
    - Gosso, Ugo
  title: "ATOME-REPORT-01: Multiphysics Verification and Full-Core Simulation of the Superphénix Fast Reactor"
  date: 2027
  publisher: "Zenodo"
  serial-number:
    doi: "10.5281/zenodo.25893612"
  url: "https://doi.org/10.5281/zenodo.25893612"
  note: "Zenodo concept DOI (resolves to latest version); CC-BY-4.0"
```

## Release & Package References

- **Source repositories (`v0.2.0`):** [github.com/atome-project](https://github.com/atome-project)
- **Published Rust crates (17 crates at `0.2.0`):** [crates.io/teams/github:atome-project:atome-project](https://crates.io/teams/github:atome-project:atome-project)
- **Reports & Publications:** [ATOME-REPORT-01 (Zenodo, latest)](https://doi.org/10.5281/zenodo.25893612) — see [Publications](/publications/).
- **Contact:** [contact@atome-project.org](mailto:contact@atome-project.org)
