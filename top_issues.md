# Top issues

The issues that audits currently report, ranked as described in the [Prioritizing Issues](README.md#prioritizing-issues) section of the README: each entry is a model's most recent audit of a declaration that is still present in `formal-conjectures`, with severity at least 3, sorted by severity and then by how recent the audited commit is.

1. `Arxiv.«2602.02349».minimum_surface_box_unique`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Arxiv/2602.02349/IntegralBoxUniqueness.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/Arxiv/2602.02349/IntegralBoxUniqueness.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Arxiv-«2602-02349»-minimum_surface_box_unique.json](audits/FormalConjectures/Arxiv/2602.02349/IntegralBoxUniqueness/Arxiv-«2602-02349»-minimum_surface_box_unique.json)

   The Lean statement (`SideTuple`, `halfSurfaceArea`, `IsAdmissible`, `IsMinimizer`, `1 ≤ n`, `2 ≤ k`, `∃!`) faithfully captures the question left open by Rotgé and Tenenbaum in *On integral boxes of minimal surface* (arXiv:2602.02349, Introduction, following eq. (1.1)). However, the question has since been disproved (Robert Smith, Nov 2026): for `n = 3232819590` (`2 * 3 * 5 * 7^3 * 11 * 13^4`) and `k = 3`, both `(1183, 1617, 1690)` and `(1274, 1365, 1859)` are distinct admissible minimizers achieving the minimum `halfSurfaceArea = 6644911`. Under `formal-conjectures` conventions, a negatively answered `@[question]` must be tagged `@[category research solved]` and negated (`¬ (...)`); as currently stated, the theorem is false and unprovable.

   </details>

2. `Erdos327.erdos_327.parts.ii`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/327.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/ErdosProblems/327.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Erdos327-erdos_327-parts-ii.json](audits/FormalConjectures/ErdosProblems/327/Erdos327-erdos_327-parts-ii.json)

   Compared against erdosproblems.com/327, Erdős–Graham (1980), and Will Sawin's preprint 'Sets of unit fractions without two members whose average is a unit fraction' (arXiv:2607.15419, July 2026). While Admissible2 and Question2 faithfully formalize the original question ('if a + b ∤ 2ab for distinct a, b ∈ A ⊆ {1,...,N}, must |A| = o(N)?'), Will Sawin disproved this question by proving there exists c > 0 such that for all sufficiently large N there is an Admissible2 subset A ⊆ {1,...,N} of size > cN (i.e. PositiveDensity2, hence ¬ Question2). Because the theorem is tagged @[category research open] and states Question2 un-negated rather than @[category research solved] with ¬ Question2 (per formal-conjectures @[question] conventions for negative answers), the stated proposition is false/unprovable instead of the true resolved statement.

   </details>

3. `Erdos589.erdos_589.lower_bound`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/589.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/ErdosProblems/589.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Erdos589-erdos_589-lower_bound.json](audits/FormalConjectures/ErdosProblems/589/Erdos589-erdos_589-lower_bound.json)

   Compared against erdosproblems.com/589, which asks to estimate the asymptotic growth rate of `g(n)` (currently open between `√(n log n)` and `n^{5/6 + o(1)}`). Because this declaration splits out only a one-sided asymptotic lower bound `answer =O[atTop] g` with an unconstrained `erdos_589.lower_bound.answer : ℕ → ℝ`, it is trivially provable by setting `answer := fun _ => 0` (or `fun _ => 1`, or Füredi's already-known `√(n log n)`), making the stated theorem trivially solvable rather than equivalent to the open problem.

   </details>

4. `Erdos589.erdos_589.upper_bound`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/589.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/ErdosProblems/589.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Erdos589-erdos_589-upper_bound.json](audits/FormalConjectures/ErdosProblems/589/Erdos589-erdos_589-upper_bound.json)

   Compared against erdosproblems.com/589, which asks to estimate the asymptotic growth rate of `g(n)` (currently open between `√(n log n)` and `n^{5/6 + o(1)}`). Because this declaration splits out only a one-sided asymptotic upper bound `g =O[atTop] answer` with an unconstrained `erdos_589.upper_bound.answer : ℕ → ℝ`, it is trivially provable by setting `answer := fun n => (n : ℝ)` (using `g_le`), or Balogh–Solymosi's already-known `n^{5/6 + ε}`, making the stated theorem trivially solvable rather than equivalent to the open problem.

   </details>

