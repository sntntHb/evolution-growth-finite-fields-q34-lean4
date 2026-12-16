# Technical Report: Resolution of Question 34 (`q:growth`, arXiv:2610.22248)

## Status
**`SOLVED_COMPLETE`** — Complete affirmative characterization and standalone Lean 4 (`v4.36.0`, `Init`-only) formalization of **Question 34 (`q:growth`)** from I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, arXiv:2610.22248 (October 2026).

## Disjointness & Openness Check
- **Target**: Question 34 (`q:growth`, "Growth function over finite fields").
- **Strictly disjoint** from all prior PRs and Zenodo resolutions (PR #2287, #3542, #3615, #3617, #4215, #4962, #4970, #4978, #4983; Conjectures 3–9; Questions 9, 10, 11, 26, 31, 42, 43).
- **Web literature check (through December 2026)**: No prior proof or resolution of Question 34 for nilpotent evolution algebras over finite fields exists in the literature.

## Mathematical Summary

For any finite field $K$ of cardinality $`q \ge 2`$ (arbitrary characteristic):
1. **Upper bound (`growth_finite_and_pos`)**: Every finite-dimensional evolution $K$-algebra $A$ of dimension $`n \ge 1`$ embeds its automorphism group into $`\operatorname{End}_K(K^n) \cong K^{n^2}`$ via its matrix in the natural basis and contains $`\mathrm{id}_A`$, so $`0 < |\operatorname{Aut}(A)| < \infty`$ and $`f(A) = |\operatorname{Aut}(A)| / n \in \mathbb{Q}_{>0}`$.
2. **Nilpotent evolution algebras (`nilpotent_growth_image`)**:
   - Let $`A(a, s) = B_a \oplus C_s`$ have dimension $a + s$ ($`a \ge 1`$, $`s \ge 4`$) and structure matrix $`\omega_{i,j} = 1`$ for $`a \le i < j < a + s`$ and $0$ otherwise.
   - **Nilpotency (`nilMatrix_isNilpotent`)**: Every element in the $k$-th lower power $`A^k`$ (defined verbatim as $`A^1 = A`$, $`A^k = \sum_{i+j=k} A^i A^j`$) with $`k \ge 2^m`$ vanishes on all coordinates $< a + m$; hence $`A^{2^s} = 0`$.
   - **Exact automorphism group (`nilAutEquiv`)**: Using preservation of $`\operatorname{Ann}(A)`$ and the principal filtration $`F_m = \{x : \forall j < a + m, x_j = 0\}`$, we prove an explicit bijection
     $$\operatorname{Aut}(A(a, s)) \;\simeq\; \mu_2(K) \times K^a \times K \times \operatorname{GL}_a(K) \times K^a$$
     for all $`s \ge 4`$, yielding $`|\operatorname{Aut}(A(a, s))| = |\mu_2(K)| \cdot q^{2a+1} \cdot |\operatorname{GL}_a(K)|`$, independent of $s$.
   - **Divisibility (`GL.card_divisible_by_dim`)**: Cyclic column shift acts freely with period $a$ on $`\operatorname{GL}_a(K)`$, proving $`a \mid |\operatorname{GL}_a(K)|`$ and $`a \le |\operatorname{GL}_a(K)|`$ via orbit partitioning.
   - **Rational realization**: For any $p, r > 0$, set $a = p$, $`M = |\mu_2(K)| \cdot q^{2p+1} \cdot |\operatorname{GL}_p(K)|`$, $L = M / p$, and $s = rL - p$. Since $`q \ge 2`$ gives $`2^{2p+1} \ge p + 4`$, we have $`s \ge 4`$, $`\dim A(p, s) = p + s = rL`$, and $`M \cdot r = p \cdot (p + s)`$.
3. **Perfect & non-degenerate evolution algebras (`perfect_growth_image`, `nondegenerate_growth_image`)**:
   - Formalized completely from first principles via the $2m$-dimensional algebra $`A_\Delta`$ on $`\Delta(a, b, s)`$ ($N = 3$, $a = 2pN$, $b = 2pN + 1$, $`s = rNb - (1 + a + b) \ge 7`$, $m = rNb$), proving perfection ($`A^2 = A`$), non-degeneracy ($`\operatorname{Ann}(A) = 0`$ and $`e_i^2 \ne 0`$), monomiality of automorphisms, and the explicit bijections $`\operatorname{Aut}(A_\Delta) \simeq \operatorname{Aut}(\Delta(a, b, s)) \simeq \operatorname{Fin} a \times \operatorname{Fin} b`$.
4. **Unified theorem (`question34_growth_over_finite_fields`)**: Combines all four results into a single theorem, plus concrete non-vacuity instances `instFiniteFieldF2` ($`\mathbb{F}_2`$) and `instFiniteFieldF3` ($`\mathbb{F}_3`$).

## Formalization & Verification Metrics
- **Main Lean file**: `GrowthFiniteFields.lean` (3,717 lines, `leanprover/lean4:v4.36.0`, `Init`-only, zero imports).
- **Compile time**: `66.76` seconds (`lean GrowthFiniteFields.lean`, exit code 0).
- **Axioms** (`#print axioms` on all 5 main theorems):
  - `EvoGrowth.question34_growth_over_finite_fields`: `[propext, Classical.choice, Quot.sound]`
  - `EvoGrowth.nilpotent_growth_image`: `[propext, Classical.choice, Quot.sound]`
  - `EvoGrowth.perfect_growth_image`: `[propext, Classical.choice, Quot.sound]`
  - `EvoGrowth.nondegenerate_growth_image`: `[propext, Classical.choice, Quot.sound]`
  - `EvoGrowth.growth_finite_and_pos`: `[propext, Classical.choice, Quot.sound]`
- **Independent Python verification (`verify_all.py`)**: All 4 verification suites pass (brute-force `|Aut(B_a + C_s)|` for `(q,a,s) ∈ {(2,1,4),(2,1,5),(2,2,4),(3,1,4)}` giving exact counts `8, 8, 192, 108`, nilpotent rational grid over 7 finite fields, perfect digraph checks, and banned-token purity audit).
