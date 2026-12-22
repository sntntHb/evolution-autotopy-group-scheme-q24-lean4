# Resolution of Question 24 (Autotopy Group Schemes of Perfect Evolution Algebras) — FORM-20857

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542659.svg)](https://doi.org/10.5281/zenodo.25542659)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20857%20(PR%20%235021)-informational.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5021)

This repository directory contains a complete, characteristic-free, machine-checked Lean 4 formalization resolving **Question 24 (`q:autotopy`)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (October 2026).

## Main Results

For every positive integer $`n`$, every commutative unital base ring $`R`$ (in particular every field $`\mathbb{K}`$ of arbitrary characteristic and every commutative $`\mathbb{K}`$-algebra $`R`$), and every $`n`$-dimensional **perfect** evolution algebra $`A`$ with invertible structure matrix $`M \in \mathrm{GL}_n(R)`$:

1. **Canonical isomorphism with ternary automorphisms:** The coordinate permutation $`(f, g, h) \mapsto (h, f, g)`$ defines a natural isomorphism of affine group schemes $`\mathbf{Atp}(A) \xrightarrow{\sim} \mathbf{Taut}(A)`$.
2. **Split short exact sequence analogous to Elduque–Labra:** There is a natural, **split** short exact sequence of affine group schemes
   $$1 \longrightarrow \mathbf{G}_m^{2n} \xrightarrow{\;\iota\;} \mathbf{Atp}(A) \xrightarrow{\;\pi\;} \underline{S_n} \longrightarrow 1$$
   yielding a natural isomorphism of affine group schemes
   $$\mathbf{Atp}(A) \cong \mathbf{Taut}(A) \cong (\mathbf{G}_m^n \times \mathbf{G}_m^n) \rtimes \underline{S_n} \cong \mathbf{G}_m^2 \wr \underline{S_n},$$
   where both terms depend only on the vertex set $`|V(\Gamma)| = n`$ of the associated directed graph $`\Gamma(A, B)`$ (independent of edges and structure constants).
3. **Correction to Martín González–Rabie–Sánchez-Ortega (2026):** While `arXiv:2405.10241` / *Afr. Mat.* **37** (2026) stated a direct product $`\mathbf{Taut}(A) \cong \mathbf{G}_m^{2n} \times \underline{S_n}`$, we prove that for every $`n \ge 2`$ and every ring $`R`$ possessing a unit $`u \neq 1`$ (such as $`R = \mathbb{K}[t, t^{-1}]`$ over any field $`\mathbb{K}`$, including $`\mathbb{F}_2`$), the torus $`\mathbf{G}_m^{2n}(R)`$ is **not central** in $`\mathbf{Atp}(A)(R)`$; thus the group-scheme structure is strictly the **semidirect product** $`\mathbf{G}_m^{2n} \rtimes \underline{S_n}`$, not the direct product.
4. **Strong autotopies and Elduque–Labra compatibility:** The closed subgroup schemes $`\mathbf{Aut}(A) \hookrightarrow \mathbf{SAtp}(A) \hookrightarrow \mathbf{Atp}(A)`$ are compatible with the projection $`\pi`$ to $`\underline{S_n}`$, with $`\mathbf{SAtp}(A) \cong \mathbf{G}_m^n \rtimes \underline{S_n}`$ and $`\ker(\mathbf{Aut}(A) \to \underline{S_n}) = \mathbf{D}(A)`$ cut out by the Elduque–Labra graph equations $`M_{rk} a_k^2 = a_r M_{rk}`$.
5. **Infinitesimal / Lie algebra consequence:** Over the dual numbers $`R[\varepsilon]/(\varepsilon^2)`$, $`\mathrm{Lie}(\underline{S_n}) = 0`$ in all characteristics (including characteristic $`2`$), and ternary derivations are characterized by $`d_2, d_3`$ diagonal and $`d_1 = M (d_2 + d_3) M^{-1}`$.

## Files

- `AutotopyGroupScheme.lean` — Self-contained pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, standard axioms `[propext, Quot.sound]` only).
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only verification harness (hygiene audit, Lean 4 compilation and axiom check, exhaustive finite-ring and dual-number checks).
- `REPORT.md` — Detailed mathematical and formalization report.

## Verification

```bash
python verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542659](https://doi.org/10.5281/zenodo.25542659)
- **Concept DOI (all versions):** [10.5281/zenodo.25542658](https://doi.org/10.5281/zenodo.25542658)
- **Zenodo Record:** https://zenodo.org/record/25542659
