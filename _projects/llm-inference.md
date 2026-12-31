---
title: "LLM Inference Optimization"
collection: projects
type: "Machine learning systems"
permalink: /projects/llm-inference/
role: "Inference engineering"
date: 2026-12-26
featured: 3
excerpt: "I deployed and benchmarked Qwen and DeepSeek on Ascend hardware. In seven rounds of DeepSeek tests, I measured how tuning for a single request affected throughput under load."
---

I set up inference services for Qwen and DeepSeek on Ascend accelerators. I worked on model loading, memory use and request routing, then tested code generation, Chinese question answering and tool calls with different context lengths.

## Serving and performance

I compared vLLM on NVIDIA A100 GPUs with vLLM-Ascend for Qwen. For DeepSeek, I ran seven rounds of tuning. I tested speculative decoding, adjusted how requests were split between model instances and checked how prefix caching affected repeated prompts. I measured time to first token, decoding speed and total response time separately.

## What the benchmarks showed

In the final comparison, I ran the same coding prompts against the original service and the candidate configuration. With one request at a time, mean decoding speed rose from **155.64 to 195.96 tokens per second**. Average completion time fell from 2.09 to 1.70 seconds.

With eight clients submitting coding requests continuously, total throughput fell by **1.9%**. One response also failed a task requirement. I restored the original service and verified that it was responding to requests.

[Qwen serving benchmarks on A100 and Ascend](/posts/2026/07/blog-post-23/)
