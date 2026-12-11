# ARXM-30108: Non-Surjectivity of the Commutator Map in $\mathfrak{su}(2, 1)$ (Lean 4)

[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234715-blue)](https://github.com/Okidoki9903/unsolved-science/pull/4715)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990836.svg)](https://doi.org/10.5281/zenodo.24990836)
[![Verify Lean 4](https://github.com/sntntHb/su21-commutator-map-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/su21-commutator-map-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and complete negative resolution of **Question 9** from Karl H. Hofmann and Sidney A. Morris, *Pro-Lie Groups: A Survey with Open Problems*, Axioms 4(3), 2015, pp. 294–312 ([arXiv:1506.06852v2](https://arxiv.org/abs/1506.06852v2), line 1509).

> **Note on Scope:** Questions 5, 7, and 8 of Hofmann & Morris (2015) are excluded from this repository.

## Problem Statement (Question 9)

> Is every element in an arbitrary real semisimple Lie algebra a bracket?

## Main Result (Answer: NO)

In the 8-dimensional real simple (hence semisimple) Lie algebra

$$\mathfrak{su}(2, 1) = \{ X \in M_3(\mathbb{C}) \mid X^{\ast} J + J X = 0,\; \mathrm{tr}(X) = 0 \}, \qquad J = \mathrm{diag}(1, 1, -1),$$

the element $Z_0 = \mathrm{diag}(i, i, -2i)$—and indeed the entire nonempty open cone of elements $Z \in \mathfrak{su}(2, 1)$ for which $-i J Z$ is strictly positive definite—**cannot** be written as a single Lie bracket $[X, Y]$ for any $X, Y \in \mathfrak{su}(2, 1)$.

### Five-Line Proof
For any $X, Y \in \mathfrak{su}(2, 1)$:
1. $A = i X$ satisfies $A^{\ast} J = J A$, so $\det(s I_3 - A) = s^3 + p_1 s + p_0 \in \mathbb{R}[s]$ has a real root $s \in \mathbb{R}$.
2. Choose $w \in \mathbb{C}^3 \setminus \{0\}$ with $A w = s w$, i.e., $X w = -i s w$.
3. Set $c = w^{\ast} J w \in \mathbb{R}$ and $W = i c I_3 - 3 i w w^{\ast} J$. Then $W \in \mathfrak{su}(2, 1)$ and $[X, W] = 0$.
4. If $[X, Y] = Z$, then $0 = \mathrm{tr}(Y[W, X]) = \mathrm{tr}(Z W) = 3 w^{\ast} (-i J Z) w > 0$, a contradiction.
5. For $Z_0 = \mathrm{diag}(i, i, -2i)$, $-i J Z_0 = \mathrm{diag}(1, 1, 2) > 0$.

## Exported Theorems (`ProLieQ9.lean`)

All 8 exported theorems reside in [ProLieQ9.lean](ProLieQ9.lean) (1,454 lines, parameterized over any Dedekind-complete ordered field `CompleteOrderedField R`, standard axioms `[propext, Classical.choice, Quot.sound]` only):

- `ProLieQ9.cubic_has_root`
- `ProLieQ9.det_zero_exists_nonzero_kernel`
- `ProLieQ9.su21_comm`
- `ProLieQ9.mComm_jacobi`
- `ProLieQ9.killingForm_eq_six_tr`
- `ProLieQ9.killingForm_nondegenerate`
- `ProLieQ9.su21_posDef_not_bracket`
- `ProLieQ9.su21_Z0_not_bracket`

See [REPORT.md](REPORT.md) for the complete proofs and prior-art audit.

## Verification

```bash
lean ProLieQ9.lean
python3 verify_all.py
```
