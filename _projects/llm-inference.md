---
title: "Language Model Deployment and Inference"
collection: projects
type: "Machine learning systems"
permalink: /projects/llm-inference/
role: "Inference engineer"
date: 2026-12-26
featured: 7
short_title: "Language Model Deployment"
excerpt: "I deployed Qwen and DeepSeek for **data queries, document analysis and coding**. A shared interface lets teams change models without rewriting their applications."
---

I deployed Qwen and DeepSeek services on NVIDIA and Ascend hardware for enterprise data queries, document analysis and coding. I built a shared interface that allows application teams to change models without rewriting the parts of their software that use them.

## Answering business questions

I connected the model service to an enterprise data assistant. Employees can ask a question in Chinese, retrieve figures from business databases and read an explanation of the results. I linked the assistant to the company’s metric definitions so it can identify the right tables, fields and reporting period.

## Sharing computing capacity

I worked on routing requests across model instances and reusing document context during follow-up questions. For the shared service, I chose settings based on how many users it could serve at once and how long people waited for an answer.

[Enterprise reporting and network planning](/projects/enterprise-analytics/) · [Qwen performance study](/posts/2026/07/blog-post-23/)
