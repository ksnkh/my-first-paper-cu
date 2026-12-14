# Can short sums encode many interactions?

[Data source](calibration-source-check.md) · [Initial notebook](../../Landscape_research/compact-epistasis.ipynb) · [Exact capacity results](../../Landscape_research/compactness-results/capacity.csv)

For an input of length L, a sum of M tanh functions of weighted inputs uses M(L + 2) + 1 numbers. With a fixed M the cost of evaluating this scalar response is linear in L. The key questions are whether the required width stays small at fixed accuracy and whether the fitted functions are individually recoverable.

The first exploratory calculation gave one arbitrary function of a signed count per disjoint group, optimized over orientations and partitions of the measured 13-position cube. For 13 nonconstant real degrees of freedom the best fit explained 78.85% of full-cube variance. The best 13 nonconstant Walsh terms explained 88.89%. These are in-sample approximation bounds. The subsequent [held-out comparison](held-out-contrasts.md) allowed overlapping projections and unequal weights.

The [scaling protocol](../../Landscape_research/overnight-results/scaling/protocol.md) specifies tests with growing active width. The [full derivation](overnight.md#a-precise-exponential-result-for-the-advisor) describes a separate periodic example requiring exponentially many explicitly listed Walsh terms. Other factorizations can also be compact.
