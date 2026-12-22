# Call Surfaces and Unavoidable Jumps

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Call_Surfaces_and_Unavoidable_Jumps.pdf) · [LaTeX source](Call_Surfaces_and_Unavoidable_Jumps.tex)

A full call surface determines how much squared jump variation every calibrated martingale must incur. One can compute the minimum by integrating calendar spreads over the gaps in the contemporaneous price distributions.

The paper studies three related entries in the [earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md). D1, D4 and D5 are survey labels.

| Question | Conclusion |
| --- | --- |
| D1 · Does a continuous martingale fit the surface? | Theorem 1.1 gives an exact test and the minimum expected jump costs for all powers at least two. |
| D5 · When does a local volatility model exist? | Theorem 1.2 and Corollary 4.3 distinguish ordinary variance from continuous variance on a singular clock. |
| D4 · Is local variance identified when jumps are allowed? | In general it is not. Theorem 5.1 specifies all feasible state-dependent continuous rates under the density, moment and growth assumptions of Section 5. |

The first two results allow weakly continuous marginals with finite first moments, increasing in convex order. They use [Lowther's existence theorem](https://arxiv.org/abs/0808.2319) and [his description of almost-continuous martingales](https://arxiv.org/abs/0801.0330). The last result uses a decomposition into symmetric jump contributions and the [nonlocal superposition principle](https://arxiv.org/abs/1910.11022).

The input is a continuum of strikes and maturities. A finite quote grid alone does not supply that input.

## Build

Run `latexmk -pdf Call_Surfaces_and_Unavoidable_Jumps.tex` with a current TeX Live installation. The bibliography is included in the source.

