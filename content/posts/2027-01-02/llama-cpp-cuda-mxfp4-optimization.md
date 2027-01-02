---
title: "llama.cpp Updates CUDA MXFP4 Loads for Improved Inference Performance"
date: 2027-01-02
description: "llama.cpp b13894 introduces aligned 32-bit loads for MXFP4 in MMVQ and MMQ kernels, optimizing NVIDIA GPU inference performance. This update refines mixed-precision quantisation handling for faster local LLM deployment."
tags:
  - daily-digest
  - llama-cpp
  - nvidia
  - quantisation
  - memory-optimization
status: draft
---

The latest llama.cpp release (b13894) brings targeted performance improvements to NVIDIA GPU inference through optimized MXFP4 (mixed 4-bit floating point) loading operations. The update implements aligned 32-bit loads in both MMVQ and MMQ kernels, addressing memory access patterns that significantly impact inference throughput on NVIDIA hardware.

For practitioners running local LLMs on NVIDIA GPUs, this is a meaningful optimization that reduces memory bandwidth requirements and improves cache efficiency during quantized model inference. The change is particularly relevant for those running larger models in quantized formats, where memory access patterns become critical bottlenecks. AMD MXFP4 configurations are also adjusted to maintain optimal vectorization ratios (vdr=2).

This represents the ongoing engineering effort in llama.cpp to squeeze maximum performance from consumer-grade GPUs—incremental but cumulative improvements that make local inference more practical for resource-constrained deployments.

[Read the full article on Google News](https://news.google.com/rss/articles/CBMie0FVX3lxTE5IelhtckhNMjBLYmtldXhhQllCcE1wV0lYNmlrYzl5VE90cTBIX1N6dG5ZZVdmTVhuUHladXp5TjVwMi0tMThsTUZtOFY1UmJvWEFKWENsazRvTC0za0xzemN2Q1dJV21PNy1KTUR3T256dzd3NmFFLTE2OA?oc=5).

---
*Source: [Google News](https://news.google.com/rss/articles/CBMie0FVX3lxTE5IelhtckhNMjBLYmtldXhhQllCcE1wV0lYNmlrYzl5VE90cTBIX1N6dG5ZZVdmTVhuUHladXp5TjVwMi0tMThsTUZtOFY1UmJvWEFKWENsazRvTC0za0xzemN2Q1dJV21PNy1KTUR3T256dzd3NmFFLTE2OA?oc=5) · Relevance: 9/10*
