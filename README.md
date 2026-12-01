# Correcting Klanderman et al.'s isolated-top transfer-system conjecture via DeMark et al.'s tulip theorem

**Authors:** Haobo Ma, Wenlin Zhang

Conjecture 4.2 of Klanderman, Lewis, Monson, Shibata and Van Niel, in Characterizing Transfer Systems for Non-Abelian Groups, arXiv:2511.13439v2, Section 4, printed page 15, receives an explicit correction by an elementary derivation from DeMark et al.’s tulip theorem (arXiv:2604.00335v1, 1 April 2026, Proposition 3.17) and the hull theorem of Mazur et al. (2024, Proposition 2.14). Under the conjecture’s two-component hypothesis with isolated top, the transfer system is non-LSP precisely when the group order is composite, and its ordinary generated extension is compatible precisely when the original system is saturated. The non-LSP classification needs only top isolation, not two components; under the original hypotheses, all compatible partners form the lattice of conjugation-invariant order ideals of proper subgroups. On Q8, the system consisting of identities and e to H for every proper subgroup H violates compatibility: the generated extension omits {±1} to <i>. The classification also identifies the least compatible extension containing e to G and separates ordinary transfer generation from compatibility closure.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24413790](https://doi.org/10.5281/zenodo.24413790)
- Concept DOI: [https://doi.org/10.5281/zenodo.24413789](https://doi.org/10.5281/zenodo.24413789)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [klanderman-conjecture-4-2](https://mathesis-omega-research.apps.chrono-ai.fun/papers/klanderman-conjecture-4-2?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Correcting Klanderman et al.'s isolated-top transfer-system conjecture via DeMark et al.'s tulip theorem. Mathesis, version 2. https://doi.org/10.5281/zenodo.24413790

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/8acba483bc80695fef00c6b8c491e2ae16d5145f/D5/S3/FiniteGroups/KlandermanConjecture42Refutation.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/8acba483bc80695fef00c6b8c491e2ae16d5145f/D5/S3/FiniteGroups/KlandermanConjecture42Refutation.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/8acba483bc80695fef00c6b8c491e2ae16d5145f/D5/S3/FiniteGroups/KlandermanConjecture42Refutation.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/8acba483bc80695fef00c6b8c491e2ae16d5145f/D5/S3/FiniteGroups/KlandermanConjecture42Refutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
