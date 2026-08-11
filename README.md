# A 67.3137630699% lower bound for simple zeros of the Riemann zeta function

This repository proves and reproducibly verifies

$$
\liminf_{T\to\infty}\frac{N_0^s(T,2T)}{N(T,2T)}
\;\ge\; 0.673137630699\ldots \;>\; \frac{420711}{625000},
$$

where $N(T,2T)$ counts nontrivial zeros with multiplicity and $N_0^s(T,2T)$
counts simple zeros on the critical line.

**[Paper (PDF)](paper/main.pdf)** · [LaTeX source](paper/main.tex) ·
[Proof outline](docs/proof.md) · [Verifier docs](docs/verifier.md) ·
[Provenance](docs/provenance.md)

## Results

| Result | Bound |
| --- | ---: |
| Anthropic Theorem D (`anthropics/zeta-23-lean`) | 0.672500703679… |
| `ainta/zeta-simple-zeros` (7-point stability refinement) | 0.673008527927… |
| **This repository** | **0.673137630699…** |

Certificate-class ceiling (marked-configuration law in the Lean artifact):
0.681828687464…

## The three new ingredients

1. **A re-optimized window.** The Montgomery–Taylor profile
   $v_*(s)=\cos(\sqrt2 s)$ is replaced by a rational 7-term cosine polynomial
   (exact coefficients in [`src/zeta_ext/design.py`](src/zeta_ext/design.py)).
   It gives up $4.4\cdot10^{-5}$ of the prime-side functional $H(v)$ but
   pushes the overlap kernel's early zeros so that the cheapest
   near-annihilating gap configurations lengthen by ~10%, raising the
   certifiable window constant by ~34%.
2. **A position-weighted seven-point inequality.** With $w=k_v^2$, pressure
   $1/2300$, and reflection-symmetric rational pair weights whose span
   capacities all equal 2 exactly:
   $F(g_1..g_6)\ge 1/200$ for all nonnegative gaps — certified by exhaustive
   interval subdivision (1,000,984 nodes).
3. **A sharp square-root tail for the block defect.**
   $\mathrm{tr}\,\Psi(G)\ge h(E)$ with $h(E)=E$ for $E\le1$ and
   $h(E)=2\sqrt E-1$ for $E\ge1$ (sharp), replacing the unit cap of the
   previous argument and letting blocks run to $m=257$ points.

The exact deduction (paper §5) then gives, with $A=\tfrac{251}{200}$,
$R=2\sqrt A-1$, $\eta=R/A$:

$$
\frac SN\;\ge\;\frac{257\,H_{\mathrm{cert}}-\eta\,\tfrac{3}{1150}\cdot 256}{257-R}
= 0.6731376306993446\ldots
$$

## Verify it yourself

Python ≥ 3.10. The single dependency (`python-flint`, which ships Arb) is
pinned exactly so the recorded table hashes reproduce.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e .

zeta-673137-verify fast              # window bounds, H(v), final arithmetic (~1 min)
zeta-673137-verify main --workers 8  # main certificate F >= 1/200 (~2-4 min on 8 cores)
zeta-673137-verify gate              # reproduce ainta's 7-point certificate (correctness gate)
python -m unittest discover -s tests -v
```

Recorded runs are in [`certificates/`](certificates/).

## Trust base

- **Imported analytic inputs** (explicit formula, Gabor trace asymptotics for
  arbitrary admissible windows, tail bounds, Gram-entry asymptotics) come from
  the Anthropic paper and its Lean artifact, exactly as in
  `ainta/zeta-simple-zeros`; the stability rank–trace machinery comes from
  that repository and was independently audited twice (see
  [docs/provenance.md](docs/provenance.md)).
- **All new finite claims** are certified by interval arithmetic in this
  repository. Floating-point optimization was used only for *discovery*; the
  interval certificates are the decision procedure.
- The verifier reproduces the previous record's seven-point certificate
  end-to-end as a correctness gate before certifying anything new.

## Status

Research draft produced by a coordinated multi-model session
(Claude Fable, GPT-5.6 Sol, Grok — see [docs/provenance.md](docs/provenance.md))
on 2026-08-11. Independent verification and peer review are welcome; the
natural next step is a Lean port of Lemma 3 (the square-root profile) and the
deduction.

A second campaign the same day ([docs/campaign-2.md](docs/campaign-2.md))
proved this bound is near-optimal within its method family (gap-horizon
transfer-operator certificates cap at ≈0.6734; pure pair-energy methods at
0.674826; unconditional sieve input cannot open bandwidth λ>1), and reduced
the route to 0.675+ to a single open lemma — the off-line pair bridge
composition — with strong certified evidence and exact counterexamples
delimiting its proof.

## License

MIT
