# Does the advantage repeat?

14 December 2026 · [Research record](../../.scratch/landscape/additional.md) · [Previous work](../overnight-results/README.md)

**For a short meeting** · [Три слайда](brief/update/advisor-ru.pdf) · [Three-slide update](brief/update/advisor-en.pdf)

**Full briefing** · [Полный доклад](brief/advisor-ru.pdf) · [English slides](brief/advisor-en.pdf) · [Comparison of 21 configurations](brief/transfer-21.csv)

## How to read the table

Each value is the average, over five overlapping partitions, of the fraction of squared error removed when predicting centered pair effects relative to a constant effect per pair. Larger is better. The five partitions share one underlying system. The first, frozen and calibrated columns use predictions fitted on trial 1. Only the refit column uses models trained on trial 2.

| Column | Evaluation | Tanh minus Walsh |
| --- | --- | ---: |
| first | Earlier trial 1 predictions on trial 1 | +0.0751 |
| frozen | Unchanged trial 1 predictions on the same held-out inputs in trial 2 | +0.0594 |
| calibrated | Same predictions adjusted using means and standard deviations of both trials on training rows | +0.0676 |
| refit | Same model configurations selected and scored within trial 2 | +0.0679 |

The table shows 21 model configurations. The complete [trial results](replication/summary.csv) add a separate 2,000-iteration T6 fit. The original model code, column definitions and training budgets are described in the [earlier index](../overnight-results/README.md). The [primary difference](replication/primary.csv) is the frozen comparison. All ten selected T6 solutions reached the 400-iteration limit in both trials. The comparison is conditional on the training recipes.

## Analyses

- [Second measurement](reference/README.md) · [Notebook](../additional-replication.ipynb) · [Paired results](replication/paired.csv) · [All validation attempts](replication/trials.csv) · [Manifest](replication/manifest.json)
- [Rank-matched controls](marginals/results.md) · [Notebook](../additional-marginals.ipynb) · [Paired changes](marginals/paired-change.csv) · [Figure](marginals/sensitivity.pdf)
- [Distant inputs](distance/results.md) · [Notebook](../additional-distance.ipynb) · [Identical test faces](distance/matched.csv) · [Figure](distance/distance-en.pdf)
- [Exploratory joint transfer](joint/paired.csv) · [Notebook](../additional-joint.ipynb) · [All five models](joint/summary.csv) · [Manifest](joint/manifest.json)
- [Briefing generator](../additional-report.ipynb) · [Inputs and output hashes](brief/manifest.json)

## Reproduction

Use the [project environment](../../REPRODUCE.md), the first workbook and the included [replicate workbook](reference/README.md). The saved blocks and previous series must be available. The following commands verify the finished analyses and regenerate summaries without fitting new candidates. See the notebook introductions and protocols for fresh runs and separate output directories.

```sh
make run NOTEBOOK=Landscape_research/additional-replication.ipynb
make run NOTEBOOK=Landscape_research/additional-marginals.ipynb
make run NOTEBOOK=Landscape_research/additional-distance.ipynb
make run NOTEBOOK=Landscape_research/additional-joint.ipynb
make run NOTEBOOK=Landscape_research/additional-report.ipynb
```

A separate audit recalculated all 440 replicate and 75 joint scores by split from stored forecasts and verified the 220 refit selections. It also checked the distance splits and all 99 reordered response multisets. No external publication or manuscript edits were made.
