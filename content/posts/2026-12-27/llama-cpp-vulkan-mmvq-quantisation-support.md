---
title: "llama.cpp Adds Vulkan MMVQ Support for Advanced Quantization Formats"
date: 2026-12-27
description: "The latest llama.cpp release (b13729) implements Vulkan MMVQ (mixed-precision matrix-vector quantization) for IQ2 and IQ3 quantization formats, expanding GPU acceleration coverage for lower-bit quantized models."
tags:
  - daily-digest
  - llama-cpp
  - quantisation
  - vulkan
  - open-source
status: draft
---

This update extends llama.cpp's GPU acceleration capabilities to handle more aggressive quantization formats through Vulkan's MMVQ implementation. Supporting IQ2_XXS, IQ2_XS, IQ2_S, IQ3_XXS, and IQ3_S formats with proper matrix-vector operations enables high-performance inference for heavily quantized models across NVIDIA, AMD, and Intel GPUs using a single backend.

The Vulkan-based approach is particularly significant because it provides cross-platform GPU support without vendor-specific compiler dependencies, reducing deployment friction compared to CUDA or ROCm. The retention of single-token IQ2/IQ3 operations on AMD hardware specifically suggests careful optimization for different GPU architectures, recognizing that AMD's execution model benefits from different kernel strategies than NVIDIA.

For practitioners seeking maximum model compression without sacrificing GPU inference speed, this represents a maturation of ultra-low-bit quantization as a viable technique, enabling models like Qwen or Llama to run efficiently on mobile and edge devices while maintaining reasonable performance characteristics.

[Read the full article on llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/b13729).

---
*Source: [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/b13729) · Relevance: 8/10*
