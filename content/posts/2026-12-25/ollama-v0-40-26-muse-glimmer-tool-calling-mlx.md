---
title: "Ollama v0.40.26 Improves Tool Calling for Muse Glimmer and Optimizes MLX Performance"
date: 2026-12-25
description: "Ollama's latest release enhances tool calling reliability for Muse Glimmer 1.0 and 1.5 models and accelerates Claude Code responses through improved MLX prompt caching. These improvements address practical deployment challenges around model interaction and response speed."
tags:
  - daily-digest
  - ollama
  - open-source
  - mlx
  - apple-silicon
status: draft
---

Ollama v0.40.26 delivers targeted improvements to two critical areas of local inference: tool calling reliability and response latency. The enhanced tool calling for Muse Glimmer 1.0 and 1.5 models addresses a key limitation in agentic workflows, where function invocation errors can break multi-step reasoning chains. By stabilizing tool interaction, this update makes Ollama more viable for production agent deployments that require consistent model behavior.

The MLX runner improvements are particularly valuable for Apple Silicon users running Claude Code. By maintaining prompt cache state when clients edit replies before sending them back, Ollama reduces redundant token processing and speeds up interactive coding sessions. This seemingly small optimization has outsized practical impact for iterative workflows where users frequently refine prompts.

These incremental but focused improvements reflect Ollama's mature approach to local deployment. Rather than chasing flashy features, the team prioritizes stability and real-world usability—exactly what practitioners need in production environments.

[Read the full article on Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.26).

---
*Source: [Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.26) · Relevance: 9/10*
