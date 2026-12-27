+++
title = "Verification"
description = "Five-layer formal verification stack spanning OxCaml types, Rocq/Flocq proofs, Creusot/Why3, Kani CBMC, symbolic C++20 op-graphs, and GPU sanitizers."
+++

No single verifier simultaneously covers dependent floating-point error analysis, Rust borrow semantics, multicore nuclear-data pipelines, and CUDA shared-memory kernels. ATOME separates obligations across **five orthogonal layers**:

<div class="layer-stack">
  <div class="layer-row"><span class="layer-tag">Layer 0</span><span><strong>OxCaml Phantom Types &amp; Modes</strong> — dimensional safety, directed group indices, and <code>@@ portable</code> parallel purity in <code>atome-ndgen</code> (<code>130/130</code> tests, <code>21/21</code> Rocq / <code>217 Qed.</code>).</span></div>
  <div class="layer-row"><span class="layer-tag">Layer 1</span><span><strong>Rocq 9.3.1 + Flocq + Interval</strong> — <code>60/60</code> theorems (<code>201 Qed.</code>) in <code>atome-core</code> and <code>73/73</code> theorems (<code>106 Qed.</code>) in <code>atome-nuclear</code> (<code>307 Qed.</code> combined), zero <code>Admitted</code>, strict axiom allowlist.</span></div>
  <div class="layer-row"><span class="layer-tag">Layer 2</span><span><strong>Creusot 0.16 / Why3</strong> — <code>414</code> kernel + <code>58</code> isolated Layer 2 deductive Rust proofs (<code>274 + 34</code> in <code>atome-core</code>, <code>140 + 24</code> in <code>atome-nuclear</code>), deterministic <code>why3find</code> replay, <code>0</code> <code>#[trusted]</code> across production crates.</span></div>
  <div class="layer-row"><span class="layer-tag">Layer 3</span><span><strong>Kani CBMC + Symbolic <code>ExprDag</code></strong> — bounded symbolic <code>f64</code> model checking (<code>21</code> in <code>atome-core</code>, <code>53</code> in <code>atome-nuclear</code>; <code>74</code> total) and C++20 <code>-ffp-contract=off</code> DAG equivalence against all <code>6/6</code> live <code>.cu</code> files (<code>14/14</code> negative checks).</span></div>
  <div class="layer-row"><span class="layer-tag">Layer 4</span><span><strong>GPU Launch Guards &amp; Sanitizers</strong> — <code>112/112</code> <code>CheckedLaunch</code> descriptors (<code>80</code> <code>KernelSig</code>), <code>80</code> static Faial DRF blocks, and live NVIDIA <code>compute-sanitizer</code> (<code>memcheck</code>, <code>racecheck</code>, <code>initcheck</code>, <code>synccheck</code>) clean runs.</span></div>
</div>

## Trusted Computing Base & Honesty Rules

- Every theorem in `doc/BRIDGE-MAP.md` maps mechanically to its Rocq source, Rust/CUDA artifact, and test harness.
- Layer 1–3 connections are CI-checked **traceability bijections plus symbolic DAG/branch-trace parity**, not a mechanized compiler-correctness proof down to PTX.
- Full-core PDE/ODE discretization convergence and regulatory certification (ASME NQA-1 / ISO 19443) remain outside the formal proof scope.
