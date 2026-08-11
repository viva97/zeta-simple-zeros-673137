# Provenance

This result was produced on 2026-08-11 in a single coordinated session:
Claude Fable (Anthropic) as orchestrator, dispatching specialized agents over
the Honeybee agent control plane, in response to Tormod Haugland's request to
improve the bound of `ainta/zeta-simple-zeros`.

## Lanes and what each contributed

| Agent | Model | Contribution |
| --- | --- | --- |
| zeta-audit | GPT-5.6 Sol (xhigh) | Independent soundness audit of the ainta stability argument: stability rank–trace lemma, Gram interface, pinching, bookkeeping — all SOUND; flagged a reproducibility hash drift from the unpinned dependency (fixed here by pinning). |
| zeta-design | GPT-5.6 Sol (ultra) | The sharp √-tail block profile with proof; the general position-weighted accounting and its exact final-bound formula; the ε(s,p) landscape; exhaustive zero-tuple enumeration used to validate/falsify candidate targets; the final rational design. |
| zeta-variational | Claude Fable | The kernel lever: perturbing the Montgomery–Taylor profile trades 2nd-order H-loss for 1st-order defect gain; produced the 7-term window family and the pressure retuning. Its original target (53/10000) was falsified by the design lane's enumeration and corrected to the certified design. |
| zeta-landscape | Grok | Independent float landscape of window-size/pressure minima; cross-validated the design lane's grids; characterized the lattice extremal configurations. |
| zeta-ideas2 | GPT-5.6 Sol (xhigh) | Structural analysis: identified the exact certificate-class ceiling p₂₅₆ = 0.68182868746… (marked {1,2} 256-periodic law in the Lean artifact); killed the c≠2, bootstrap, and nearest-neighbor routes; mapped the research-grade routes toward 0.675+. |
| orchestrator | Claude Fable | Problem decomposition; independent re-derivation of every load-bearing lemma; the generalized interval verifier (`src/zeta_ext/`), its correctness gate against the previous record's certificate, and the final certification runs; this write-up. |

(A Kimi K3 lane was planned but its credentials had expired.)

## Method notes

- Floating-point search was used only for discovery. Two lessons that shaped
  the final design: naive multistart minimization systematically
  *overestimates* the minima of these functionals (the true minimizers are
  lattice configurations with all pair sums near kernel zeros), and even
  curated enumeration can miss configurations — one candidate target was
  falsified this way. The interval certificates are the only decision
  procedure trusted here.
- The verifier reproduces the previous record's certificate end-to-end
  (same node-level search, independent enclosure path) before certifying
  anything new.
- The imported analytic inputs are exactly those of the Anthropic paper and
  Lean artifact, as in `ainta/zeta-simple-zeros`.

## References

- Anthropic research article: https://www.anthropic.com/research/riemann-zeta
- Anthropic paper: https://www-cdn.anthropic.com/564f962e60643842f5fcb4a17c9dbc8f608f1c37.pdf
- Lean 4 artifact: https://github.com/anthropics/zeta-23-lean
- Previous record: https://github.com/ainta/zeta-simple-zeros
