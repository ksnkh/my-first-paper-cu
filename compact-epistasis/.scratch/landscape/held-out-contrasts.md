# Can a short sum predict changes in pairwise effects on unseen backgrounds?

13 December 2026 · [Research question](compact-epistasis.md) · [Calibration provenance](calibration-source-check.md)

**Meeting brief** · [Russian slides](../../Landscape_research/advisor-brief/advisor-ru.pdf) · [English slides](../../Landscape_research/advisor-brief/advisor-en.pdf)

**What changed.** The previous calculation found a ceiling on fitting the full cube with disjoint groups and equal input magnitudes. Here, all six curves can use all positions with their own learned weights. They predict changes in pair interactions across held-out backgrounds better than the tested sparse polynomial at the same real-parameter count. Their sum is much more reproducible than its individual contributions. The change in representation and the different evaluation protocol prevent a direct comparison with the earlier 78.85% figure.

## Plan recorded before the pilot

The previous exact calculation used the entire measured cube to optimize a restricted model. Here we test an exploratory claim on the same assay. At 91 real parameters a sum of six learned nonlinear functions of weighted inputs predicts variation in pairwise interactions across unseen backgrounds better than a sparse Walsh list with 91 real coefficients. Failure to beat the sparse model on the primary score contradicts the proposed advantage in this pilot. A global nonlinear response to a quadratic score is a separate competing explanation.

- Use the 8,192 fixed scalar measurements in column J of Supplementary Data 3, with the original SHA-256 and bit order. All rows were seen in earlier research. These are new held-out fits on a previously examined dataset, with no external replication.
- Shuffle row indices with NumPy PCG64 seeds 20261221–20261225 and swap halves. In each direction use the first 3,072 rows of one half for fitting, the remaining 1,024 for validation, and all 4,096 opposite rows for evaluation. All approaches share these assignments. No use of the earlier optimized groups, coefficients or whole-cube rankings.
- Fit quadratic least squares (92), its global tanh transformation with joint fitting (94), and sums of 2, 4 and 6 tanh responses (31, 61 and 91 parameters). Compare each sum to an explicit Walsh series of equal continuous size selected by orthogonal matching pursuit on training data alone. Count all intercepts, list the separate support storage and exclude discovery cost from inference cost. This is a fixed-width sum, with no claim of an optimized KAN architecture.
- On the training scale minimize mean squared error plus a mean square parameter penalty. For nonlinear models use two initializations crossed with two penalties, 0.0001 and 0.001. Use L-BFGS up to 400 iterations per attempt. For the sparse path use fixed sizes and four ridge refits with penalties 0, 0.001, 0.01 and 0.1 on the normalized Gram matrix excluding the intercept. Select by validation MSE alone. The linear quadratic fit is untuned. No refit on validation. Log all candidates, solver statuses and splits. Keep finite capped candidates. Stop on nonfinite data, failed algebraic checks, missing scores or a projected run exceeding 15 minutes. Time one fold first. Reuse its results unchanged.
- For each of 78 position pairs use all four-corner faces entirely in the **same test half**. Compute the alternating contrast divided by four. Center observed and predicted contrasts independently over eligible backgrounds of each pair in each test half, for evaluation only. The primary score is one minus summed squared error of these centered contrasts divided by summed squared centered observed contrasts. A quadratic score is identically zero. Pool sums across swapped halves within seed. The primary comparison is the paired difference for six curves minus 90 nonconstant Walsh terms plus an intercept.
- Secondary measures are out-of-fold prediction R² and skill relative to a zero third-difference prediction on complete eight-corner test faces. Summarize all five paired scores, mean and range. The partitions reuse one measured system and faces overlap. No independent-sample confidence intervals or significance tests. A win over a quadratic fit alone cannot identify biological modules. A tie or loss to the global link leaves global response curvature as a sufficient alternative to the proposed explanation.

## Follow-up specified after viewing the first scores

All ten selected six-curve and all ten global fits reached the 400-iteration limit. Keep the primary results locked. As an exploratory sensitivity analysis, repeat these two methods at 2,000 iterations on identical splits using the original starts, penalties and validation rule. Compare with the untouched sparse predictions and report any change in ordering. Check the original trajectory against the first test predictions before increasing the cap. Limit the extra computation to 15 minutes.

Also test whether components are reproducible when the two fitting halves are disjoint. Match the six centered contributions one to one by maximum summed Pearson correlation on a fixed random half of the design points (PCG64 seed 20261230, no outcomes). Evaluate the matched signed correlations and the correlation of the sums on the other design points. A hidden unit includes its signed output weight. This tests functional agreement across fits, without claiming external validation. Report every match and the median per split, with no selection based on these results.

