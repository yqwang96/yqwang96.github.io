---
layout: archive
title: "Research"
excerpt: "Research in operations research, reinforcement learning, industrial control and transportation. Journal publications by Yinquan Wang."
permalink: /publications/
author_profile: true
---

## Current research

- **Industrial control.** I work on predictive control and imitation learning for district heating, including room temperature forecasting and the reconstruction of past operating decisions. [District heating project](/projects/project-5)
- **Operations research and AI agents.** I develop solver-based training environments and methods for evaluating successive revisions to scheduling models. [Optimization agents](/projects/project-4) · [Production scheduling](/projects/production-scheduling/)
- **Scientific machine learning.** I study physics-guided downscaling of hourly solar radiation fields. [Solar radiation project](/projects/project-8)

## Journal articles

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
