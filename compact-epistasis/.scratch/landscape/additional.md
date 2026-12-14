# Does the compact model survive a second measurement and harder tests?

14 December 2026, Istanbul · [Previous experiments](overnight.md) · [Data provenance](calibration-source-check.md)

## Plan recorded before scoring trial 2

The public [Supplementary Data 4](https://pmc-oa-opendata.s3.amazonaws.com/PMC6746860.1/41467_2019_12130_MOESM8_ESM.xlsx) to [Poelwijk et al.](https://doi.org/10.1038/s41467-019-12130-8) contains trial 1 in column C and trial 2 in E, keyed by binary row labels in A. The [Methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC6746860/#Sec14) describe a replicate measured independently from the same source population. The scope is measurement repeatability on one system. Prior to this protocol, the column identity, coverage, rounding of C against Data 3 column J and differing marginal scales were checked. No model scores on the new measurement informed the design.

1. Reuse the archived predictors trained on trial 1 and evaluate unchanged predictions against trial 2. The single primary contrast is mean centered pair skill for six tanh units minus 90 nonconstant Walsh terms and one intercept, 91 real parameters each. A nonpositive mean difference contradicts transfer of the earlier advantage. Index by binary row ID and verify all 8,192 distinct row IDs are present as finite measurements, with trial 1 agreeing to within 10⁻⁹. Verify SHA-256 of supplement 8, 5674c3caecf4f777c7b203b135ac4e4607dad2e87433aec16c91835fbbbb85cb. Stop on failure. Do not mix the two response columns when fitting.
2. The shared scale differs between measurements. Additionally use a common affine correction, computed from the two training means and the ratio SD₂/SD₁ on each 3,072-row training subset. This uses trial 2 labels and is a separate sensitivity test. Also report the normalized inner product of observed and predicted centered pair effects, and agreement between the measurements on the same eligible faces. These comparisons do not supply a formal noise ceiling.
3. Separately refit all 21 locked model configurations directly on trial 2 with unchanged preprocessing, tuning, and test rules from the [initial comparison](overnight.md). Include the 2,000-step T6 sensitivity at both training choices, without changing W90. On a first training direction verify reproducibility of the key trial 1 models. This is a repeat analysis on a second measurement of the same inputs. Other rankings are descriptive, without post hoc model selection.
4. Use exactly the stored PCG64 splits 20261221–20261225 and both directions, 3,072 training, 1,024 validation and 4,096 test rows. Only the validation MSE determines the candidate within each family, ties favor the first, no refitting. All models and metrics use the same test panels, no mixed-model faces. The centered pair score subtracts total squared error divided by observed centered sum of squares from one, pooling both directions before division. Also score uncentered third contrasts and held-out R². Report paired means, direction counts and range across the five partitions, which share one cube. No independent-sample inference across partitions or faces. Preserve finite capped solutions and all attempt records. Preflight one fold, checkpoint each complete direction. Stop on nonfinite results, calculation mismatch or projected completion after 03:30 UTC.
5. The complementary [rank-matched controls](../../Landscape_research/additional-results/marginals/protocol.md) and [distance test](../../Landscape_research/additional-results/distance/protocol.md) have separate prewritten protocols. Both use the original trial and address different possible explanations.

## Joint stress test specified after viewing the separate results

The distance and replicate tests separately favored T6 over W90. As an exploratory follow-up, cross-score the existing trial-1 distance predictions on the same distant rows of trial 2, using the five previously fixed anchors. No new fits or tuning and no adjustment of anchors. Keep all 5,226 fully distant four-corner faces per direction. Compare frozen T6 minus W90 in the same centered skill averaged over five anchors, and separately ask whether T6 remains above zero. A nonpositive mean T6 score weakens the absolute predictive claim even if W90 scores lower. Show the difference in response scales with a training-only location and scale correction as a separate check. Include all five available methods. Compare raw scores on each measurement on the same distant faces. These checks are dependent uses of one system.

## Results

### Transfer to the second measurement

The [replicate workbook](../../Landscape_research/additional-results/reference/README.md) aligned all 8,192 row labels. Trial 1 agrees with the original response within 5 × 10⁻¹⁰. Trial 2 has mean 0.685 and SD 0.559, compared with 0.538 and 0.399 for trial 1. The mean correlation of the centered test contrasts between trials is 0.865. These measurements share the same underlying system. The first experiment also informed the hypotheses and model choices.

| Evaluation | Six tanh | Walsh | Mean paired difference | Range over five splits | Larger MLP |
|---|---:|---:|---:|---:|---:|
| Original trial 1 | 0.5316 | 0.4565 | +0.0751 | +0.0428 to +0.1093 | 0.6147 |
| Frozen predictions on trial 2 | 0.4242 | 0.3648 | +0.0594 | +0.0394 to +0.0720 | 0.4899 |
| Training-only calibration to trial 2 | 0.4660 | 0.3984 | +0.0676 | +0.0458 to +0.0937 | 0.5429 |
| Refit on trial 2 only | 0.4679 | 0.4000 | +0.0679 | +0.0110 to +0.1020 | 0.5304 |

The [primary comparison](../../Landscape_research/additional-results/replication/primary.csv) uses the frozen row. The T6 minus W90 difference is positive in all five dependent partitions. The score is a reduction in squared error of centered pair effects relative to a constant effect per pair. Its value depends on prediction scale. Between 19,664 and 20,289 fully held-out faces enter each partition. T6 and W90 each carry 91 real parameters, and Walsh also needs support masks. The MLP used 1,537–5,121 parameters in the trial 1 fits. It led the [21 configurations](../../Landscape_research/additional-results/brief/transfer-21.csv) on both frozen and refitted trial 2 pair skill. The trial 2 refit covered 850 validation attempts, with 220 selected predictions including the separate T6 sensitivity at 2,000 steps. All ten selected T6 solutions reached the 400-step cap, and three reached the longer cap. The longer trial 2 refit scored 0.4835.

### Distance and change of measurement

The [distance check](../../Landscape_research/additional-results/distance/results.md) enforces at least three binary differences from any training or validation input for all four corners of each primary test face. The 10,452 eligible faces per anchor give trial 1 scores of 0.1964 for T6, −0.2628 for W90 and 0.2695 for MLP. A negative score means predicting a constant pair effect incurs less squared error. Re-evaluating on identical test faces shared with the random splits shows that T6 fell from 0.4759 to 0.1876, while W90 fell from 0.3932 to −0.3250. The larger comparative advantage comes with worse absolute accuracy.

In the exploratory [joint check](../../Landscape_research/additional-results/joint/paired.csv), frozen distant predictions on trial 2 scored 0.2189 for T6, 0.0115 for W90 and 0.2582 for the larger MLP. T6 was positive and ahead of W90 in all five cases, with a mean advantage of 0.2074 (range 0.1245–0.3153). Applying the location and scale correction learned on the trial 1 and 2 training rows changes these scores to 0.1824, −0.1855 and 0.2407. The direction is robust here, but the magnitude and even the sign of W90 skill depend on scale. The distances refer to input configurations, with no change in input dimension or physical DNA context.

### Control for the response distribution

[Rank matching](../../Landscape_research/additional-results/marginals/results.md) gave each of the 99 randomized controls exactly the original multiset of 8,192 measurements. The mean T6 advantage changed from −0.1101 to −0.0770. All 99 controls still favored W90. The change favored T6 in 97 of 99 comparisons, largely because W90 declined by 0.0267 on average. Matching also changed mean order-three-and-higher variance share from 12.66% to 8.23% and altered higher-order magnitudes by a relative L2 distance of 0.526. The marginal distribution alone did not reproduce the observed advantage under this construction. The result cannot attribute the gap exclusively to signs.

### Decision

Use the frozen trial 2 result as the central new evidence. Report the repeating comparison with W90 alongside the stronger unrestricted MLP. The next replication should use a different measured landscape under a locked size and optimization budget. Neither repeated measurements of one cube nor Hamming distance provides evidence that model accuracy improves at longer genomic context. Keep that engineering objective separate.

[Updated English slides](../../Landscape_research/additional-results/brief/advisor-en.pdf) · [Updated Russian slides](../../Landscape_research/additional-results/brief/advisor-ru.pdf) · [Reproduction and checks](../../Landscape_research/additional-results/README.md)
