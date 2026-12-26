---
title: "Ollama v0.40.26 Improves Tool Calling and Streaming Performance"
date: 2026-12-26
description: "Ollama releases v0.40.26 with more reliable tool calling support for Muse Glimmer models and faster streaming through optimised response handling and prompt caching. These refinements make Ollama more suitable for production agentic workloads on local hardware."
tags:
  - daily-digest
  - ollama
  - agents
  - open-source
status: draft
---

Ollama's latest release focuses on critical production-readiness improvements for local inference applications. Enhanced tool calling reliability with Muse Glimmer 1.0 and 1.5 enables more sophisticated agentic workflows on self-hosted infrastructure, allowing local models to reliably invoke external tools and APIs. This bridges a significant gap between local deployment convenience and functional capability that previously favoured cloud APIs.

The optimisation of prompt caching in the MLX runner demonstrates continued performance engineering focus. By maintaining cached prompts across client interactions, response latency for iterative use cases—common in development tools and long-running agents—decreases substantially. These incremental improvements compound: together they make locally-hosted Ollama instances genuinely competitive for production use cases beyond simple chat applications.

[Read the full article on Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.26).

---
*Source: [Ollama release](https://github.com/ollama/ollama/releases/tag/v0.40.26) · Relevance: 8/10*
