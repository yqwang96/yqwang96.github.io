---
title: "Industrial Agent Benchmark"
collection: projects
type: "Industrial AI research"
permalink: /projects/industrial-agent-benchmark/
role: "Researcher and developer"
date: 2026-12-22
excerpt: "I built an offline benchmark for heating operations. It tests whether an agent can detect a service interruption, arrange follow-up checks, hand over open work and confirm recovery."
---

I built a replay and scoring system to study how an AI assistant handles incidents over a full shift. I used historical district heating records to reconstruct 26 interruptions followed by recovery and paired them with 26 periods of normal operation.

## What I built

- **Hourly replay.** I replayed sensor readings in order so the agent only saw data available at each decision.
- **Incident tracking.** I recorded when the agent flagged an interruption, requested another check, transferred an open incident to the next shift and confirmed recovery.
- **Evaluation.** I scored missed events, false alarms, detection delays and follow-up decisions separately. I also built a review page to inspect each decision alongside the readings.

## Offline evaluation

I ran five rule-based baselines on all **52 historical windows**. When I removed the shift handover record from one tracking system, it still detected 24 of 26 interruptions, but the number of recoveries it recognized fell from 24 to 12.

I also tested two prompting strategies with Qwen on a six-window subset. These were development runs on historical data. The benchmark runs offline and sends no commands to equipment.

[District heating control and the operating assistant](/projects/project-5)
