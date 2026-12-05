# Seven-Locale INT8 Transformer Inference on ESP32-S3

A public-facing research snapshot for a project investigating locale-specific INT8/Q31 Transformer inference on resource-constrained ESP32-S3 hardware.

> **Status:** Research in progress. This repository is an overview and reproducibility map, not the complete research archive. The full development repository is maintained privately.

## Project at a glance

- **Target hardware:** ESP32-S3 (N16R8; 16 MB flash, 8 MB octal PSRAM)
- **Model:** Four-layer Student4 Transformer, hidden dimension 384
- **Locales:** en-US, hi-IN, ta-IN, te-IN, kn-IN, ml-IN, bn-BD
- **Quantized path:** INT8 inputs and projection weights with int32 accumulation and per-channel Q31 requantization
- **Host evaluation:** 18,977 clean held-out examples (2,711 per locale)
- **Hardware panel:** 700 examples across seven locales

## Verified evaluation snapshot

### Host evaluation

| Measure | Result |
|---|---:|
| Held-out examples | 18,977 |
| Mean / pooled Q31 accuracy | 84.4865% |
| Mean per-locale Q31 macro-F1 | 79.2464% |
| Pruned FP32 accuracy | 84.5813% |
| Q31/FP32 prediction agreement | 97.1176% |
| Q31 − FP32 pooled accuracy difference | −0.0949 percentage points |

The paired 95% confidence interval for the pooled accuracy difference is **[−0.2846, +0.0843] percentage points**. It crosses zero; these results do not establish a clear pooled accuracy difference. No formal non-inferiority or equivalence claim is made.

### ESP32-S3 hardware panel

- 700/700 hardware predictions matched the host Q31 reference on the tested panel.
- This is **prediction parity**, not 100% label accuracy.
- Hardware panel label accuracy was 553/700 (79.00%).
- Median per-locale latency was approximately 653–756 ms, with the first sample excluded.

## Architecture and evaluation scope

The current evaluation path starts from captured pre-encoder hidden states. Tokenization and embedding lookup are performed on the host for the reported evaluation; this repository does **not** claim end-to-end raw-text tokenization on the ESP32-S3.

The host evaluation compares the sequential Q31 inference path with a pruned FP32 reference on a common held-out set. The physical-board panel separately checks that deployed board predictions agree with the host Q31 reference for the tested examples.

See:
- [`docs/architecture.md`](docs/architecture.md)
- [`docs/methodology.md`](docs/methodology.md)
- [`results/README.md`](results/README.md)

## Repository structure

```text
.
├── README.md
├── CITATION.cff
├── LICENSE-PLACEHOLDER.md
├── .gitignore
├── docs/
│   ├── architecture.md
│   └── methodology.md
├── firmware/
│   └── ESP32-S3/README.md
├── scripts/
│   └── README.md
├── results/
│   ├── README.md
│   ├── host/
│   │   └── README.md
│   └── board/
│       └── README.md
├── assets/
│   └── figures/README.md
└── tests/
    └── README.md
```

The folders document where shareable source, scripts, result exports and figures belong. Only add implementation files after checking that they are complete and licensed for redistribution.

## Reproducibility and limitations

- Preserve the evaluation CSVs, metadata, and exact scripts together when publishing a reproducibility release.
- The metadata available for this snapshot does not record the bootstrap replicate count, seed, or implementation details; those must be recovered from the original evaluator before claiming full CI reproducibility.
- The 700-example hardware panel is distinct from the 18,977-example host evaluation.
- No energy/power measurements or same-board FP32 timing baseline are claimed.
- The reported hardware inference path excludes tokenizer and embedding lookup.
- Do not interpret board/reference agreement as ground-truth accuracy.

## Research status

This is an evolving research project. The public repository is intentionally limited to a project overview and verified high-level results. Detailed experiments, raw artifacts, and ongoing development remain in the private research repository.

## Contact and citation

See [`CITATION.cff`](CITATION.cff) for citation metadata. Please contact the author before reusing unpublished implementation details or experimental artifacts.
