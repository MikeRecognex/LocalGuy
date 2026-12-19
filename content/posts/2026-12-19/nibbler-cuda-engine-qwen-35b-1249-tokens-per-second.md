---
title: "Custom CUDA Engine 'Nibbler' Achieves 1,249 Tokens/Second on NVIDIA RTX Spark Laptops"
date: 2026-12-19
description: "A custom C++/CUDA inference engine called Nibbler demonstrates 15x faster performance than llama.cpp on NVIDIA's RTX Spark Windows on ARM laptops, achieving 1,249 tokens per second with the Qwen4-35B model."
tags:
  - daily-digest
  - nvidia
  - benchmark
  - quantisation
  - hardware
status: draft
---

The emergence of specialized inference engines like Nibbler showcases how fine-tuned CUDA implementations can dramatically exceed general-purpose solutions for local inference. Achieving 1,249 tokens per second represents a qualitative leap in throughput for mid-range laptop GPUs, making real-time, locally-deployed LLM applications genuinely practical on consumer hardware. The 15x performance advantage over llama.cpp—currently the dominant tool for local inference—signals that there's substantial performance headroom waiting to be claimed through hardware-specific optimization.

This breakthrough is particularly significant for Windows on ARM laptops, a rapidly growing segment in mobile computing that previously lacked optimized inference solutions. Practitioners deploying to this platform now have pathways to achieve desktop-class inference speeds, enabling responsive local AI applications across the emerging ARM laptop ecosystem.

[Read the full article on Wccftech](https://news.google.com/rss/articles/CBMi_gFBVV95cUxNc3FmMEF1aWZFa2NTVmFmd0JqR3g4ZlNZUHhvVnFOVDhiTHg3SkhvOUpraTNDbGw3WTM5OHVuM3FYNU8wejItZmNXUXVKZDZRUXAxcXpHN2g4SXlEUFU4Ym5WaUZxYVZOdW1HV1lIb3VvTHFEZU1yRURfSWd2d3lyVUtsTk0yMTFSVEM3dnhYTDhzN3ZrRVhNWmx2OENYMWttZFAyYlFNcllwZGl2RXoyaEQxRUZyb0t1UVZFYU9RUmVpMlNvWHJyVXh1c2lra1VTekhkNTRDeXJXU2RnOHNYOUNBUVlPMFVtRGVKLW5IcnYxMjdVVUJlelByZTVzd9IBgwJBVV95cUxQU2g2ckFwVGxELXhwYTBWcEJoTEllTWNORW4yU3VGMkFRdlFVTHdZXzVmT0dsVkt2NVlFd2hEZE5PS2ZMNnRkX2Q1T2dMdjNHbERGVHUwNHZCTFJPcmxzMTUxSzBFeGtRSlpIYlNqOFdwemxYa0c5V3hLMzFibllLbDNDd05RRDV5VTRUdlVYUHdIcDV0TnIyR25US2RaZVR2SlV4VF9BSFdWZ0ZqMXNCaDRnN2pyZDMxYktjSDdaMTB4Y3BFN0lsM3lPWWRQUEpKeHN1OGpkUHZFVVlKb3E3dm5nWTFkdVVfcHFSMTlzejAyMXJDYXVKZTExSzBrazMySk9n?oc=5).

---
*Source: [Wccftech](https://news.google.com/rss/articles/CBMi_gFBVV95cUxNc3FmMEF1aWZFa2NTVmFmd0JqR3g4ZlNZUHhvVnFOVDhiTHg3SkhvOUpraTNDbGw3WTM5OHVuM3FYNU8wejItZmNXUXVKZDZRUXAxcXpHN2g4SXlEUFU4Ym5WaUZxYVZOdW1HV1lIb3VvTHFEZU1yRURfSWd2d3lyVUtsTk0yMTFSVEM3dnhYTDhzN3ZrRVhNWmx2OENYMWttZFAyYlFNcllwZGl2RXoyaEQxRUZyb0t1UVZFYU9RUmVpMlNvWHJyVXh1c2lra1VTekhkNTRDeXJXU2RnOHNYOUNBUVlPMFVtRGVKLW5IcnYxMjdVVUJlelByZTVzd9IBgwJBVV95cUxQU2g2ckFwVGxELXhwYTBWcEJoTEllTWNORW4yU3VGMkFRdlFVTHdZXzVmT0dsVkt2NVlFd2hEZE5PS2ZMNnRkX2Q1T2dMdjNHbERGVHUwNHZCTFJPcmxzMTUxSzBFeGtRSlpIYlNqOFdwemxYa0c5V3hLMzFibllLbDNDd05RRDV5VTRUdlVYUHdIcDV0TnIyR25US2RaZVR2SlV4VF9BSFdWZ0ZqMXNCaDRnN2pyZDMxYktjSDdaMTB4Y3BFN0lsM3lPWWRQUEpKeHN1OGpkUHZFVVlKb3E3dm5nWTFkdVVfcHFSMTlzejAyMXJDYXVKZTExSzBrazMySk9n?oc=5) · Relevance: 9/10*
