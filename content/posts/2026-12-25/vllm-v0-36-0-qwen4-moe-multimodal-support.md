---
title: "vLLM v0.36.0 Adds Qwen4 MoE and Expanded Multimodal Support Across NVIDIA, AMD, Intel"
date: 2026-12-25
description: "vLLM's latest release includes 1,055 commits with new Qwen4 MoE support across multiple accelerator platforms, Amazon Ergo model support, and enhanced multimodal capabilities. This major update significantly expands the inference engine's model coverage and hardware compatibility for local deployments."
tags:
  - daily-digest
  - vllm
  - open-source
  - nvidia
  - amd
  - multimodal
status: draft
---

vLLM v0.36.0 represents a substantial advancement for local LLM deployment, featuring contributions from 427 developers including 107 new contributors. The release brings native support for Qwen4 Mixture of Experts models across NVIDIA, AMD ROCm, and Intel XPU platforms, along with Amazon's Ergo model optimized for MI350X/MI355X accelerators. This multimodal expansion enables practitioners to run cutting-edge models efficiently on diverse hardware configurations.

The breadth of hardware support is particularly significant for teams managing heterogeneous infrastructure. By supporting Qwen4 MoE across multiple vendor platforms without requiring separate implementations, vLLM reduces deployment complexity and allows organizations to leverage existing hardware investments. The inclusion of Amazon's Ergo model—featuring activation sparsity optimizations—demonstrates the community's focus on memory efficiency, a critical concern for resource-constrained environments.

For local deployment teams, this release validates vLLM's position as the primary inference engine for production workloads. The scale of contributions and rapid feature iteration suggest stability and community momentum that make it a safe bet for new deployment projects.

[Read the full article on vLLM release](https://github.com/vllm-project/vllm/releases/tag/v0.36.0).

---
*Source: [vLLM release](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) · Relevance: 10/10*
