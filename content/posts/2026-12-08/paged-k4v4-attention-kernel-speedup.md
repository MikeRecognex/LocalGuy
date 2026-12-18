---
title: "Paged-K4V4 Achieves 3.29× Faster Attention Than FP16 SDPA, 6.37× vs vLLM on H100"
date: 2026-12-08
description: "A new optimized attention kernel implementation delivers significant speedups over standard attention mechanisms, achieving 3.29× improvement over FP16 SDPA and 6.37× improvement compared to vLLM baseline on H100 GPUs."
tags:
  - attention-mechanism
  - benchmark
  - benchmark-report
  - daily-digest
  - datacenter-gpu
  - inference-optimization
  - inference-speed
  - kernel-optimization
  - memory-optimization
  - nvidia
  - paged-k4v4
  - vllm
mentions:
  - name: "Hacker News"
    role: "publisher"
status: published
---

Paged-K4V4 represents targeted kernel-level optimization addressing the bottleneck of attention computation in transformer inference. The 6.37× speedup against vLLM baseline on H100s demonstrates that careful memory layout and computation strategies can yield order-of-magnitude improvements even on well-optimized serving frameworks.

For self-hosted deployments running on NVIDIA GPUs, this optimization technique is immediately applicable and could significantly reduce per-token latency in production systems. Whether integrated into vLLM as an optional kernel or deployed standalone, Paged-K4V4 exemplifies the ongoing performance improvement frontier for local inference—moving beyond model selection toward fine-grained computational optimization.

[Read the full article on Hacker News](https://github.com/irislogic0/paged-k4v4).

---
*Source: [Hacker News](https://github.com/irislogic0/paged-k4v4) · Relevance: 8/10*
