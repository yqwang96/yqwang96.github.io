---
layout: archive
title: "Research"
excerpt: "Research in operations research, reinforcement learning, industrial control and transportation. Journal publications by Yinquan Wang."
permalink: /publications/
author_profile: true
---

## Research interests

- **Ride-hailing.** I built a simulator to study how matching and dispatch affect cancellations and vehicle availability. In simulations using Beijing data, our policy improved order response rates by 2% to 6%. [Dispatch research](/projects/project-2)
- **Industrial control.** I model heat demand and study how operators adjust water temperatures and pump speeds to keep homes warm. [District heating](/projects/project-5)
- **Industrial AI assistants.** I found that losing the shift handover record halved the number of recoveries a tracking system recognized in historical replay. [Incident tracking study](/projects/industrial-agent-benchmark/)
- **Optimization.** I built tools that let a language model turn a planning question into a mathematical model and use solver feedback to correct it. [Optimization agents](/projects/project-4) · [Production scheduling](/projects/production-scheduling/)
- **Solar radiation.** I developed a way to distinguish improvements in regional averages from improvements in the differences between nearby sites. [Solar radiation maps](/projects/project-8)

## Journal articles

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
