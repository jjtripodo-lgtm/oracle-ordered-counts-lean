# Two count windows determine a hidden Markov generator

[Paper on Hexagon](https://hexagonmath.org/2612.07267v1) · [Palomar registration](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-25-000050&version=1) · [Registered source](https://github.com/jjtripodo-lgtm/oracle-ordered-counts-lean/tree/7bf9b02be50bbac993e99536feaf3207fd12e96a)

Palomar registered 7 Lean declarations at commit `7bf9b02be50b`. See [comparator.json](https://github.com/jjtripodo-lgtm/oracle-ordered-counts-lean/blob/7bf9b02be50bbac993e99536feaf3207fd12e96a/comparator.json) for the exact theorem names.

## Formal statements

Seven named Challenge declarations cover the literal homogeneous full-count inverse, stationary-switch full-count inverse, nonstationary downstream full-count inverse, exact finite ordinary-count law comparison, and their three finite-count microscopic conclusions. The known size bound is N. Positive window durations agree between compared models. The finite results use Fin-indexed hidden states and the explicit order cutoff M₂(N) = 2N²−1+4N²(4N²−1)(N−1). All reporter/path/count definitions are literal canonical uniformization, not abstract inverse assumptions.

Pinned Lean 4.36.0 and Mathlib fc4f59e577feb1a4956671bc04ac18aaaf8cd842. Source modules retain the independently replayed proof bodies; only modern public-module import headers (and elimination of duplicate declarations from the ModelCombined module) are adjusted. The Challenge deliberately has seven statement-only holes; Solution must have none. Build and protected Comparator are separate gates:

```sh
sha256sum -c SHA256SUMS
lake build Solution --wfail --fail-fast
lake build Challenge
lake comparator --config comparator.json
```

Run the protected Comparator on a host that permits its standard network sandbox.

## Scope of the written proof

The general multi-factor analytic bound, finite factorial-moment form, statistical minimax/sample complexity, EPR consequences and negative examples in the paper remain written-proof claims outside the protected targets.
