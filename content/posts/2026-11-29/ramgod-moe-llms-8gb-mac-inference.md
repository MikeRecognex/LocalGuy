---
title: "Ramgod: Run MoE LLMs Larger Than RAM on 8GB Mac, 3-5x Faster Than llama.cpp"
date: 2026-11-29
description: "A new tool enables running mixture-of-experts language models that exceed available RAM on consumer Macs through intelligent memory management, achieving 3-5x throughput improvements over llama.cpp for local inference."
tags:
  - apple-silicon
  - daily-digest
  - inference-speed
  - llama-cpp
  - memory-management
  - memory-optimization
  - mlx
  - moe
  - moe-models
  - ramgod
  - release
mentions:
  - name: "Hacker News"
    role: "publisher"
status: published
---

Ramgod introduces a novel approach to memory-constrained local inference on Apple Silicon Macs, enabling users to run mixture-of-experts models significantly larger than their system RAM. By implementing intelligent memory paging and sparse activation strategies, the tool achieves 3-5x throughput improvements compared to llama.cpp, making previously impractical MoE deployments viable on consumer hardware.

This advancement is particularly significant for Mac users who want to leverage efficient MoE architectures without upgrading hardware or paying for cloud inference. The 3-5x performance improvement represents a meaningful leap in what's possible within Apple Silicon's unified memory architecture, and demonstrates how architectural innovation in inference frameworks can unlock new capabilities beyond raw hardware specifications.

[Read the full article on Hacker News](https://github.com/Ri4dH/ramgod).

---
*Source: [Hacker News](https://github.com/Ri4dH/ramgod) · Relevance: 9/10*
