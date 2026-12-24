---
title: "NVIDIA's Dory2.0 4B Looped Transformer Achieves 94.6 AIME25 Score, Matching 35B Models"
date: 2026-12-24
description: "NVIDIA releases Dory2.0, a 4B parameter model using looped transformer architecture that achieves state-of-the-art math reasoning performance comparable to 35B+ parameter models through iterative token generation."
tags:
  - daily-digest
  - benchmark
  - quantisation
  - open-source
  - nvidia
status: draft
---

NVIDIA's Dory2.0 represents a paradigm shift in model efficiency by demonstrating that model size alone doesn't determine reasoning capability. By implementing a looped transformer architecture where the model iteratively refines its outputs through multiple reasoning passes, Dory2.0's 4 billion parameters achieves AIME25 math benchmarks (94.6) that rival models with 35 billion parameters. This approach trades inference speed for accuracy, allowing the model to perform complex reasoning by "thinking through" problems iteratively rather than attempting single-pass generation.

For local deployment scenarios, this has profound implications. Running a 4B model with multi-pass reasoning can be more practical than loading a 35B model, reducing memory requirements, power consumption, and inference latency for the base model itself. The technique proves that innovation in model architecture can unlock new efficiency frontiers beyond pure parameter reduction or quantization. Practitioners building local AI systems now have a credible path to reasoning-capable models that run on commodity hardware, enabling applications from educational tools to local code assistants with genuine problem-solving capability.

[Read the full article on news.lavx.hu](https://news.google.com/rss/articles/CBMinAFBVV95cUxOczNReDlTMW56R3VOSV84MjA1UkhaSXppemFlVDdUSFc1ZFpNck1YT3Vlbl9XeEk5Z1FDeWtUSjhJUERjdnRzaTR2b2wxd2I5bXV0bUFkWEljQnB1a3dDZzNSZERWbDNLZnV4ZGZDWjdCbEdacHZaTmJvY0V0bU44Y1dSejNuSEhhSWR4cVdib3NEblBmUG1NWjZObTY?oc=5).

---
*Source: [news.lavx.hu](https://news.google.com/rss/articles/CBMinAFBVV95cUxOczNReDlTMW56R3VOSV84MjA1UkhaSXppemFlVDdUSFc1ZFpNck1YT3Vlbl9XeEk5Z1FDeWtUSjhJUERjdnRzaTR2b2wxd2I5bXV0bUFkWEljQnB1a3dDZzNSZERWbDNLZnV4ZGZDWjdCbEdacHZaTmJvY0V0bU44Y1dSejNuSEhhSWR4cVdib3NEblBmUG1NWjZObTY?oc=5) · Relevance: 8/10*
