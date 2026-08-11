# Verifier documentation

## What is proved by machine

1. `zeta-673137-verify fast`
   - min/max of the window v on [−1/2,1/2] via 8192-cell interval evaluation
     (Arb, 192-bit): 3/4 ≤ v ≤ 1.
   - H(v) ≥ 672457/10⁶ via closed forms (all reducible to sinc = sin z / z at
     exact arguments; see `zeta_ext/h0_cert.py` docstring for the derivation
     of the |s−t| double integral).
   - The final deduction arithmetic (A, R = 2√A−1, η, bound ≥ 420711/625000)
     in 192-bit ball arithmetic.
2. `zeta-673137-verify main`
   - The 6-gap inequality F ≥ 1/200 (paper §4) for ALL nonnegative gaps, by
     exhaustive subdivision. Recorded run: 1,000,984 nodes, grid 1/4000.
3. `zeta-673137-verify gate`
   - Reproduces the previous record's 7-point certificate
     (`ainta/zeta-simple-zeros`, F₆ ≥ 19/5000) with this code base:
     707,797 nodes, verified. This is the correctness gate: same search
     structure, tables built through an independent evaluation path.

## Enclosure strategy

- Kernel: K_v(x) = Σⱼ cⱼ·S(ωⱼ, 2πx), S(w,c) = (sinc((w−c)/2)+sinc((w+c)/2))/2,
  entire. Values use flint's native `sinc` intersected with a rigorous
  alternating-series evaluation; first/second derivatives use the series
  (|z| ≤ 0.75, 24 terms, explicit tail bound ≤ 2× first omitted term)
  intersected with the closed forms away from z = 0. This handles the
  removable singularities of the derivative formulas at integer x (absent
  for the Montgomery–Taylor kernel, present for the perturbed window).
- Tables: per-cell rigorous lower bounds for w = (K/K(0))² and for w″ on the
  grid, combined by an O(1) sparse-table range-minimum structure.
  All floating-point combination steps are outward-rounded binary64
  (`nextafter` after every add/mul), as in the ainta verifier.
- Search: depth-first subdivision of 6-dimensional cell boxes with three
  pruners: (i) pressure cutoff (p·Σg ≥ target), (ii) interval lower bound
  from the tables, (iii) a convex tangent bound — when the weighted Hessian
  lower bound is certified positive definite (float LDL heuristic re-proved
  in Arb), a first-order Taylor bound at the box center certifies the box.
  A box that reaches single-cell width uncertified raises an error (the
  verifier fails closed).
- Parallelism: initial boxes are partitioned round-robin across worker
  processes; every worker re-verifies its shard independently; table hashes
  are checked identical across workers. Table construction is also
  parallelized by cell ranges. Sharding does not change what is proved —
  the shards partition the initial cover.

## Trust base

- python-flint 0.9.0 (pinned; ships Arb) for ball arithmetic.
- IEEE-754 binary64 with `math.nextafter` outward rounding for table
  combination.
- The Python interpreter and this code (~1100 lines; `src/zeta_ext/`).
- No floating-point optimization result is part of the proof.

## Reproducibility

The recorded runs in `certificates/` include SHA-256 hashes of the exact
binary64 tables. These are reproducible under the pinned python-flint;
the previous record's repository left its dependency unpinned, which is why
its committed auxiliary hash drifts under 0.9.0 (its certificate still
verifies; the drift is packaging, not mathematics — we pin to avoid this).

## Hardening re-verification (no tangent pruning)

`certificates/weighted-p1-grid4000-no-tangent.txt` records a second,
independent certification of F ≥ 1/200 with the convex-tangent pruner
disabled (`use_tangent=False`): 40,511,110 nodes of pure interval
subdivision. In this mode the proof uses only the per-cell lower-bound
tables for w, a code path fully exercised by the correctness gate; an error
in the derivative enclosures could then only cause a false *failure*. Both
runs share identical table hashes.
