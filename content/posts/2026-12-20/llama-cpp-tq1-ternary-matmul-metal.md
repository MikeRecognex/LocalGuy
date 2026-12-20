---
title: "llama.cpp Adds TQ1_0 Ternary Matmul Support for Metal Acceleration"
date: 2026-12-20
description: "The latest llama.cpp release introduces TQ1_0 ternary quantisation with optimized Metal kernels, enabling extreme compression and faster inference on Apple GPUs for local deployment."
tags:
  - daily-digest
  - llama-cpp
  - quantisation
  - apple-silicon
status: draft
---

llama.cpp's b13542 release introduces TQ1_0 ternary matrix multiplication support with dedicated Metal acceleration for Apple Silicon GPUs. Ternary quantisation represents an extreme point in the quantisation spectrum—using only three distinct values per weight—and enabling this via specialized hardware kernels unlocks both dramatic model compression and accelerated inference on macOS and iOS devices.

This advancement is significant because ternary quantisation has historically been difficult to implement efficiently in practice, often suffering from quality degradation or poor hardware utilization. By providing optimized Metal kernels, llama.cpp makes ternary models practical for edge deployment, potentially enabling models orders of magnitude smaller than Q4_K quantised variants while maintaining acceptable quality. This opens possibilities for on-device inference on even resource-constrained Apple devices.

[Read the full article on llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/b13542).

---
*Source: [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/b13542) · Relevance: 10/10*
