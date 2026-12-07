---
title: "Ramgod: Run Mixture-of-Experts LLMs Bigger Than RAM on 8GB Macs"
date: 2026-11-30
description: "A new tool enables running MoE LLMs that exceed available RAM on resource-constrained Macs, achieving 3-5x performance improvements over llama.cpp. This breakthrough in memory-efficient inference makes large models practical on consumer hardware."
tags:
  - apple-silicon
  - daily-digest
  - inference-speed
  - llama-cpp
  - memory-optimization
  - mixture-of-experts
  - open-source
  - quantisation
  - ramgod
  - showcase
mentions:
  - name: "Hacker News"
    role: "publisher"
status: published
---

Ramgod represents a significant advancement in memory-constrained local inference, allowing users to run Mixture-of-Experts language models that exceed their system's physical RAM. By implementing smart paging and kernel optimization techniques, the project achieves 3-5x speedup compared to llama.cpp on the same hardware, making previously impractical model sizes viable on consumer 8GB machines.

This is particularly valuable for Apple Silicon users who want to run state-of-the-art models without cloud dependency. The achievement demonstrates that clever engineering around memory bottlenecks can unlock new possibilities for edge deployment, reducing the hardware requirements for capable local inference and making on-device AI more accessible to practitioners with modest equipment.

The tool's ability to handle MoE architectures—which are increasingly common in frontier models—suggests this approach could become standard practice as model sizes continue to grow and local inference adoption accelerates.

[Read the full article on Hacker News](https://github.com/Ri4dH/ramgod).

---
*Source: [Hacker News](https://github.com/Ri4dH/ramgod) · Relevance: 9/10*
