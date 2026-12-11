---
title: "Ollama v0.40.22: Metal Acceleration Improvements and MLX Caching Optimizations"
date: 2026-12-11
description: "Ollama's latest release brings performance enhancements for Apple Silicon Metal acceleration and introduces MLX caching improvements to reduce memory overhead and improve multi-turn conversation handling."
tags:
  - daily-digest
  - ollama
  - apple-silicon
  - mlx
  - memory-optimization
status: draft
---

Ollama v0.40.22 delivers targeted optimizations for Apple Silicon users through improved Metal acceleration and MLX runner enhancements. The release specifically accelerates Inkling 2 Mini inference on Metal hardware and introduces persistent inactive conversation caching, reducing memory fragmentation during multi-turn interactions.

These updates directly address pain points for macOS and iPad users running local LLMs, improving both single-request latency and long-running session efficiency. The focus on MLX caching persistence means users can maintain longer conversations without experiencing the memory degradation that plagued earlier versions, making Ollama more practical for real-world applications on Apple's ecosystem.

[Read the full article on Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.22).

---
*Source: [Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.22) · Relevance: 8/10*
