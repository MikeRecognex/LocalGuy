---
title: "Llama.cpp v1.1.1 Adds Native Qwen4 Support and Performance Improvements"
date: 2026-12-04
description: "Llama.cpp v1.1.1 release adds native support for Qwen4-35B-A3B, MiniCPM5 MoE, and multiple improvements to Metal, CUDA, and backend implementations. The release also enhances batch processing with pool spans and attention scopes."
tags:
  - apple-silicon
  - batch-processing
  - consumer-gpu
  - daily-digest
  - inference-optimization
  - llama-cpp
  - minicpm5-moe
  - model-support
  - nvidia
  - open-source
  - qwen4-35b-a3b
  - release
mentions:
  - name: "GitHub"
    role: "publisher"
status: published
---

The latest llama.cpp v1.1.1 release brings immediate support for Qwen4-35B-A3B and other cutting-edge models like Amazon's Ergo (1.1T MoE) and MiniCPM5 MoE variants. This rapid model support is critical for practitioners who want to deploy new releases immediately after announcement without waiting for community conversions or compatibility patches.

Beyond model support, v1.1.1 includes significant infrastructure improvements: Metal backend enhancements for Apple Silicon (bf16 K/V support and flash attention fixes), CUDA optimizations for batch operations, and OpenCL backend restructuring. The reworked decision-model batch API with pool spans and attention scopes suggests better performance under concurrent load.

For local deployers, this release means you can confidently pull the latest models and run them with optimized inference paths across macOS, Linux with NVIDIA/AMD GPUs, and embedded platforms. The rapid iteration cycle of llama.cpp continues to be the backbone enabling same-day deployment of new research models.

[Read the full article on llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1).

---
*Source: [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) · Relevance: 10/10*
