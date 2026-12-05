# Evaluation Methodology

## Host evaluation

The full held-out host evaluation contains 2,711 clean examples per locale across seven locales, for 18,977 examples total. The Q31 sequential inference path is compared with a pruned FP32 reference using common test IDs.

The evaluation metadata records:
- `max_test_per_locale = 0`
- `n_common_test_ids = 2711`
- `test_definition = partition=test, clean=true/default, common IDs across all 7 locales`
- maximum sequence length 64
- batch size 32
- four layers and hidden dimension 384

## Physical-board panel

The separate ESP32-S3 panel contains 100 examples per locale (700 total). All 700 board predictions matched the host Q31 reference. The panel's label accuracy was 553/700 (79.00%).

## Interpretation

Prediction agreement measures consistency between two implementations; it is not a measure of correctness against ground-truth labels. The hardware panel is not a substitute for the larger host evaluation.

## Reproducibility caveat

The available run metadata does not record the bootstrap replicate count, random seed, or implementation details for the paired confidence interval. Recover those from the original evaluator before asserting exact statistical reproducibility.
