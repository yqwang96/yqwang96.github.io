---
title: "District Heating Control and AI Assistant"
collection: projects
type: "Industrial control and forecasting"
permalink: /projects/project-5
role: "Data scientist and developer"
date: 2025-09-01
featured: 2
short_title: "District Heating & AI Assistant"
excerpt: "In phase one, the utility reported 7% lower heat use, over 10% lower electricity use and 5% fewer resident complaints. I developed models for water temperature and pump speed."
---

After the first rollout, the district heating utility reported using **7% less heat** and **over 10% less electricity**. It also received **5% fewer complaints from residents**.

I developed models to help operators match heat supply to demand and adjust circulation pump speeds. The platform monitors 130+ heat-exchange stations and 8,000+ data points. I used weather forecasts, indoor temperatures and records from similar operating conditions to predict supply water temperatures and pump speeds for individual heating loops.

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

I built an assistant that lets operators query station readings, investigate anomalies and schedule follow-up inspections. I connected it to historical measurements, operating procedures and control services. The control service checks equipment status and adjustment limits, and routes high-risk requests for operator approval.

## Heat load forecasting in Beijing

In a separate project for two boiler plants, I developed 24-hour and 48-hour heat load forecasts from operating records and weather data. I evaluated the 48-hour forecasts on 30 days of held-out data, updating them every hour. Each plant had 673 forecast runs. I compared hourly updates with a fixed daily forecast to measure how much the latest readings improved short-term predictions.

[Industrial agent benchmark](/projects/industrial-agent-benchmark/) · [Industrial time series platform](/projects/industrial-time-series/)
