# Compact representations of changing pair effects

14 December 2026 · [Brief in English](brief/advisor-en.pdf) · [Доклад на русском](brief/advisor-ru.pdf) · [21 model configurations](brief/models-21.csv) · [Research record](../../.scratch/landscape/overnight.md)

## For the advisor

Six tanh units with 91 real parameters removed 53.2% of the squared error from assuming that each pair effect is constant across backgrounds. A sparse Walsh polynomial with the same number of coefficients removed 45.6%. Randomizing signs of order three and above while preserving every coefficient magnitude reversed their ordering on 99 of 99 synthetic controls at both iteration limits. The controls also change the response distribution. This result is conditional on one transformed brightness measurement across a complete 13-bit cube.

A larger two-hidden-layer network did better on the contrasts. For recovery of interpretable components, repeated fits need separate checks against known truth. A mathematical example in the [research record](../../.scratch/landscape/overnight.md) gives exponential growth for an explicit Walsh list while the target has a short exact expression. The learning experiment shows how difficult it can be to find that expression.

## Where the numbers come from

| Question | Results | Code |
| --- | --- | --- |
| Which models predict changes in pair effects? | [Initial 18](models/summary.csv) · [paired differences](models/primary.csv) · [validation attempts](models/trials.csv) · [eight archived fits per direction](../contrast-results/trials.csv) | [Models](../overnight-models.ipynb) |
| Could a single flexible response curve or a tensor train suffice? | [Three added configurations and optimization checks](alternatives/summary.csv) · [split-level scores](alternatives/by-seed.csv) | [Alternatives](../overnight-alternatives.ipynb) |
| Are the coefficient magnitudes enough to explain the advantage? | [400 steps](signs/results.md) · [2,000 steps](signs-long/results.md) · [paired figure](signs-long/sensitivity.pdf) | [Signs](../overnight-signs.ipynb) · [larger budget](../overnight-signs-long.ipynb) |
| Are the six contributions reproducible? | [Results](recovery/README.md) · [Protocol](recovery/protocol.md) · [medians](recovery/summary.csv) · [split-level scores](recovery/by-split.csv) · [removing main effects](recovery/interaction-plan.md) | [Recovery](../overnight-recovery.ipynb) |
| When does fixed width work? | [Results](scaling/results.md) · [exact cost](scaling/tables/capacity.csv) · [model selections](scaling/tables/chosen.csv) | [Scaling](../overnight-scaling.ipynb) |
| How are the slides and combined table made? | [Saved inputs and outputs](brief/manifest.json) | [Report](../overnight-report.ipynb) |

## Reading the combined table

- Each row is a configuration. Several rows share a family. T is a sum of tanh units, W counts nonconstant Walsh terms selected by orthogonal matching pursuit, Q2 is quadratic least squares, and global fits one tanh on a quadratic score. GlobalSpline learns a spline instead. TT2 and TT4 are tensor trains in the observed coordinate order. KRR is Gaussian kernel ridge.
- The main columns use the 400-iteration cap for L-BFGS-B. The suffix 2000 denotes a separate sensitivity run for ten configurations. The other learners use their [own settings](models/grids.json). A missing value indicates an inapplicable count or a comparison that was not run. The older fits do not have per-model training times. A cap count is the number of selected L-BFGS-B fits reaching an iteration limit, out of ten. Neural references trained by Adam use a fixed number of updates.
- The primary score uses all fully held-out four-corner faces for each pair. The observed and predicted alternating contrasts are divided by four and centered separately within each pair and direction. Add the squared errors and observed sums of squares from both directions before computing one minus their ratio. The third-order score uses eight-corner faces without centering. R² uses the out-of-fold predictions on all 8,192 rows. Reported ranges describe five dependent partitions of one dataset.
- Size counts include redundant scalar coefficients. Compact models use float64. Walsh storage adds packed support bits. KRR adds training supports. Neural storage sums state tensors, including fixed ones. Tree storage uses the serialization reported in the representation column. These values depend on encoding, exclude the shared normalization and do not estimate peak memory.
- The measured sign controls change signs of order three and above. The separate synthetic scaling controls change all nonconstant signs within groups. The latter compare model families under two specified validation rules. The full-cube oracle counts the best explicit Walsh terms irrespective of degree. The fitted synthetic OMP comparator is restricted to degrees one and two.

## Reproduce from the project root

Use the [project environment and source workbook](../../REPRODUCE.md). These commands read the finished blocks and verify or regenerate summaries. The notebooks describe how to use a new directory and deadline for a new fit. Keep the [earlier series](../comparison-results/) separate.

```sh
make run NOTEBOOK=Landscape_research/overnight-models.ipynb
make run NOTEBOOK=Landscape_research/overnight-alternatives.ipynb
make run NOTEBOOK=Landscape_research/overnight-signs.ipynb
make run NOTEBOOK=Landscape_research/overnight-signs-long.ipynb
make run NOTEBOOK=Landscape_research/overnight-scaling.ipynb
make run NOTEBOOK=Landscape_research/overnight-recovery.ipynb
make run NOTEBOOK=Landscape_research/overnight-report.ipynb
```

Each notebook checks its saved research records. See [verification](../../REPRODUCE.md).
