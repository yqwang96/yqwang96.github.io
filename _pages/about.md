---
permalink: /
layout: archive
title: "Yinquan Wang / 王印权"
excerpt: "Yinquan Wang, data scientist at China Unicom in Beijing. Projects in industrial forecasting, heating control, LLM inference, production scheduling and transportation."
author_profile: true
classes: wide
redirect_from:
  - /about/
  - /about.html
---

<section class="home-hero">
  <div class="hero-copy">
    <p class="home-eyebrow">DATA SCIENTIST · BEIJING, CHINA</p>
    <h1>Yinquan Wang <span lang="zh-CN">王印权</span></h1>
    <p class="home-lead">I’m a data scientist at China Unicom’s Beijing Artificial Intelligence Technology Center. I lead the team developing an industrial time series platform. My work also covers district heating control, production scheduling and large language model inference on Ascend hardware.</p>
    <p class="home-bio">I earned my Ph.D. in System Science at Beijing Jiaotong University in 2024. I study vehicle dispatch in ride-sourcing markets and how AI agents handle industrial operations.</p>
    <div class="contact-list">
      <a href="mailto:{{ site.author.email }}">Email</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="{{ site.author.orcid }}">ORCID</a>
      <span class="cv-links">
        <a href="/cv/">Web CV</a>
        <a href="/files/Yinquan-Wang-2026-12-en.pdf">English CV (PDF)</a>
        <a href="/files/Yinquan-Wang-2026-12-zh.pdf" lang="zh-CN">中文简历 (PDF)</a>
      </span>
    </div>
  </div>
  <img class="home-portrait" src="/images/profile.png" width="720" height="720" alt="Yinquan Wang">
</section>

<div class="home-heading">
  <h2>Selected projects</h2>
  <a href="/projects/">All projects →</a>
</div>
<div class="work-grid">
{% assign featured = site.projects | where_exp: "project", "project.featured" | sort: "featured" %}
{% for project in featured %}
  <article class="work-card">
    <p class="work-tag">{{ project.role | escape }}</p>
    <h3><a href="{{ project.url }}">{{ project.short_title | default: project.title | escape }} <span aria-hidden="true">↗</span></a></h3>
    <p>{{ project.excerpt | markdownify | strip_html | strip_newlines }}</p>
  </article>
{% endfor %}
</div>

## Open source

{% include open-source.html %}

## Selected publications

<div class="publication-list">
{% assign recent_papers = site.publications | sort: "date" | reverse %}
{% for paper in recent_papers limit:3 %}
  <article>
    <span>{{ paper.date | date: "%Y" }} · {{ paper.venue | escape }}</span>
    <h3><a href="{{ paper.url }}">{{ paper.title | strip | escape }}</a></h3>
  </article>
{% endfor %}
</div>

<p class="section-link"><a href="/publications/">Research and publications →</a></p>
