# Architecture Overview

## High-level pipeline

```text
Captured input representation
          |
          v
INT8 input quantization
          |
          v
Four-layer Student4 Transformer
  - INT8 projection weights
  - int32 dot-product accumulation
  - quantized bias
  - per-channel Q31 multiply / shift
          |
          v
FP32 operations in the evaluated path
  - attention
  - residual connections
  - LayerNorm
  - GELU
  - pooling / classifier dequantized accumulation
          |
          v
Locale-specific prediction
```

## Deployment target

The physical target used in the reported board panel was an ESP32-S3 N16R8 with 16 MB flash and 8 MB octal PSRAM, running ESP-IDF v5.5.6 and ESP-NN 1.4.1.

## Scope boundary

The reported host and board evaluation begins from captured pre-encoder hidden states. Tokenization and embedding lookup are excluded from the on-device execution claim. Do not describe this snapshot as complete raw-text, end-to-end on-device inference.
