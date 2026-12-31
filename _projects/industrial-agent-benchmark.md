---
title: "Industrial Agent Benchmark"
collection: projects
type: "Industrial AI research"
permalink: /projects/industrial-agent-benchmark/
role: "Researcher and developer"
date: 2026-12-22
excerpt: "I built a tool to replay heating outages across shift changes. In a historical replay, removing handover notes **halved the number of recoveries recognized** by the tracking system."
---

I built a replay tool for a practical question in heating operations. When a shift ends during an outage, can the next shift’s assistant pick up the incident and confirm that service has returned?

## What the handover changed

I reconstructed **26 outages** from operating records. The tracking system recognized **24 recoveries with the handover record and 12 without it**. It detected the same number of outages in both cases. Counting detections alone would have missed the loss of follow-up.

I built a review screen that places sensor readings next to each alert, follow-up and handover. It lets a reviewer trace where the assistant lost track of a case. The results come from historical replay.

[District heating controls and AI assistant](/projects/project-5)
