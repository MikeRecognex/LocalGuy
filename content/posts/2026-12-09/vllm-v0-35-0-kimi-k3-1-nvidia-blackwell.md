---
title: "vLLM v0.35.0 Ships: Full Support for Kimi K3.1 Pro, NVIDIA Blackwell, and MI355X"
date: 2026-12-09
description: "vLLM's latest release adds specialized support for Kimi K3.1 Pro across NVIDIA's latest Blackwell GPUs and AMD's MI355X accelerators, including dedicated decode optimizations and disaggregation features. The update signals production-ready support for cutting-edge hardware platforms for local deployment."
tags:
  - amd
  - benchmarks
  - daily-digest
  - datacenter-gpu
  - disaggregated-inference
  - hardware-acceleration
  - inference-optimization
  - kimi-k3-1-pro
  - nvidia
  - release
  - vllm
mentions:
  - name: "GitHub"
    role: "publisher"
status: published
---

vLLM v0.35.0 represents the first major framework update with native optimization for the latest generation of hardware acceleration platforms. Full servability of Kimi K3.1 Pro across NVIDIA Blackwell (RTX 6000 Ada and L40S successor platforms) and AMD's MI355X demonstrates that local inference frameworks are keeping pace with hardware innovation cycles.

The specialized optimizations—including dedicated decode paths, disaggregation support, and grouped-query attention (GQA) handling—indicate that performance gains aren't simply hardware-driven; they require careful algorithmic tuning. The 571 contributors and 1709 commits signal an ecosystem that's invested in keeping local inference frameworks competitive with cloud-native serving.

For practitioners planning hardware investments in 2027, this release validates the trajectory toward more efficient inference: newer hardware paired with mature software optimization can deliver capability-per-watt gains that outpace Moore's Law. If you're building production local inference systems, waiting for framework support of new hardware is no longer necessary—leading frameworks now support cutting-edge platforms on day-one.

[Read the full article on vLLM release](https://github.com/vllm-project/vllm/releases/tag/v0.35.0).

---
*Source: [vLLM release](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) · Relevance: 8/10*