5. `Erdos663.erdos_663.variants.growing_k`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/663.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/ErdosProblems/663.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Erdos663-erdos_663-variants-growing_k.json](audits/FormalConjectures/ErdosProblems/663/Erdos663-erdos_663-variants-growing_k.json)

   Compared against erdosproblems.com/663 (and related summaries of Erdős's 1979/1997 papers on q(n,k)). While the Lean statement faithfully translates the docstring ("q(n, k(n)) < (1 + o(1)) log n whenever k(n) = o(log n) and k(n) >= 2 eventually"), it is tagged `@[category research open]` even though the stated theorem is provably false by an elementary CRT + pigeonhole + PNT argument. Specifically, for large X, let k = floor(X^{1/2}), M = prod_{k < p <= X} p (log M = (1+o(1))X), and S = {x in [0, M-1] : x mod p in {0,...,k-1} for all primes k < p <= X}. By CRT, |S| = k^{pi(X) - pi(k)}, so log |S| = (1/2 + o(1))X. Thinning S to a subset S' with minimum spacing N_0 = floor(e^{0.01 X}) yields |S'| >= |S|/N_0 = e^{(0.49+o(1))X}; by pigeonhole, there exist x_j < x_{j+1} in S' with N_0 <= m := x_{j+1} - x_j < M/(|S'|-1) = e^{(0.51+o(1))X}. Setting n = m - k and K = 2k - 1, every prime p <= X divides prod_{i=1}^K (n+i) (trivially for p <= K, and for K < p <= X since x_{j+1} - x_j = b_p - a_p (mod p) with |b_p - a_p| <= k-1 gives p | (n+i) for i = k - (b_p - a_p) in [1, K]). Hence q(n, K) > X > 1.92 log n while K <= 22 sqrt(log n) and n -> infinity as X -> infinity. Thus k*(n) = max(2, floor(22 sqrt(log n))) satisfies k*(n) >= 2 and k*(n) = o(log n), yet q(n, k*(n)) >= q(n, K) > 1.92 log n for infinitely many n, disproving the theorem (more generally, k(n) = Theta((log n)^alpha) for 0 < alpha < 1 gives limsup q(n, k(n))/log n >= 1/(1-alpha); plausibility requires k(n) = (log n)^{o(1)}).

   </details>

6. `PostCorrespondenceProblem.pcp_four_decidable`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Wikipedia/PostCorrespondenceProblem.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/Wikipedia/PostCorrespondenceProblem.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [PostCorrespondenceProblem-pcp_four_decidable.json](audits/FormalConjectures/Wikipedia/PostCorrespondenceProblem/PostCorrespondenceProblem-pcp_four_decidable.json)

   The declaration is marked `@[category research open, question]` and asserts `ComputablePred (HasFixedSizePCPSolution 4)`, which is now known to be false: Vesa Halava and Ville Salo (*The Post Correspondence Problem with Four Pairs*, arXiv:2612.09469, Dec 2026) proved—with a machine-checked Lean 4 formalization—that PCP with 4 pairs of binary words is undecidable (`¬ ComputablePred (HasFixedSizePCPSolution 4)`). Per upstream conventions, a `@[question]` answered in the negative must be negated (`¬ P`) and marked `@[category research solved]`; as written, the stated theorem is false/unprovable.

   </details>

7. `Erdos975.erdos_975.variants.quadratic`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/975.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/ErdosProblems/975.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos975-erdos_975-variants-quadratic.json](audits/FormalConjectures/ErdosProblems/975/Erdos975-erdos_975-variants-quadratic.json)
   - **Other models:** claude-opus-5-5 severity 1

   Compared against erdosproblems.com/975: 'Such an asymptotic formula is known whenever f is an irreducible quadratic, as proved by Hooley. The form of c depends on f in a complicated fashion (see the work of McKee …)'. The Lean statement is: for every irreducible f of degree 2 with f(n) ≥ 1 eventually and every c, c = erdos_975.variants.quadratic.answer → 0 < c ∧ Erdos975Sum f x/(x log x) → c. The placeholder `answer : ℝ` is a single real number that does not depend on f, so the statement asserts that all irreducible quadratics share the same limiting constant. That is false: for f = X² + 1 the constant is 3/π (the file's own n2_plus_1_strong), whereas for other quadratics it is different (e.g. by McKee's class-number formula the constant for X² + 2 is 12·H(8)/(π√8) = 3√2/π ≠ 3/π). Hence no value of the answer makes the theorem true, and the declaration as stated is unprovable although the result it is meant to record (Hooley's theorem) is true. The answer needs to be a function of f (e.g. answer : ℤ[X] → ℝ), or the statement should be existential in c as in erdos_975.

   </details>

8. `Erdos503.erdos_503`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/503.lean](https://github.com/google-deepmind/formal-conjectures/blob/a425ca3eb797fe927cb88c950565fdcbbbbada70/FormalConjectures/ErdosProblems/503.lean)
   - **Commit:** [`a425ca3eb797`](https://github.com/google-deepmind/formal-conjectures/commit/a425ca3eb797fe927cb88c950565fdcbbbbada70) (2026-11-12)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos503-erdos_503.json](audits/FormalConjectures/ErdosProblems/503/Erdos503-erdos_503.json)
   - **Other models:** claude-opus-5-5 severity 1

   Compared against erdosproblems.com/503: 'What is the size of the largest A ⊆ R^d such that every three points from A determine an isosceles triangle?' — a quantity that depends on the dimension d (6 for d = 2, 8 for d = 3, between C(d+1,2)+1 and C(d+2,2) in general). In the Lean file the answer is declared as a single natural number, 'def erdos_503.answer : ℕ := sorry', while the theorem is 'theorem erdos_503 (n : ℕ) : IsGreatest {A.ncard | A : Set (ℝ^n), A.IsIsosceles} erdos_503.answer', universally quantified over the dimension n. No value of the constant can satisfy this for all n: the file's own solved variants erdos_503.variants.R2 and erdos_503.variants.R3 state that the greatest element is 6 for n = 2 and 8 for n = 3 (and for n = 0 it is 1), and IsGreatest determines its value uniquely. So the statement as written is false for every choice of erdos_503.answer and cannot express the intended problem. The intended form is an answer depending on the dimension, e.g. 'def erdos_503.answer : ℕ → ℕ := sorry' with conclusion 'IsGreatest {...} (erdos_503.answer n)'. The rest of the encoding (Set.IsIsosceles = nonempty and every triple of distinct points has two equal distances; ncard; ℝ^n as Euclidean space) is fine.

   </details>

9. `Erdos506.erdos_506`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/506.lean](https://github.com/google-deepmind/formal-conjectures/blob/da703a5f239f734a47ede2f4e99b9ccc9e644cb5/FormalConjectures/ErdosProblems/506.lean)
   - **Commit:** [`da703a5f239f`](https://github.com/google-deepmind/formal-conjectures/commit/da703a5f239f734a47ede2f4e99b9ccc9e644cb5) (2026-11-11)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos506-erdos_506.json](audits/FormalConjectures/ErdosProblems/506/Erdos506-erdos_506.json)
   - **Other models:** claude-opus-5-5 severity 1

   Compared against erdosproblems.com/506: 'What is the minimum number of circles determined by any n points in ℝ², not all on a circle?' — a value question whose answer is a function of n (for n > 393 it is C(n−1,2) + 1 − ⌊(n−1)/2⌋ by Elliott with the Purdy–Smith correction). Concrete defect: the Lean unknown is declared as `def erdos_506.answer : ℕ := sorry`, a single natural number independent of n, while the theorem asserts, for every n ≥ 4, IsLeast {numCircles P : |P| = n, P not collinear, not cospherical} erdos_506.answer. Since the minimum changes with n — e.g. the file's own large_n variant gives 76833 for n = 394 and 77225 for n = 395 — no single natural number can be the least element for all n, so the statement is false for every choice of answer and can never be 'solved' as intended. The answer should have type ℕ → ℕ (as erdos_506.variants.large_n.answer does). The same defect affects erdos_506.variants.small_n (constant answer for all 4 ≤ n ≤ 393). The rest (numCircles, non-degeneracy assumptions, n ≥ 4) is reasonable.

   </details>

10. `Erdos525.erdos_525.parts.ii`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/525.lean](https://github.com/google-deepmind/formal-conjectures/blob/2f91d251c07fbbaf9435166d47c11e884a08a6cf/FormalConjectures/ErdosProblems/525.lean)
   - **Commit:** [`2f91d251c07f`](https://github.com/google-deepmind/formal-conjectures/commit/2f91d251c07fbbaf9435166d47c11e884a08a6cf) (2026-11-09)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos525-erdos_525-parts-ii.json](audits/FormalConjectures/ErdosProblems/525/Erdos525-erdos_525-parts-ii.json)

   Compared against erdosproblems.com/525 and the cited paper, Cook–Nguyen, 'Universality of the minimum modulus for random trigonometric polynomials' (Discrete Analysis 2021:20, arXiv:2101.07203v3). The site only says lim P(m(f) > ε n^{-1/2}) = e^{-ελ} 'where λ is an explicit constant'; the Lean statement fixes λ = √(π/12), and this value appears to be wrong by a factor of 2. In the paper (eqs. (1.4)–(1.6), Theorem 1.1 and Corollary 1.5, which covers Rademacher signs) the normalised polynomial is P_n(x) = (2n+1)^{-1/2} Σ_{j=-n}^{n} ξ_j e(jx), m_n = min|P_n|, and lim P(m_n > τ/n) = e^{-λτ} with λ = 2√(π/3). Up to a unimodular factor P_n is (2n+1)^{-1/2} F_{2n}, so for the degree N = 2n polynomial f = F_N of the Lean statement, m_n > τ/n means m(f) > τ√(2n+1)/n ≈ 2τ/√N. Putting ε = 2τ gives lim P(m(f) > ε/√N) = e^{-2√(π/3)·ε/2} = e^{-√(π/3) ε}, i.e. λ = √(π/3) ≈ 1.023 in the site's normalisation, not √(π/12) ≈ 0.512. (A first-moment count of near-zeros agrees: the expected number of passes of the curve within δ of 0 is δ√N·√(π/3); √(π/12) arises only as an intermediate quantity, E|P_n'|/n.) Since the limit e^{-√(π/12) ε} differs from the true limit e^{-√(π/3) ε} for every ε > 0, the Lean statement as written is false. The rest of the formalisation (uniform ±1 coefficients on Fin (n+1), m as the infimum of |f| over the unit circle, `prob` as a normalised count) is fine; I did not find the constant √(π/12) in the paper for this normalisation, and the `formal_proof` link is the same line as for part (i), so it does not appear to certify this statement.

   </details>

11. `Erdos552.erdos_552.parts.i`: severity 5, misformulated (provability differs)

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/552.lean](https://github.com/google-deepmind/formal-conjectures/blob/2f91d251c07fbbaf9435166d47c11e884a08a6cf/FormalConjectures/ErdosProblems/552.lean)
   - **Commit:** [`2f91d251c07f`](https://github.com/google-deepmind/formal-conjectures/commit/2f91d251c07fbbaf9435166d47c11e884a08a6cf) (2026-11-09)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos552-erdos_552-parts-i.json](audits/FormalConjectures/ErdosProblems/552/Erdos552-erdos_552-parts-i.json)
   - **Other models:** claude-opus-5-5 severity 1

   Compared against erdosproblems.com/552 ("Determine the Ramsey number R(C_4,S_n), where S_n=K_{1,n}"). The intended object is a function of n, but the unknown is declared as a single number `erdos_552.parts.i.answer : ℕ` that does not take n as a parameter, and the statement is `∀ n, graphRamsey C_4 K_{1,n} = erdos_552.parts.i.answer`. This asserts that R(C_4,S_n) is the same for every n, which is false: the site records n+√n−6n^{11/40} ≤ R(C_4,S_n), so the values are unbounded (and the file's own docstring for `succ_le_add_two` notes R(C_4,S_0)=1 ≠ 4=R(C_4,S_1)). So the statement is false for every possible value of the answer, and no determination of R(C_4,S_n) could prove it. The upstream CONTRIBUTING.md says the answer definition should take the theorem's parameters when the unknown depends on them; the fix is `answer : ℕ → ℕ` applied to n. The graphs themselves (cycleGraph 4, completeBipartiteGraph (Fin 1) (Fin n), graphRamsey as least N such that every graph on Fin N contains C_4 or has K_{1,n} in its complement) are a correct rendering.

   </details>

12. `Erdos432.erdos_432`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/432.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/ErdosProblems/432.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Erdos432-erdos_432.json](audits/FormalConjectures/ErdosProblems/432/Erdos432-erdos_432.json)

   Compared against erdosproblems.com/432 (citing Erdős & Graham 1980, p. 85), which asks: "Let A, B ⊆ ℕ be two infinite sets. How dense can A + B be if all elements of A + B are pairwise relatively prime?" The Lean statement formalizes this as a `@[question value]` asking to identify the exact set of all eventually nonnegative functions `f : ℕ → ℝ` such that `sumsetCounting A B =Θ[atTop] f` for some infinite `A, B` with pairwise coprime `A + B`. This misformalizes the intended extremal question ("how dense can A + B be?"): characterizing the entire set of all attainable `=Θ[atTop]` classes of `sumsetCounting A B` is a much broader, non-equivalent problem. In particular, because `sumsetCounting A B` is non-decreasing, 1-Lipschitz (increasing by at most 1 per integer step), and constrained by additive sumset structure, even arbitrarily slow-growing non-decreasing unbounded functions (for instance, a step function `f(n) = k!` on `[N_k, N_{k+1})` for rapidly growing `N_k`) cannot be `=Θ[atTop]` to any `sumsetCounting A B`, for reasons completely unrelated to maximal density. Determining the maximal density of `A + B` therefore does not determine `erdos_432.answer`.

   </details>

13. `Arxiv.«2406.10319».pittel_hyperbola_threshold`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Arxiv/2406.10319/StableMatchingHyperbola.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/Arxiv/2406.10319/StableMatchingHyperbola.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Arxiv-«2406-10319»-pittel_hyperbola_threshold.json](audits/FormalConjectures/Arxiv/2406.10319/StableMatchingHyperbola/Arxiv-«2406-10319»-pittel_hyperbola_threshold.json)

   Compared against B. Pittel, 'On Constrained Matchings, Stable Under Random Preferences' (arXiv:2406.10319, p. 26, Notes (2)). The source conjecture is a single informal sentence: 'We conjecture existence of p*(n) ∈ [9/4·log²n/n, 1], a critical threshold for appearance of a hyperbolic curve, as an asymptotic approximation of {(Q(M), R(M))}_M.' The underlying model is formalized faithfully: uniform independent preferences, each pair admissible independently with probability p (marketLaw), Gusfield–Irving stability of partial matchings (IsPartialStable), and Q, R as total ranks among admissible partners (totalWifeRank/totalHusbandRank), all as in the paper. However, the paper gives no precise meaning to 'critical threshold' or 'appearance of a hyperbolic curve', and the Lean statement supplies one through several choices that are not in the source: (a) the scaling of both ranks by √(p n³) (natural, since Theorem 1.6 gives Q ≈ R ≈ (pn³)^{1/2} below log²n/n and QR ≈ n³ at p = 1, but not stated by Pittel for intermediate p); (b) 'hyperbola appears' is defined as: every stable M has |qr − 1| ≤ ε and the fixed arc {(t, 1/t) : t ∈ [2/3, 3/2]} is ε-covered; the arc endpoints are arbitrary, and the threshold for covering this particular arc need not be the threshold at which a nondegenerate curve first appears (by Theorem 1.7, Q⁻ ≥ (1−ε) n log n for c > 9/4, so t = 2/3 can only be reached when c is about 9/4 or more, which makes the choice of arc effectively decide the location of p*); (c) the threshold is required to be sharp in a strong sense, with a relative window δ·min(p*, 1 − p*) and uniformity over all p outside the window, whereas the source's 'critical threshold' could also be coarse; (d) p* is restricted to the open interval (0,1) with a strict eventual lower bound, while the source allows the closed interval. Each choice is reasonable and the docstring documents them, but the resulting statement is one specific strengthening/interpretation among many, and its truth could differ from what Pittel intends (e.g. if the transition is not sharp in this relative sense, or if a hyperbolic arc of smaller extent appears earlier). So it is unclear that this is a correct formulation of the conjecture; the source is arguably too vague to formalize canonically.

   </details>

14. `Erdos422.erdos_422.variants.growth_rate`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/422.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/ErdosProblems/422.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos422-erdos_422-variants-growth_rate.json](audits/FormalConjectures/ErdosProblems/422/Erdos422-erdos_422-variants-growth_rate.json)

   Compared against erdosproblems.com/422, whose second question is the vague 'What is its behaviour?'. The Lean statement is ∀ f, IsHofstadterQ f → (n ↦ f n) =O[atTop] answer with answer : ℕ+ → ℝ to be supplied. This asks only for an upper bound, and one is immediate from the definition: IsHofstadterQ requires f(n−1) < n for all n > 2, so f(m) ≤ m for all m and answer := (fun n ↦ n) makes the statement provable in a few lines (the conjectured truth f(n) ~ n/2 gives nothing better at the level of O). So although tagged 'research open', the statement as written is not an open problem and does not capture 'how does f grow' (which would need at least a Θ or asymptotic statement). The upstream convention says meaningfulness of answers is out of scope, but here the one-sided O makes the canonical trivial answer also the sharp one, so the formalisation does not correspond to an open question.

   </details>

15. `Erdos897.erdos_897.variants.log_growth`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/897.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/ErdosProblems/897.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos897-erdos_897-variants-log_growth.json](audits/FormalConjectures/ErdosProblems/897/Erdos897-erdos_897-variants-log_growth.json)

   Compared against erdosproblems.com/897: 'Wirsing [Wi70] proved (see [491]) that if |f(n+1) − f(n)| ≤ C then f(n) = c log n + O(1) for some constant c.' The Lean statement concludes only ∃ c, ∃ O with O =O[atTop] 1 and ∀ n, f n ≤ c·log n + O n — an inequality, i.e. a one-sided upper bound f(n) ≤ c log n + O(1), where the theorem asserts the two-sided f(n) = c log n + O(1). The one-sided statement is strictly weaker (for instance it does not exclude f(n) − c log n → −∞, and when it holds for some c > 0 it holds for every larger c), so it does not express Wirsing's characterisation. The sibling declaration Erdos491.erdos_491 states the result correctly as (n ↦ f n − c·log n) =O[atTop] 1, and the docstring here claims the linked formal proof 'gives this statement', which is true only in the sense that the correct theorem implies this weaker one. The ≤ should be =.

   </details>

16. `DiophantineTuple.hasUniqueExtension_of_forall`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Wikipedia/DiophantineTuple.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/Wikipedia/DiophantineTuple.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [DiophantineTuple-hasUniqueExtension_of_forall.json](audits/FormalConjectures/Wikipedia/DiophantineTuple/DiophantineTuple-hasUniqueExtension_of_forall.json)

   The strong Diophantine quintuple conjecture: every Diophantine triple {a, b, c} has at most one extension by d > max(a, b, c), namely the regular one. Because 0 is allowed in the definition, the triple {0, 1, 3} is "Diophantine" (products plus one: 1, 1, 4). It has two extensions with d > 3: d = 8 and d = 120, since d + 1 and 3d + 1 are both squares. Hence HasUniqueExtensionOfForall is false as formalized and the open conjecture is trivially disproved. Excluding 0 from the definition repairs it.

   </details>

17. `DiophantineTuple.noIntegralDiophantineFiveTuple`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Wikipedia/DiophantineTuple.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/Wikipedia/DiophantineTuple.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [DiophantineTuple-noIntegralDiophantineFiveTuple.json](audits/FormalConjectures/Wikipedia/DiophantineTuple/DiophantineTuple-noIntegralDiophantineFiveTuple.json)

   Intended as the He–Togbé–Ziegler theorem (no Diophantine quintuple of positive integers). However, IsDiophantineTuple does not exclude 0, even though its docstring says "each element is nonzero" and IsIntegralDiophantineTuple claims to be about positive integers. Since 0·x + 1 = 1 is a square, {0, 1, 3, 8, 120} is an IsIntegralDiophantineTuple of cardinality 5 (I verified all ten products numerically). So NoIntegralDiophantineFiveTuple is false as formalized, and this "research solved" theorem is unprovable. Fix: add x ≠ 0 (or 0 < x) to the definition.

   </details>

18. `DiophantineTuple.rational_7_tuple`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Wikipedia/DiophantineTuple.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/Wikipedia/DiophantineTuple.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [DiophantineTuple-rational_7_tuple.json](audits/FormalConjectures/Wikipedia/DiophantineTuple/DiophantineTuple-rational_7_tuple.json)

   "Does there exist a rational Diophantine 7-tuple?", stated as existence. With 0 not excluded from IsDiophantineTuple, Gibbs' 6-tuple {11/192, 35/192, 155/27, 512/27, 1235/48, 180873/16} together with 0 is a 7-element "rational Diophantine tuple". I verified this numerically, since 0·x + 1 = 1. So the open question is trivially answered "yes" under this formalization. The definition must require nonzero elements, as its own docstring states.

   </details>

19. `Erdos142.erdos_142`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/142.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/ErdosProblems/142.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos142-erdos_142.json](audits/FormalConjectures/ErdosProblems/142/Erdos142-erdos_142.json)

   The intent (Erdős #142) is an asymptotic formula for r_k(N). However, `erdos_142.answer : ℕ → ℝ` does not depend on k, while the theorem is quantified over every k. The same function would have to be asymptotic to r_k for all k simultaneously. This is impossible: by the file's own API, maxCard 1 N = N, whereas r_3(N) = o(N) by Roth's theorem. So r_1 ~ answer ~ r_3 is contradictory, and the statement is provably false for every choice of answer, so it cannot capture the problem. Fix: make the answer a function of k (answer : ℕ → ℕ → ℝ) and restrict to k ≥ 3.

   </details>

20. `Erdos142.erdos_142.variants.isTheta`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/142.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/ErdosProblems/142.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos142-erdos_142-variants-isTheta.json](audits/FormalConjectures/ErdosProblems/142/Erdos142-erdos_142-variants-isTheta.json)

   This has the same defect as erdos_142. `isTheta.answer : ℕ → ℝ` is independent of k, but the statement asserts r_k(N) ≍ answer(N) for every k. With k = 1 (r_1(N) = N) and k = 3 (r_3(N) = o(N), Roth), no single function works, so the statement is provably false. The answer should depend on k (and k ≥ 3 should be assumed).

   </details>

21. `Erdos319.erdos_319`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/319.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/ErdosProblems/319.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos319-erdos_319.json](audits/FormalConjectures/ErdosProblems/319/Erdos319-erdos_319.json)

   The intent (Erdős #319) is the largest A ⊆ [N] admitting signs δ with Σ δ_n/n = 0 and no vanishing proper non-empty subsum. However, `erdos_319.answer : ℕ` is a single constant, while the theorem asserts IsGreatest {…} answer for every N. The maximum genuinely depends on N: it is 0 for N = 1 (only A = ∅ qualifies) and ≥ (1 − 1/e + o(1))N for large N (erdos_319.variants.lb). So the statement is provably false for every value of the answer. The answer should be a function of N (answer : ℕ → ℕ).

   </details>

22. `Erdos321.erdos_321`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/321.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/ErdosProblems/321.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos321-erdos_321.json](audits/FormalConjectures/ErdosProblems/321/Erdos321-erdos_321.json)

   The intent (Erdős #321) is R(N), the largest A ⊆ [N] with all subset sums of reciprocals distinct. However, `erdos_321.answer : ℕ` is a single constant, while the theorem asserts R N = answer for every N. R(N) is unbounded (R(N) ≫ N/log N by Bleicher–Erdős) and R(1) = 1, so no constant works and the statement is provably false. The answer should be a function of N.

   </details>

23. `OeisA103425.conjecture`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/OEIS/103425.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/OEIS/103425.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [OeisA103425-conjecture.json](audits/FormalConjectures/OEIS/103425/OeisA103425-conjecture.json)

   OEIS A103425 (J. Vos Post): 'This is a (3, 1, −3) weighted tribonacci sequence, cf. A102001 ... Is there an (a, b, c) weighted tribonacci sequence with a, b, c relatively prime which is prime-free?' In the cited A102001 a weighted tribonacci sequence is a specific sequence generated from the coefficients (1/(1 − ax − bx² − cx³), i.e. fixed canonical initial terms), and A103425 itself has fixed initial terms. The formal IsWeightedTribonacci a b c x only constrains the recurrence and leaves x's initial values arbitrary, so the question becomes trivial: x ≡ 0 or x ≡ 4 with (1, 1, −1) works, as the docstring's witness shows. That interpretation almost certainly misses the intended question (the canonical sequence determined by (a, b, c), or at least a non-degenerate one), whose answer is not settled by a constant sequence. So the 'research solved' status rests on a degenerate reading. Concrete discrepancy: the initial terms of x are unconstrained.

   </details>

24. `OeisA103425.conjecture.variants.nonconstant`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/OEIS/103425.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/OEIS/103425.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [OeisA103425-conjecture-variants-nonconstant.json](audits/FormalConjectures/OEIS/103425/OeisA103425-conjecture-variants-nonconstant.json)

   Same issue as OeisA103425.conjecture: the OEIS A103425 question concerns weighted tribonacci sequences in the sense of A102001 (sequences determined by (a, b, c) with canonical initial terms), but the formal version allows arbitrary initial values. Requiring x to be nonconstant does not repair this: x(n) = 4(n+1) satisfies x(n+3) = x(n+2) + x(n+1) − x(n) and is trivially prime-free. The statement is true and proved, but it does not capture the intended question.

   </details>

25. `OeisA103425.conjecture.variants.nonconstant_distinct_coeffs`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/OEIS/103425.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/OEIS/103425.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [OeisA103425-conjecture-variants-nonconstant_distinct_coeffs.json](audits/FormalConjectures/OEIS/103425/OeisA103425-conjecture-variants-nonconstant_distinct_coeffs.json)

   Same issue as OeisA103425.conjecture: with arbitrary initial values, the polynomial sequence x(n) = (n+2)² satisfies the (3, −3, 1) recurrence and is never prime, so the 'pairwise distinct coefficients, nonconstant' variant is trivial. The OEIS A103425 question (weighted tribonacci sequences as in A102001, determined by (a, b, c)) is not captured. True and proved, but not the intended question.

   </details>

26. `Erdos328.erdos_328`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/328.lean](https://github.com/google-deepmind/formal-conjectures/blob/d995ef5d306637c0a2e489c7e579647168d7df2f/FormalConjectures/ErdosProblems/328.lean)
   - **Commit:** [`d995ef5d3066`](https://github.com/google-deepmind/formal-conjectures/commit/d995ef5d306637c0a2e489c7e579647168d7df2f) (2026-11-01)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos328-erdos_328.json](audits/FormalConjectures/ErdosProblems/328/Erdos328-erdos_328.json)

   The statement ¬ ∀ C > 0, ∃ t, … is trivially provable with C = 1. Take A = {1}: sumRep A n ≤ 1 for all n, since only n = 2 is represented, once. Any partition must put 1 into some piece P i, and then sumRep (P i) 2 = 1, which is not < 1. With t = 0 the union is empty and cannot equal A. So the formal statement does not capture the content of Nešetřil–Rödl, who show the answer is no for every C, nor Erdős's C = 3, 4 results. Small C are degenerate under the ordered-pair convolution. Simply switching to ∀ C > 0, ¬ ∃ t, … with the ordered sumRep does not fix it, because that is false at C = 3. Ordered count ≤ 3 means each b ∈ A is the middle of at most one progression a < b < c in A, so colouring greedily with b opposite a gives t = 2. A faithful version should count unordered pairs a ≤ b, as in Nešetřil–Rödl Theorem 2, and state ∀ C > 0, ¬ ∃ t, …, ideally even with t depending on A. See issue #6540 and PR #7704.

   </details>

27. `Erdos918.erdos_918.variants.eq_aleph_0.parts.i`: severity 4, essentially misformalized

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/918.lean](https://github.com/google-deepmind/formal-conjectures/blob/e750f777b32aeae464c01809e0d223dd62e99fab/FormalConjectures/ErdosProblems/918.lean)
   - **Commit:** [`e750f777b32a`](https://github.com/google-deepmind/formal-conjectures/commit/e750f777b32aeae464c01809e0d223dd62e99fab) (2026-10-15)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos918-erdos_918-variants-eq_aleph_0-parts-i.json](audits/FormalConjectures/ErdosProblems/918/Erdos918-erdos_918-variants-eq_aleph_0-parts-i.json)

   This variant asserts that no graph on aleph_2 vertices with chromatic number aleph_2 has every INDUCED subgraph on aleph_1 vertices of chromatic number exactly aleph_0, and is tagged `@[category textbook]`, i.e. claimed to be a known result. The only justification in the sources (erdosproblems.com/918, crediting louisd) is for (not necessarily induced) subgraphs: an edgeless subgraph on aleph_1 vertices has chromatic number 1, so the '= aleph_0' version is trivially impossible. The file's own formalisation note concedes this argument does not carry over to induced subgraphs. For induced subgraphs the statement needs an aleph_1-set W whose induced chromatic number is finite or at least aleph_1. Under CH this follows from Erdős–Rado (aleph_2 -> (aleph_1)^2 gives an independent set or clique of size aleph_1), but without CH, aleph_2 -/-> (aleph_1)^2 is consistent (a Sierpiński-type colouring when 2^aleph_0 >= aleph_2), and then the statement appears entangled with the open main question erdos_918.parts.i. I found no source establishing the statement in ZFC, so the `textbook` label (and plausibly the provability of the statement in ZFC) is unsupported. Suggested fix: retag as open, or restrict the variant to the all-subgraphs form already stated as erdos_918.variants.eq_aleph_0_all_subgraphs.parts.i. The same concern applies to erdos_918.variants.eq_aleph_0.parts.ii.

   </details>

28. `Erdos404.erdos_404.parts.ii`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/404.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/ErdosProblems/404.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [Erdos404-erdos_404-parts-ii.json](audits/FormalConjectures/ErdosProblems/404/Erdos404-erdos_404-parts-ii.json)

   Compared against Erdős Problem #404 (erdosproblems.com/404; Erdős–Graham 1980, p. 79), which asks: "If f(a, p) is the greatest such k, how does this function behave?" The domain (`ℕ+` for `a ≥ 1`, `Nat.Primes` for prime `p`) and codomain (`ℕ∞`, allowing unbounded exponents) of `f` are correctly modeled, and the open status and `@[question value]` pattern follow upstream conventions. However, there is a discrepancy between the source's open-ended qualitative/asymptotic question ("how does this function behave?") and the formalization `(fun a p => f a p) = erdos_404.parts.ii.answer`, which asks for an exact extensional function equality for `f` rather than asymptotic or behavioral bounds.

   </details>

29. `WrittenOnTheWallII.GraphConjecture389a.conjecture389a`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/WrittenOnTheWallII/GraphConjecture389a.lean](https://github.com/google-deepmind/formal-conjectures/blob/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14/FormalConjectures/WrittenOnTheWallII/GraphConjecture389a.lean)
   - **Commit:** [`7b465cb0ddde`](https://github.com/google-deepmind/formal-conjectures/commit/7b465cb0ddde5a4b2c23aad4f2c545ce8600ae14) (2026-12-14)
   - **Model:** gemini-4-neon (medium)
   - **Audit file:** [WrittenOnTheWallII-GraphConjecture389a-conjecture389a.json](audits/FormalConjectures/WrittenOnTheWallII/GraphConjecture389a/WrittenOnTheWallII-GraphConjecture389a-conjecture389a.json)

   Matches WOWII Conjecture 389a (DeLaViña, Graffiti.pc / Written on the Wall II: for a connected graph G on n > 2 vertices, γ₂(G) ≤ |M|(q + |A₂|) - 1, where γ₂ is the 2-domination number, M is the set of vertices of modemin degree, q is the 1st quartile degree, and A₂ is the set of vertices of degree at most 2) on all invariants: kDominationNumber 2 equals γ₂(G), degreeSequenceMultiplicity G equals |M| (the multiplicity of any mode, including the smallest mode, is the maximum degree multiplicity), A2.card equals |A₂|, sortedDegree G (n / 4) equals d_{n/4}, and the ℤ coercion avoids ℕ subtraction underflow. However, the theorem adds the extra hypothesis `h4 : 4 ∣ Fintype.card α`, restricting the conjecture to graphs whose order is divisible by 4 rather than all n > 2 (motivated in the docstring by WOWII's unspecified rounding rule for d_{n/4}, with the general n > 2 cases split into the floor and ceil variants).

   </details>

30. `Erdos409.erdos_409.parts.iii`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/409.lean](https://github.com/google-deepmind/formal-conjectures/blob/e028240a61822d970c933f4656f51da025cf200b/FormalConjectures/ErdosProblems/409.lean)
   - **Commit:** [`e028240a6182`](https://github.com/google-deepmind/formal-conjectures/commit/e028240a61822d970c933f4656f51da025cf200b) (2026-11-14)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos409-erdos_409-parts-iii.json](audits/FormalConjectures/ErdosProblems/409/Erdos409-erdos_409-parts-iii.json)

   Compared against erdosproblems.com/409: 'What is the density of n which reach any fixed prime?' The natural answer is a function of p. The formal answer erdos_409.parts.iii.answer : ℝ is a single constant, asserted to be the density of the basin of every prime p. The basin of 2 is finite ({0, 1, 2}, since φ(n)+1 = 2 forces n ∈ {1, 2}), so its density is 0 and the constant must be 0. The statement thus amounts to the specific claim that every prime's basin has density 0, rather than asking for the densities. The answer should depend on p.

   </details>

31. `Erdos507.erdos_507.lower`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/507.lean](https://github.com/google-deepmind/formal-conjectures/blob/e028240a61822d970c933f4656f51da025cf200b/FormalConjectures/ErdosProblems/507.lean)
   - **Commit:** [`e028240a6182`](https://github.com/google-deepmind/formal-conjectures/commit/e028240a61822d970c933f4656f51da025cf200b) (2026-11-14)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos507-erdos_507-lower.json](audits/FormalConjectures/ErdosProblems/507/Erdos507-erdos_507-lower.json)

   Compared against erdosproblems.com/507, whose best bounds are log n/n² ≪ α(n) ≪ n^{−7/6+o(1)}. This statement asks for an answer g with log n/n² = o(g) and g ≪ α, i.e. it asserts that the KPS82 lower bound can be strictly improved. The source asks for no such thing, and the docstring ('Estimate a lower bound') does not disclose the presupposition. If α(n) ≍ log n/n² (not ruled out), the statement is false for every choice of answer. So it is an invented sub-question whose truth is not equivalent to the source problem of estimating α(n).

   </details>

32. `Erdos507.erdos_507.upper`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/507.lean](https://github.com/google-deepmind/formal-conjectures/blob/e028240a61822d970c933f4656f51da025cf200b/FormalConjectures/ErdosProblems/507.lean)
   - **Commit:** [`e028240a6182`](https://github.com/google-deepmind/formal-conjectures/commit/e028240a61822d970c933f4656f51da025cf200b) (2026-11-14)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos507-erdos_507-upper.json](audits/FormalConjectures/ErdosProblems/507/Erdos507-erdos_507-upper.json)

   Compared against erdosproblems.com/507: the best upper bound is α(n) ≪ n^{−7/6+o(1)} [CPZ24]. The statement asks for g with α ≪ g and g = o(n^{−7/6}), i.e. it asserts that the current upper bound can be improved past n^{−7/6}. That is believed true (conjecturally α ≪ n^{−2+ε}) but is a different claim from the source's 'estimate α(n)', and the docstring ('Estimate an upper bound') does not state that an improvement beyond the n^{−7/6} barrier is being asserted.

   </details>

33. `Erdos70.erdos_70.variants.omega_one`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/70.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/ErdosProblems/70.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos70-erdos_70-variants-omega_one.json](audits/FormalConjectures/ErdosProblems/70/Erdos70-erdos_70-variants-omega_one.json)

   Not from erdosproblems.com/70 (which asks only about countable β for the order type of the reals): this variant asserts, for every finite n ≥ 2, OrdinalCardinalRamsey3 𝔠.ord ω₁ n, i.e. the ordinal partition relation 2^{ℵ₀} → (ω₁, n)³ for the initial ordinal of the continuum, and is tagged 'research open, question'. Two issues. (a) It silently switches from the real order type used in erdos_70 to the well-ordered cardinal 𝔠.ord, a different relation (the docstring does mention 𝔠.ord). (b) As far as I recall, this relation is not open: the classical negative relation 2^κ ↛ (κ⁺, 4)³ of Erdős–Hajnal–Rado gives 𝔠 ↛ (ω₁, 4)³ in ZFC for κ = ℵ₀, so the universally quantified statement fails already at n = 4 (n ≤ 3 being trivial). I am citing that theorem from memory and could not check it against a source in this session, so this should be verified; if right, the declaration should be negated/retagged as solved rather than presented as an open question. The formal encoding of the relation itself is fine.

   </details>

34. `Erdos897.erdos_897.parts.i`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/897.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/ErdosProblems/897.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos897-erdos_897-parts-i.json](audits/FormalConjectures/ErdosProblems/897/Erdos897-erdos_897-parts-i.json)

   Compared against erdosproblems.com/897 (Erdős–Wirsing): for an additive f with limsup_{p,k} f(p^k)/log p^k = ∞, is limsup_n (f(n+1) − f(n))/log n = ∞? The answer is no (take f(q) = g(q) log q on prime powers with g growing slowly). The Lean statement is the negation of the universally quantified implication, with additivity on coprime positive arguments and EReal-valued limsups (no junk values). The discrepancy is in the hypothesis: the limsup over prime powers is taken along the filter atTop ⊓ 𝓟{(p,k) | p prime} on ℕ × ℕ, where atTop on the product means p → ∞ and k → ∞ simultaneously. The source's limsup_{p,k} is over all prime powers p^k → ∞ (which includes k = 1 with p → ∞, or p fixed with k → ∞). The Lean hypothesis is therefore strictly stronger than the source's for general f, making the implication weaker and its negation a stronger claim than the source's 'no'. The claim is still true, since the standard counterexample has f(p^k)/log p^k = g(p^k) → ∞ along every sequence of prime powers, so provability is unaffected; but the encoding of limsup_{p,k} is non-standard and should use e.g. the cofinite filter on prime powers.

   </details>

35. `Erdos897.erdos_897.parts.ii`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/897.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/ErdosProblems/897.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos897-erdos_897-parts-ii.json](audits/FormalConjectures/ErdosProblems/897/Erdos897-erdos_897-parts-ii.json)

   Compared against erdosproblems.com/897, second question: under the same hypothesis limsup_{p,k} f(p^k)/log p^k = ∞ for additive f, is limsup_n f(n+1)/f(n) = ∞? Also no, by the same counterexample. The Lean statement negates the universal implication with conclusion limsup (f(n+1)/f(n) : EReal) = ⊤. As in parts.i, the hypothesis takes the limsup along atTop ⊓ 𝓟{(p,k) | p prime} on ℕ × ℕ, i.e. with both p and k tending to infinity, rather than over all prime powers tending to infinity as in the source. This makes the negated statement formally stronger than the source's assertion; it remains true for the standard counterexample f(q) = g(q) log q (positive, with f(n+1)/f(n) bounded), so the resolution is unaffected, but the formulation of the hypothesis is non-standard.

   </details>

36. `FanelliMoscardelli.stability_threshold_tight`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Paper/ApproximatelyStableMatching.lean](https://github.com/google-deepmind/formal-conjectures/blob/a919f7f47b836b766f378c2b1360b28168bbdd9d/FormalConjectures/Paper/ApproximatelyStableMatching.lean)
   - **Commit:** [`a919f7f47b83`](https://github.com/google-deepmind/formal-conjectures/commit/a919f7f47b836b766f378c2b1360b28168bbdd9d) (2026-11-13)
   - **Model:** claude-fable-5-2
   - **Audit file:** [FanelliMoscardelli-stability_threshold_tight.json](audits/FormalConjectures/Paper/ApproximatelyStableMatching/FanelliMoscardelli-stability_threshold_tight.json)

   Compared against A. Fanelli and L. Moscardelli, 'Approximately Stable Matching' (ECAI 2025, doi:10.3233/FAIA251234, open-access PDF), Sections 2 and 5. Model: agents rank neighbours and themselves with rank_i(i) = δ_i + 1 (single is worst); a matching is an involution with fixed points single; {i,j} ∈ E is k-blocking at m if rank_i(m(i)) − rank_i(j) ≥ k and rank_j(m(j)) − rank_j(i) ≥ k; k ≥ 1. Roommates.CompleteProfile/partnerRank/IsKBlockingPair/IsKStable with the complete graph ⊤ reproduce this exactly (one-based ranks, self ranked n), and stabilityThreshold N is the least k ≥ 1 such that every complete profile on N agents has a k-stable matching (existence is monotone in k, so this is the threshold). Section 5: 'Theorem 1 shows existence (and convergence) for k = ⌈|N|/2⌉ ... exhaustive search on all complete graphs with up to |N| = 6 nodes ... k = ⌈|N|/2⌉ − 1 does not suffice ... We conjecture that the lower bound can be improved and that ⌈|N|/2⌉ could represent the true threshold even for larger values of |N|.' The value (N+1)/2 in ℕ is ⌈N/2⌉, correct (the ceilings are confirmed by Theorem 2's k = ⌊(n−3)/2⌋ + 1 = ⌈n/2⌉ − 1). Discrepancy: the paper's conjecture reads as 'the threshold is ⌈|N|/2⌉ for every |N|' (verified by them for |N| ≤ 6, conjectured beyond), whereas the Lean statement only asserts it for all N ≥ N₀ for some unspecified N₀ (the extra conjunct 3 ≤ N₀ is vacuous, since N₀ can always be increased). The Lean statement is therefore a priori weaker than the conjecture (it would remain true if the formula failed at finitely many N ≥ 7); a proof of the Lean statement would not settle the conjecture as stated, though a disproof would refute it. A faithful version would be ∀ N, stabilityThreshold N = (N + 1) / 2 (true for N = 0? stabilityThreshold 0 = 1 ≠ 0, so ∀ N ≥ 1).

   </details>

37. `Erdos462.erdos_462`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/462.lean](https://github.com/google-deepmind/formal-conjectures/blob/da703a5f239f734a47ede2f4e99b9ccc9e644cb5/FormalConjectures/ErdosProblems/462.lean)
   - **Commit:** [`da703a5f239f`](https://github.com/google-deepmind/formal-conjectures/commit/da703a5f239f734a47ede2f4e99b9ccc9e644cb5) (2026-11-11)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos462-erdos_462.json](audits/FormalConjectures/ErdosProblems/462/Erdos462-erdos_462.json)

   Compared against erdosproblems.com/462, which states Σ_{n<x, n not prime} p(n)/n ~ c x^{1/2}/(log x)² and then asks whether there is C > 0 with Σ_{x≤n≤x+Cx^{1/2}(log x)²} p(n)/n ≫ 1 for all large x (p(n) the least prime factor). The Lean statement transcribes the second sum literally, over all n in [x, x + C√x(log x)²], including primes. Concrete discrepancy with the likely intent: for prime n, p(n)/n = 1, so the inclusive sum is ≥ 1 as soon as the window contains a prime; the statement therefore follows from prime-gap bounds of the form p_{k+1} − p_k ≪ √p_k (log p_k)² (e.g. under RH), and becomes a question mostly about primes in short intervals. The window length C√x(log x)² is exactly the scale at which the composite-only sum from the first sentence averages Θ(1) (its density is ≈ (c/2)x^{−1/2}(log x)^{−2}), strongly suggesting Erdős meant composite n here too. The composite-only version implies the Lean statement but not conversely. The website text is itself ambiguous, so the formalisation is defensible as a literal reading, but neither the docstring nor the statement addresses the issue, and the formal problem may be strictly easier than the intended one.

   </details>

38. `Erdos601.erdos_601.variants.omega_1_omega_plus_2`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/601.lean](https://github.com/google-deepmind/formal-conjectures/blob/da703a5f239f734a47ede2f4e99b9ccc9e644cb5/FormalConjectures/ErdosProblems/601.lean)
   - **Commit:** [`da703a5f239f`](https://github.com/google-deepmind/formal-conjectures/commit/da703a5f239f734a47ede2f4e99b9ccc9e644cb5) (2026-11-11)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos601-erdos_601-variants-omega_1_omega_plus_2.json](audits/FormalConjectures/ErdosProblems/601/Erdos601-erdos_601-variants-omega_1_omega_plus_2.json)

   Compared against erdosproblems.com/601 (for which limit ordinals α must every graph on α have an infinite path or an independent set of order type α? EHM70 proved it for α < ω₁^{ω+2}; Erdős offered $250 for 'showing what happens when α = ω₁^{ω+2}'; Larson proved it for all α < 2^ℵ₀ under Martin's Axiom) and the zbMATH/MaRDI review of Baumgartner–Larson, 'A diamond example of an ordinal graph with no infinite paths', Ann. Pure Appl. Logic (1990), which states that if Jensen's ◇ holds then α ↛ (ω₁^{ω+2}, infinite path)² for all α < ω₂. As a transcription, HasPathOrIndepSetOfType (ω_1 ^ (ω+2)) is accurate (an injective ℕ-sequence with consecutive adjacencies is a one-way infinite path; the independent set must have order type ω₁^{ω+2}). The discrepancy is in its status and documentation: taking α = ω₁^{ω+2} < ω₂ in Baumgartner–Larson, ◇ (true in L) refutes the statement, while MA + 2^ℵ₀ = ℵ₂ (where ω₁^{ω+2} < 2^ℵ₀) proves it by Larson's theorem. So the statement is independent of ZFC (and of Lean's foundations), and can be neither proved nor disproved. The theorem is nonetheless tagged 'research open' and its docstring says 'Erdős conjectured the positive answer'; neither the file nor the erdosproblems page mentions the Baumgartner–Larson result. The formula is a faithful reading of the question at ω₁^{ω+2}, but the problem's actual resolution (independence) cannot be reached through this statement, and the open categorisation is misleading. The same independence affects erdos_601.variants.universal, which ◇ refutes, so that one is not provable either.

   </details>

39. `Erdos918.erdos_918.variants.all_subgraphs.parts.i`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/918.lean](https://github.com/google-deepmind/formal-conjectures/blob/da703a5f239f734a47ede2f4e99b9ccc9e644cb5/FormalConjectures/ErdosProblems/918.lean)
   - **Commit:** [`da703a5f239f`](https://github.com/google-deepmind/formal-conjectures/commit/da703a5f239f734a47ede2f4e99b9ccc9e644cb5) (2026-11-11)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos918-erdos_918-variants-all_subgraphs-parts-i.json](audits/FormalConjectures/ErdosProblems/918/Erdos918-erdos_918-variants-all_subgraphs-parts-i.json)

   Compared against erdosproblems.com/918, first question: is there a graph on ℵ₂ vertices with chromatic number ℵ₂ such that every subgraph on ℵ₁ vertices has chromatic number ≤ ℵ₀? The Lean variant asserts ∃ V : Type u, G with #V = ℵ₂, chromaticCardinal G = ℵ₂, and every subgraph H with #H.verts = ℵ₁ having chromaticCardinal ≤ ℵ₀; as the file notes, for '≤ ℵ₀' this is equivalent to the induced-subgraph version erdos_918.parts.i. As a transcription this is accurate. The discrepancy is status: the set-theory literature (surfaced in my search, e.g. as summarised in discussions of the Erdős–Hajnal problem) records that Baumgartner (1984) showed it consistent with GCH that such a graph exists, while Foreman and Laver (1988) showed, relative to a huge cardinal, that it is consistent that every graph of size and chromatic number ℵ₂ has an ℵ₁-sized subgraph of chromatic number ℵ₁. If so, the statement is independent of ZFC (and cannot be proved or refuted in Lean, assuming huge cardinals are consistent), yet it is tagged 'research open' as an ordinary yes/no question, and neither the file nor the page mentions this. I am fairly but not fully certain of these citations (I did not read the original papers). Faithful formula; status/categorisation misleading.

   </details>

40. `Erdos887.erdos_887.parts.i`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/887.lean](https://github.com/google-deepmind/formal-conjectures/blob/2f91d251c07fbbaf9435166d47c11e884a08a6cf/FormalConjectures/ErdosProblems/887.lean)
   - **Commit:** [`2f91d251c07f`](https://github.com/google-deepmind/formal-conjectures/commit/2f91d251c07fbbaf9435166d47c11e884a08a6cf) (2026-11-09)
   - **Model:** claude-fable-5-2
   - **Audit file:** [Erdos887-erdos_887-parts-i.json](audits/FormalConjectures/ErdosProblems/887/Erdos887-erdos_887-parts-i.json)

   Compared against erdosproblems.com/887: 'Is there an absolute constant K such that, for every C>0, if n is sufficiently large then n has at most K divisors in (n^{1/2}, n^{1/2}+C n^{1/4})?' The counting is right: for natural d, ⌊√n⌋ < d < ⌈√n + C n^{1/4}⌉ is equivalent to √n < d < √n + C n^{1/4}, and the quantifier order (K before C, 'eventually in n' after C) matches. The discrepancy is in the framing: the site asks a yes/no existence question, which the file states correctly as `erdos_887.parts.ii` (∃ K, …), but this declaration recasts it as a `question value` with `erdos_887.parts.i.answer : ℕ := sorry` and the statement 'the divisor count is eventually ≤ answer'. That is not a question with a determined value: if any K works then every larger K also makes the statement true (the statement does not ask for the least K, so e.g. it does not capture Erdős–Rosenfeld's 'is 4 best possible?'), and if the answer to the site's question is 'no' then the statement is false for every value of the answer and the convention of 'fill in the answer and leave the statement unchanged' cannot record the resolution. Proving the statement for some value of the answer is nevertheless equivalent to an affirmative answer to the site's question, so it is a non-standard but not misleading formulation, essentially a duplicate of parts.ii with the witness pulled out.

   </details>

41. `Green29.green_29`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/GreensOpenProblems/29.lean](https://github.com/google-deepmind/formal-conjectures/blob/7bdc4a42f24c0316f81c73b26121794b2bed96a3/FormalConjectures/GreensOpenProblems/29.lean)
   - **Commit:** [`7bdc4a42f24c`](https://github.com/google-deepmind/formal-conjectures/commit/7bdc4a42f24c0316f81c73b26121794b2bed96a3) (2026-11-02)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Green29-green_29.json](audits/FormalConjectures/GreensOpenProblems/29/Green29-green_29.json)

   Formalizes Green's Problem 29 literally: is there S ⊆ A with |S| ≫ K^{−O(1)}|A| and S⁸ ⊆ A⁴ for every K-approximate group A? It asserts the negative answer and is tagged solved, citing a counterexample A = ({−1}×H) ∪ ({1}×H) ∪ {(0,1)} in ℤ×H. I checked the counterexample. A is symmetric and contains 1. A² = {−2,…,2}×H ⊆ A ∪ (1,1)A ∪ (−1,1)A, so A is a 3-approximate group for every H. Any s = (±1, h) ∈ S has s⁸ with first coordinate ±8, outside A⁴ ⊆ {−4,…,4}×H, so S ⊆ A forces S ⊆ {(0,1)}. The counterexample is therefore valid, but it works only because of the literal containment S ⊆ A. If S may lie in A² (or anywhere, as in the known Sanders/Croot–Sisask result recorded in `green_29.variant`), then S = {0}×H has |S| ≈ |A|/2 and S⁸ ⊆ A⁴. The intended question, a polynomial-in-K version of Sanders' theorem, is untouched. So marking the problem "solved (negative)" most likely rests on a slip in the phrasing ("S ⊂ A") rather than resolving Green's problem. The formalization should either use the intended containment or note that the literal version is trivially false and the real question remains open.

   </details>

42. `Bugeaud06.problem_10_6_variant_1`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Books/BugeaudDistributionModuloOne/Problem10_6.lean](https://github.com/google-deepmind/formal-conjectures/blob/d995ef5d306637c0a2e489c7e579647168d7df2f/FormalConjectures/Books/BugeaudDistributionModuloOne/Problem10_6.lean)
   - **Commit:** [`d995ef5d3066`](https://github.com/google-deepmind/formal-conjectures/commit/d995ef5d306637c0a2e489c7e579647168d7df2f) (2026-11-01)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Bugeaud06-problem_10_6_variant_1.json](audits/FormalConjectures/Books/BugeaudDistributionModuloOne/Problem10_6/Bugeaud06-problem_10_6_variant_1.json)

   Problem 10.6 asks informally for a 'very rapidly increasing' sequence dense modulo one for every irrational ξ; Bugeaud's book text is paywalled and I compared with the file's docstring and Katz, arXiv:1607.00670. Katz describes very sparse universally densifying sequences in Corollary 4.10 and says this 'answers a question by Y. Bugeaud'. The discrepancy is that the Lean statement fixes one interpretation invented in the file, a ratio floor m_{n+1}/m_n≥1+c/log n, which the source does not state. The file itself admits several inequivalent readings. A proof of this implies a positive answer to the informal question, but its 'research open' status applies only to this reading, and the source question may be regarded as answered. A reasonable but non-canonical formalization.

   </details>

43. `Equidistribution.isAccumulationPoint_three_halves_pow`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/Books/UniformDistributionOfSequences/Equidistribution.lean](https://github.com/google-deepmind/formal-conjectures/blob/d995ef5d306637c0a2e489c7e579647168d7df2f/FormalConjectures/Books/UniformDistributionOfSequences/Equidistribution.lean)
   - **Commit:** [`d995ef5d3066`](https://github.com/google-deepmind/formal-conjectures/commit/d995ef5d306637c0a2e489c7e579647168d7df2f) (2026-11-01)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Equidistribution-isAccumulationPoint_three_halves_pow.json](audits/FormalConjectures/Books/UniformDistributionOfSequences/Equidistribution/Equidistribution-isAccumulationPoint_three_halves_pow.json)

   The docstring says 'Find an accumulation point of (3/2)ⁿ mod 1', research open, @[question value]. The format follows the value-question convention of upstream issue #6690 (def ….answer := sorry). Discrepancy: the statement is closed with no new mathematics by answer := Classical.choose of the file's own test theorem isAccumulationPoint_three_halves_pow_exists, and by the _infinite theorem it is satisfied by infinitely many values, so it does not pin down the explicit point the question wants. Upstream has treated statements closable by a degenerate or self-referential answer as misformalizations: #4977 (Erdős 40, answer closed by ∅, fixed), and #4923 lists reflexive answers for Erdős 422, 539 and 789 as open items. I could not find the source of the 'find' phrasing in the quoted Kuipers-Niederreiter text.

   </details>

44. `Erdos1000.erdos_1000`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/1000.lean](https://github.com/google-deepmind/formal-conjectures/blob/d995ef5d306637c0a2e489c7e579647168d7df2f/FormalConjectures/ErdosProblems/1000.lean)
   - **Commit:** [`d995ef5d3066`](https://github.com/google-deepmind/formal-conjectures/commit/d995ef5d306637c0a2e489c7e579647168d7df2f) (2026-11-01)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos1000-erdos_1000.json](audits/FormalConjectures/ErdosProblems/1000/Erdos1000-erdos_1000.json)

   Compared with erdosproblems.com/1000, whose definition is that m/n_k 'does not have denominator n_j for j<k when written in lowest form; equivalently, n_k/(m,n_k)≠n_j'. Discrepancy: phiSeq instead requires n_k/(m,n_k) ∤ n_j, and the docstring states this divisibility as the page's equivalent form. These differ: for A={2,3,6} at n_k=6, m=6 has reduced denominator 1, which divides 2 but is not in A, so it counts on the page but not in Lean. Lean's count is therefore at most the page's, so a sequence with average →0 under the page's definition also works here, but not conversely a priori. The divisibility form is plausibly Cassels' intended 'new fractions' notion, but I could not read [Ca50b] or [Ha]. The rest (strictly increasing positive sequence, Cesàro average →0, existence claim) matches.

   </details>

45. `Erdos108.erdos_108`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/108.lean](https://github.com/google-deepmind/formal-conjectures/blob/d995ef5d306637c0a2e489c7e579647168d7df2f/FormalConjectures/ErdosProblems/108.lean)
   - **Commit:** [`d995ef5d3066`](https://github.com/google-deepmind/formal-conjectures/commit/d995ef5d306637c0a2e489c7e579647168d7df2f) (2026-11-01)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos108-erdos_108.json](audits/FormalConjectures/ErdosProblems/108/Erdos108-erdos_108.json)

   The encoding faithfully transcribes the question on erdosproblems.com/108: for all r ≥ 4 and k ≥ 2 there is a finite f such that every graph with χ ≥ f has a subgraph with girth ≥ r and χ ≥ k. Mathlib's girth is ℕ∞-valued with acyclic = ⊤, and graphs of infinite chromatic number reduce to the finite case by de Bruijn–Erdős. However, the page now reports that the answer is negative for r ≥ 5. There are triangle-free graphs of arbitrarily large chromatic number all of whose C4-free subgraphs are 3-colourable, so f(k,r) is finite iff r ≤ 4 or k ∈ {1,2}. The universally quantified statement is therefore false (for example r = 5, k = 4) but is tagged `research open` and stated affirmatively. It should be negated and recategorised as solved, with the true r = 4 case (Rödl) given as a separate variant, as the file's TODO already suggests.

   </details>

46. `Erdos143.erdos_143.parts.ii`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/143.lean](https://github.com/google-deepmind/formal-conjectures/blob/d995ef5d306637c0a2e489c7e579647168d7df2f/FormalConjectures/ErdosProblems/143.lean)
   - **Commit:** [`d995ef5d3066`](https://github.com/google-deepmind/formal-conjectures/commit/d995ef5d306637c0a2e489c7e579647168d7df2f) (2026-11-01)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos143-erdos_143-parts-ii.json](audits/FormalConjectures/ErdosProblems/143/Erdos143-erdos_143-parts-ii.json)

   Encodes the first question on the page, Σ_{x∈A} 1/(x log x) < ∞ for every well-separated A, in the affirmative and tagged `research open`. erdosproblems.com/143 now reports a formalised negative answer: some such A has Σ 1/(x log x) = ∞. The Lean statement is therefore false. It should be negated and recategorised as solved, ideally citing the formal counterexample.

   </details>

47. `Erdos29.erdos_29`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/29.lean](https://github.com/google-deepmind/formal-conjectures/blob/b6939a3a0d89e5f999fa8c6483a6ef646c1e2923/FormalConjectures/ErdosProblems/29.lean)
   - **Commit:** [`b6939a3a0d89`](https://github.com/google-deepmind/formal-conjectures/commit/b6939a3a0d89e5f999fa8c6483a6ef646c1e2923) (2026-10-30)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos29-erdos_29.json](audits/FormalConjectures/ErdosProblems/29/Erdos29-erdos_29.json)

   Compared against erdosproblems.com/29: is there an EXPLICIT construction of A ⊆ ℕ with A + A = ℕ and 1_A∗1_A(n) = o(n^ε) for every ε > 0? The page stresses that existence was already proved by Erdős probabilistically and that this problem asks for a constructive solution. The Lean statement asserts only existence, ∃ A, A + A = univ ∧ ∀ ε > 0, sumRep =o n^ε, so it omits the explicitness that is the content of the question; a non-constructive proof would establish it without solving the problem. The docstring acknowledges this. The discrepancy does not change truth value, since JPSZ24 gives an explicit set, and explicitness is hard to state formally, so this is not a misformalization of provability, but the formal statement is strictly weaker than the question asked.

   </details>

48. `Erdos42.erdos_42.variants.constructive`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/42.lean](https://github.com/google-deepmind/formal-conjectures/blob/b6939a3a0d89e5f999fa8c6483a6ef646c1e2923/FormalConjectures/ErdosProblems/42.lean)
   - **Commit:** [`b6939a3a0d89`](https://github.com/google-deepmind/formal-conjectures/commit/b6939a3a0d89e5f999fa8c6483a6ef646c1e2923) (2026-10-30)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos42-erdos_42-variants-constructive.json](audits/FormalConjectures/ErdosProblems/42/Erdos42-erdos_42-variants-constructive.json)

   Compared against erdosproblems.com/42, which has no constructive claim. The docstring promises 'explicit bounds' and a 'constructive function f', but the statement is ∃ f : ℕ → ℕ with the implication for N ≥ f(M). Lean's ∃ is non-constructive, and this is logically equivalent to `erdos_42`: take f(M) from each eventual threshold. So the formal statement does not capture what the docstring advertises; nothing about explicitness is encoded. The statement is true whenever the main one is, so provability is unaffected, but it is not a distinct variant as documented.

   </details>

49. `Erdos923.erdos_923`: severity 3, edge cases or discrepancies, but still equivalent

   <details>
   <summary>Details</summary>

   - **File:** [FormalConjectures/ErdosProblems/923.lean](https://github.com/google-deepmind/formal-conjectures/blob/e750f777b32aeae464c01809e0d223dd62e99fab/FormalConjectures/ErdosProblems/923.lean)
   - **Commit:** [`e750f777b32a`](https://github.com/google-deepmind/formal-conjectures/commit/e750f777b32aeae464c01809e0d223dd62e99fab) (2026-10-15)
   - **Model:** claude-opus-5-5
   - **Audit file:** [Erdos923-erdos_923.json](audits/FormalConjectures/ErdosProblems/923/Erdos923-erdos_923.json)

   Compared against erdosproblems.com/923: 'Is it true that, for every k, there is some f(k) such that if G has chromatic number >= f(k) then G contains a triangle-free subgraph with chromatic number >= k?' (yes, Rödl [Ro77]). In the statement, the source's k is `n` and f(k) is `k`, and the quantifiers are `∀ (V : Type*) (n : ℕ), ∃ k, ∀ G : SimpleGraph V, ...`: the threshold may depend on the vertex type V, whereas in the source f(k) is a single function uniform over all graphs. For finite V the statement is vacuous (take k > |V|, since `chromaticNumber : ℕ∞` is at most |V|). The formulation is still equivalent to the intended one: taking V = ℕ forces one threshold for all finite graphs (each embeds with isolated padding), and by de Bruijn–Erdős a graph on any V with χ >= that finite threshold has a finite subgraph with the same property, so the V = ℕ threshold works universally. Because equivalence needs this argument and the quantifier order differs from every usual formulation, I rate it 3. Suggested fix: move `∃ k` before `∀ V`, i.e. `∀ n, ∃ k, ∀ (V : Type*) (G : SimpleGraph V), ...`, which matches the source and is still what Rödl's theorem gives.

   </details>
