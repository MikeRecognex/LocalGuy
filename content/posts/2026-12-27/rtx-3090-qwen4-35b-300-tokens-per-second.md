---
title: "NVIDIA RTX 3090 Runs Qwen4 35B at 300+ Tokens per Second Without CUDA"
date: 2026-12-27
description: "A developer demonstrates running Alibaba's Qwen4 35B model on a single RTX 3090 GPU at over 300 tokens per second without requiring Windows, Linux, or CUDA, achieving 2.6x faster inference than llama.cpp."
tags:
  - daily-digest
  - nvidia
  - benchmark
  - quantisation
  - qwen
status: draft
---

This breakthrough demonstrates exceptional local inference performance for a 35-billion parameter model on consumer-grade hardware. Running Qwen4 at over 300 tokens per second on a single RTX 3090 represents a significant efficiency gain—especially the 2.6x speedup compared to llama.cpp—suggesting substantial optimizations in either model quantization or inference engine design.

The ability to achieve this performance without CUDA dependencies is particularly valuable for local deployment, as it reduces platform lock-in and simplifies deployment across different environments. This suggests tooling improvements in either vLLM, ExLlama, or similar inference frameworks that prioritize accessibility while maintaining raw performance.

For practitioners evaluating local LLM infrastructure, this establishes a clear performance baseline for mid-range NVIDIA hardware with modern large models, making it feasible to run production-grade inference on existing enterprise GPU clusters without specialized optimization.

[Read the full article on Wccftech](https://news.google.com/rss/articles/CBMi5wFBVV95cUxNREZBRTRaV2xIVnFyV0RlNWNnYzBYdkk0ckdndlZpeFNXMFNhd09RMEl6Z2JNV3MwU2J4aVJ5dFEwY3QwOUVhU0JxR2Jlc21NMXBhemZvcnBKcmVKVVMyejdOVUtMSUcyb2Z5YUxnWWpIdDZTMkhTUjJEMHdhcWFkRnBJeG9mOEJmZ0Nqc0MzUmF5aE4tVzUxTHJLMWJ1VXo1cG00ZnRPZTRDZHpHemZFRE9zUzlkX05LcUVhWlVhOEJaQ1FoVHdVWVZlaHpYVlhvYmVIUzBhYzByMWRDMEFPZ2E2b1d3NE3SAewBQVVfeXFMT3QxZE9vMkE4a1JFMzZEUGlReWk2WEtGaEhOU2x4TmdZRWFZV09DaEdMVW04SThWdGpnc0hEWGFGRzI3c2NrN21JdGthQzhDdjVhMDFlRnFUakZ1VU43NUV2bzByQ2ZYSEdZNklEbVRmU0ZpYzdYMW1EcUh5SEdxcXRsOGJoMXIxN2VsZi1CZXlJSnZCM1lwalFCT0Z3TTR2M0JQVFZQa05yRHVBWDRZOWFqdWN3dUVBNzhyUjIwQTFqNUpjX2k1el91RkFMdWdoYW1UcU5ZNDZoUTNHWjVWREdmbnkzMlkyRFBLQ0E?oc=5).

---
*Source: [Wccftech](https://news.google.com/rss/articles/CBMi5wFBVV95cUxNREZBRTRaV2xIVnFyV0RlNWNnYzBYdkk0ckdndlZpeFNXMFNhd09RMEl6Z2JNV3MwU2J4aVJ5dFEwY3QwOUVhU0JxR2Jlc21NMXBhemZvcnBKcmVKVVMyejdOVUtMSUcyb2Z5YUxnWWpIdDZTMkhTUjJEMHdhcWFkRnBJeG9mOEJmZ0Nqc0MzUmF5aE4tVzUxTHJLMWJ1VXo1cG00ZnRPZTRDZHpHemZFRE9zUzlkX05LcUVhWlVhOEJaQ1FoVHdVWVZlaHpYVlhvYmVIUzBhYzByMWRDMEFPZ2E2b1d3NE3SAewBQVVfeXFMT3QxZE9vMkE4a1JFMzZEUGlReWk2WEtGaEhOU2x4TmdZRWFZV09DaEdMVW04SThWdGpnc0hEWGFGRzI3c2NrN21JdGthQzhDdjVhMDFlRnFUakZ1VU43NUV2bzByQ2ZYSEdZNklEbVRmU0ZpYzdYMW1EcUh5SEdxcXRsOGJoMXIxN2VsZi1CZXlJSnZCM1lwalFCT0Z3TTR2M0JQVFZQa05yRHVBWDRZOWFqdWN3dUVBNzhyUjIwQTFqNUpjX2k1el91RkFMdWdoYW1UcU5ZNDZoUTNHWjVWREdmbnkzMlkyRFBLQ0E?oc=5) · Relevance: 9/10*
