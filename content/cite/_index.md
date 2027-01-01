+++
title = "How to Cite"
description = "BibTeX and Typst (Hayagriva YAML) citation metadata for the ATOME Project software ecosystem (v0.2.0)."
+++

If you use the ATOME Project software ecosystem (`v0.2.0`) in your research or engineering work, please cite it using either the **BibTeX** or **Typst (Hayagriva YAML)** entry below.

## BibTeX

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

## Typst (Hayagriva YAML)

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

## Release & Package References

- **Source repositories (`v0.2.0`):** [github.com/atome-project](https://github.com/atome-project)
- **Published Rust crates (17 crates at `0.2.0`):** [crates.io/teams/github:atome-project:atome-project](https://crates.io/teams/github:atome-project:atome-project)
- **Papers:** Paper-specific BibTeX and Hayagriva entries will be added once preprints are live on [Publications](/publications/).
- **Contact:** [contact@atome-project.org](mailto:contact@atome-project.org)
