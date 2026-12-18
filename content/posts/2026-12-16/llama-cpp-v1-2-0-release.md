---
title: "llama.cpp v1.2.0 Adds Broad Model Support and Performance Improvements"
date: 2026-12-16
description: "The latest llama.cpp release introduces support for multiple new model architectures including NVIDIA Nemotron 3.5 Decision and Cohere Transcribe 2.0, alongside Vulkan optimizations and improved MoE handling for more efficient local inference."
tags:
  - consumer-gpu
  - daily-digest
  - inference-speed
  - llama-cpp
  - memory-optimization
  - moe-architecture
  - nemotron-3-5-decision-8b
  - nvidia
  - open-source
  - release
  - transcribe-2-0
  - vulkan-backend
status: published
---

llama.cpp v1.2.0 marks a significant update for the foundational local inference engine, expanding model compatibility and improving performance across multiple backends. The release adds support for NVIDIA Nemotron 3.5 Decision 8B in BF16 precision, Cohere Transcribe 2.0, and enhanced Mixture-of-Experts (MoE) handling including pipelined direct I/O and intelligent prefill scratch space reuse during decode phases.

Key improvements include Vulkan dispatch optimizations for faster computation on compatible GPUs and extended support for in-graph expert lookup in MoE models—addressing a critical performance bottleneck for deployment of newer model architectures like Qwen4 and other large mixtures. These changes directly translate to faster inference speed and lower memory footprint for local deployments.

For users relying on llama.cpp as their primary local inference engine, this release ensures compatibility with the latest open model releases while maintaining the performance-first philosophy that makes llama.cpp essential for resource-constrained environments.

[Read the full article on llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0).

---
*Source: [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) · Relevance: 9/10*
