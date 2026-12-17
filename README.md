# Growth Function of Evolution Algebras over Finite Fields (Question 34)

[![Verify Lean 4](https://github.com/sntntHb/evolution-growth-finite-fields-q34-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/evolution-growth-finite-fields-q34-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311517.svg)](https://doi.org/10.5281/zenodo.25311517)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234986-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4986)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Standalone Lean 4 (`v4.36.0`, `Init`-only, zero external imports) resolution of **Question 34 (`q:growth`)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, arXiv:2610.22248 (October 2026).

## Problem Statement

For a finite-dimensional evolution algebra $X$ over a finite field $`\mathbb{F}_q`$, define the automorphism growth function
$$f(X) = \frac{|\operatorname{Aut}(X)|}{\dim X}.$$
**Question 34 (`q:growth`)** asks to describe the image of $f(X)$ on **perfect**, **nilpotent**, and **non-degenerate** evolution algebras over a finite field $`\mathbb{F}_q`$.

## Main Result

Over **every** finite field $K$ (of arbitrary cardinality $`q \ge 2`$ and arbitrary characteristic), the image of $`f(X) = |\operatorname{Aut}(X)| / \dim X`$ is **all of $`\mathbb{Q}_{>0}`$** on all three classes:
1. $`f(\text{perfect evolution } K\text{-algebras}) = \mathbb{Q}_{>0}`$,
2. $`f(\text{non-degenerate evolution } K\text{-algebras}) = \mathbb{Q}_{>0}`$,
3. $`f(\text{nilpotent evolution } K\text{-algebras}) = \mathbb{Q}_{>0}`$.

### Key Construction for Nilpotent Evolution Algebras

For any integers $`a \ge 1`$ and $`s \ge 4`$, let $`A(a, s) = B_a \oplus C_s`$ be the $(a+s)$-dimensional nilpotent evolution $K$-algebra with natural basis $`b_0, \dots, b_{a-1}, z_0, \dots, z_{s-1}`$ and multiplication
$$b_i^2 = 0, \qquad z_i^2 = \sum_{k=i+1}^{s-1} z_k \quad (0 \le i < s-1), \qquad z_{s-1}^2 = 0.$$
We prove that $A(a, s)$ is nilpotent (its lower power series vanishes at $`2^s`$) and establish an explicit bijection
$$\operatorname{Aut}(A(a, s)) \;\simeq\; \mu_2(K) \times K^a \times K \times \operatorname{GL}_a(K) \times K^a,$$
giving the exact order
$$|\operatorname{Aut}(A(a, s))| = |\mu_2(K)| \cdot q^{2a+1} \cdot |\operatorname{GL}_a(K)|,$$
which is **independent of $`s \ge 4`$**. Using a free cyclic column-shift action of order $a$ on $`\operatorname{GL}_a(K)`$, we prove $`a \mid |\operatorname{GL}_a(K)|`$ and $`|\operatorname{GL}_a(K)| \ge a`$. Given any positive integers $p, r$, setting $a = p$, $`L = |\operatorname{Aut}(A(p, 4))| / p`$, and $`s = r L - p \ge 4`$ yields a nilpotent evolution $K$-algebra of dimension $n = p + s = r L$ with $`|\operatorname{Aut}(A(p, s))| \cdot r = p \cdot n`$.

### Perfect and Non-Degenerate Evolution Algebras

For any positive integers $p, r$, setting $N = 3$, $a = 2pN$, $b = 2pN + 1$, $`s = rNb - (1 + a + b) \ge 7`$, and $m = 1 + a + b + s = rNb$, we formalize the $2m$-dimensional evolution $K$-algebra $`A_\Delta`$ on the loopless digraph $`\Delta(a, b, s)`$, proving from first principles that $`A_\Delta`$ is perfect and non-degenerate and establishing explicit bijections
$$\operatorname{Aut}(A_\Delta) \;\simeq\; \operatorname{Aut}(\Delta(a, b, s)) \;\simeq\; \operatorname{Fin} a \times \operatorname{Fin} b,$$
yielding $`|\operatorname{Aut}(A_\Delta)| = a b`$ and $`|\operatorname{Aut}(A_\Delta)| \cdot r = p \cdot (2m)`$.

## Verification

- **Lean 4**:
  ```bash
  lean GrowthFiniteFields.lean
  ```
  Compiles cleanly under Lean `v4.36.0` with zero imports, zero errors, and standard axioms only (`[propext, Classical.choice, Quot.sound]`).
- **Python**:
  ```bash
  python verify_all.py
  ```
  Independently verifies brute-force automorphism counts over $`\mathbb{F}_2`$ and $`\mathbb{F}_3`$, arithmetic bounds across finite fields and rationals, and standalone file purity.
