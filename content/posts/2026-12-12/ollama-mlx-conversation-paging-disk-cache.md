---
title: "Ollama v0.40.22 Adds Conversation Paging to MLX Runtime"
date: 2026-12-12
description: "Ollama's latest release introduces conversation paging to its MLX runtime, allowing inactive conversations to be automatically saved to disk and restored on demand. This optimization reduces memory pressure and improves the experience when switching between multiple conversations or model contexts."
tags:
  - apple-silicon
  - consumer-gpu
  - conversation-paging
  - daily-digest
  - memory-optimization
  - mlx
  - mlx-runtime
  - ollama
  - release
mentions:
  - name: "GitHub"
    role: "publisher"
status: published
---

Ollama v0.40.22 introduces a significant memory optimization for local LLM deployment through conversation paging in its MLX runtime. The new feature automatically pages inactive conversations to disk, allowing users to maintain longer chat histories without excessive memory consumption. When returning to a previous conversation after switching models or restarting Ollama, the runtime restores from the last saved checkpoint rather than reprocessing the entire prompt.

This addresses a critical pain point for local deployment scenarios where VRAM is limited. By intelligently managing what stays in memory versus what gets cached to disk, users can now run larger models or handle more concurrent conversation contexts on consumer hardware. The implementation includes configurable disk cache expiration (24 hours by default) and clear size limits, giving practitioners fine-grained control over the memory/storage tradeoff.

[Read the full article on Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.22).

---
*Source: [Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.22) · Relevance: 9/10*
