---
title: "llama.cpp v1.1.1 Adds Qwen4-35B-A3B, MiniCPM5 MoE, and Reworks Batch API"
date: 2026-12-05
description: "llama.cpp version 1.1.1 adds support for the latest model releases including Qwen4-35B-A3B and MiniCPM5 MoE, while significantly improving the internal batch processing architecture. The update strengthens llama.cpp's position as the foundational inference engine for local deployment."
tags:
  - amazon
  - batch-processing
  - consumer-gpu
  - daily-digest
  - gguf
  - inference-engine
  - llama-cpp
  - minicpm5-moe
  - mixture-of-experts
  - open-source
  - qwen4-35b-a3b
  - release
mentions:
  - name: "Amazon"
    role: "developer"
  - name: "GitHub"
    role: "publisher"
status: published
---

llama.cpp v1.1.1 represents the rapid evolution of the most widely-used local inference engine, maintaining its critical role in the deployment pipeline by immediately supporting new model architectures. The addition of Qwen4-35B-A3B support demonstrates the project's ability to adapt to emerging models while the reworking of the batch API signals internal maturation.

Beyond new model support, the release includes enhanced attention mechanisms and optimization for decision models, indicating the codebase is becoming more sophisticated in handling diverse model architectures. The introduction of Amazon's FMR/Ergo (1.1T MoE) support shows llama.cpp extending beyond traditional dense models to handle emerging sparse architectures efficiently.

For local LLM practitioners, this release matters because llama.cpp remains the substrate upon which many deployments depend. Its continuous evolution ensures that cutting-edge models can run efficiently on consumer hardware, while improvements to the batch API signal better support for complex inference scenarios like multi-turn conversations and concurrent requests.

[Read the full article on llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1).

---
*Source: [llama.cpp release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) · Relevance: 9/10*
