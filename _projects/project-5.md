---
title: "District Heating Control and AI Assistant"
collection: projects
type: "Industrial control and forecasting"
permalink: /projects/project-5
role: "Core developer"
date: 2025-09-01
featured: 2
short_title: "District Heating & AI Assistant"
excerpt: "I built controls for supply temperature and pump speed. The utility reported **7% less heat use, over 10% less electricity use and 5% fewer resident complaints** in phase one."
---

After the first rollout, the district heating utility reported using **7% less heat** and **over 10% less electricity**. It also received **5% fewer complaints from residents**.

I developed supply temperature and pump controls for a platform monitoring 130+ heat-exchange stations and 8,000+ data points. I combined weather forecasts, indoor readings and past operating conditions to match heat supply to demand on individual loops.

## Station and building controls

I used return water temperatures to balance flows across buildings, then adjusted valve openings based on indoor temperatures. I coordinated pump speeds and valve positions to avoid running pumps unnecessarily fast while maintaining pressure and flow. I also built tools for monitoring household valves and investigating alarms.

I deployed model predictive control on selected loops to adjust water temperature and pump speed throughout the day. For cold spells and service interruptions, I developed rules to help operators decide when to preheat buildings, temporarily boost heat after a restart and return to normal operation.

<div class="project-figure-grid">
  <figure>
    <img src="/images/project-5/room-temperature-comparison.png" alt="Room temperatures compared across heating periods">
    <figcaption>Room temperature distributions across operating periods.</figcaption>
  </figure>
  <figure>
    <img src="/images/project-5/room-temperature-window.png" alt="Rolling statistics for indoor temperature over 15 days">
    <figcaption>Indoor temperature trends over a 15-day window.</figcaption>
  </figure>
</div>

## Heating assistant

I built an assistant that helps operators trace complaints about cold rooms to station and building conditions. It brings together service requests, indoor temperatures and equipment readings from the same period. Operators can investigate a fault and schedule a follow-up check to see whether service has recovered.

## Heat load forecasting in Beijing

I developed hourly forecasts for two Beijing boiler plants. The forecasts show expected heat output over the next 48 hours, helping planners distinguish near-term adjustments from preparation for the following day.

In a 30-day historical evaluation, the two plants’ weighted absolute percentage errors were **13.20% and 6.27%**. Based on the results, I recommended using the first 24 hours for dispatch and updating the second day’s plan as new readings come in.

[Industrial agent benchmark](/projects/industrial-agent-benchmark/) · [Industrial time series platform](/projects/industrial-time-series/)
