---
title: "District Heating Control and AI Assistant"
collection: projects
type: "Industrial control and forecasting"
permalink: /projects/project-5
role: "Data scientist and developer"
date: 2025-09-01
featured: 2
short_title: "District Heating & AI Assistant"
excerpt: "I built forecasting models, pump and valve controls and an AI assistant for a platform monitoring 130+ heat-exchange stations. I also forecast heat loads 48 hours ahead for two boiler plants."
---

I built forecasting and control services for a district heating platform that monitors **130+ heat-exchange stations and 8,000+ data points**. My work covered the secondary network, from station pumps and building valves to room temperature feedback.

## Station and building controls

I developed controls that balance return temperatures across buildings and use indoor measurements to fine-tune valve positions. I coordinated pump adjustments with valve changes and built tools for collecting household valve readings, checking alarms and adjusting individual valves.

I deployed model predictive control on selected heating loops to adjust supply temperature and pump frequency throughout the day. I also developed rules for handling service interruptions and restarts. For each adjustment, I tracked the requested setting, the equipment reading after the command and subsequent changes in room temperature.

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