## What to report

The [source](https://doi.org/10.1038/s41467-019-12130-8) is the same transformed brightness measurement throughout. No new biological observations were collected. For each fixed pair, compute the alternating four-corner contrast on each completely held-out background. A quadratic function predicts a constant contrast across backgrounds. Centering per pair in each test half therefore gives a zero score to every quadratic predictor. The score asks how much of the squared error from assuming no change the model removes. It is insensitive to an offset in the pair effect and pools backgrounds by summed squared error. On the full uniform cube, its denominator up to normalization counts each order-k coefficient's squared magnitude once for each of its k(k−1)/2 pairs, for k ≥ 3. This is a different target from counting individual correctly signed Walsh coefficients.

| Model | Real parameters | Held-out R² | Changes in pair effects | Eight-corner contrasts |
|---|---:|---:|---:|---:|
| Two tanh curves | 31 | 0.8884 | 0.2314 | 0.1276 |
| 30 Walsh terms plus mean | 31 | 0.9266 | 0.3127 | 0.1558 |
| Four tanh curves | 61 | 0.9509 | 0.4610 | 0.2854 |
| 60 Walsh terms plus mean | 61 | 0.9480 | 0.4123 | 0.2118 |
| Six tanh curves | 91 | 0.9655 | 0.5316 | 0.3079 |
| 90 Walsh terms plus mean | 91 | 0.9577 | 0.4565 | 0.2453 |
| Quadratic | 92 | 0.8680 | 0 | 0 |
| One tanh of a quadratic score | 94 | 0.9491 | 0.4400 | 0.2676 |

These are [means over the five partitions](../../Landscape_research/contrast-results/summary.csv). There were 19,664–20,289 four-corner and 2,160–2,439 eight-corner comparisons per partition. The primary [paired improvements](../../Landscape_research/contrast-results/paired.csv) were +0.0428, +0.0829, +0.1093, +0.0772 and +0.0633. Their mean was +0.0751. The advantage reversed at 31 parameters. A separate [post hoc check](../../Landscape_research/advisor-brief/pair-omission.csv) dropped each of the 78 pairs from scoring one at a time. The smallest remaining gain in any partition was +0.0406.

The six-curve model has one intercept and six sets of 13 input weights, one bias and one output weight. The polynomial comparator also needs its support, for example 90 masks of 13 bits each. Compute, discrete structure and actual storage were not matched. With fixed width the curve model has linear parameter count by construction. The width required at a fixed accuracy as length grows is unknown.

**Sensitivity.** The 400-iteration replay matched all 20 selected prediction vectors for the two nonlinear families. Raising the cap to 2,000 yielded [mean scores](../../Landscape_research/contrast-stability-results/by-seed.csv) of 0.5620 for six curves and 0.4405 for the global response. Six of ten selected six-curve fits still hit the cap. This comparison concerns finite optimization budgets. The global control tests one specific link. Other global nonlinearities remain plausible.

**Interpretation.** Across fits trained and selected on disjoint halves, the [median across partitions](../../Landscape_research/contrast-stability-results/agreement.csv) of the correlation between sums was 0.991. The median of the five within-partition medians for the six matched contributions was 0.432, ranging from 0.335 to 0.598. Probe inputs were separate from the alignment inputs but each had been available to one fit. Correlation is insensitive to scale. The contributions are not uniquely identified by prediction. Initialization, optimization, sampling and redundant parameterizations could all contribute.

**Decision for the advisor.** Test whether sparse connections and limited overlap improve component stability at a matched held-out score. Freeze that comparison before using a second measured landscape. The present result supplies a benchmark for that decision. Linear scaling and gains from longer DNA context require separate tests.

## Reproduction

Execute from the project root using the existing source workbook. The first two commands fit the models and replace only their own output tables. The last rebuilds the slides from saved predictions and checks the pair score by independent finite differences.

```sh
make run NOTEBOOK=Landscape_research/held-out-contrasts.ipynb
make run NOTEBOOK=Landscape_research/contrast-stability.ipynb
make run NOTEBOOK=Landscape_research/advisor-brief.ipynb
```

[Primary notebook](../../Landscape_research/held-out-contrasts.ipynb) · [Primary manifest](../../Landscape_research/contrast-results/manifest.json) · [Sensitivity notebook](../../Landscape_research/contrast-stability.ipynb) · [Sensitivity manifest](../../Landscape_research/contrast-stability-results/manifest.json) · [Slide notebook](../../Landscape_research/advisor-brief.ipynb)
