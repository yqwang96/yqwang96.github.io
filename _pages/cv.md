---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
excerpt: "Yinquan Wang · Data scientist in Beijing. Industrial forecasting, district heating control, LLM inference and operations research."
author_profile: true
redirect_from:
  - /resume
---

<p class="cv-download"><time datetime="2026-12">December 2026</time> <a href="/files/Yinquan-Wang-2026-12-en.pdf">English CV (PDF)</a> <a href="/files/Yinquan-Wang-2026-12-zh.pdf" lang="zh-CN">中文简历 (PDF)</a></p>

## Yinquan Wang · 王印权

I am a data scientist at China Unicom in Beijing. I lead development of an industrial time series platform and work on district heating, production scheduling and large language model inference. My doctoral research focused on ride-sourcing markets.

## Experience

**Data Scientist, China Unicom Beijing Artificial Intelligence Technology Center** <span class="cv-date">Aug 2025 – present</span>

- Set the technical roadmap for an industrial forecasting platform and coordinate model development, integration and releases.
- Develop district heating controls and AI assistants. Deploy and benchmark language models on Ascend hardware.
- Mentor an intern and a professional master’s student on technical design, implementation and evaluation.

**Data Scientist, China Unicom Digital Intelligence Business Unit** <span class="cv-date">Jul 2024 – Aug 2025</span>

Developed industrial forecasting, anomaly detection and data analysis tools. Integrated model services with live sensor streams and enterprise applications.

**Assistant Engineer, Beijing Transportation Commission** <span class="cv-date">Mar – Jun 2019</span>

Contributed to the *Specifications for Labeling Text Information of Transportation Video Images*.

## Selected projects

- **[Industrial time series platform](/projects/industrial-time-series/).** Led development of model training, release approval and version switching. Verified rollbacks in staging by reproducing the previous model’s prediction on the same input.
- **[District heating and AI assistant](/projects/project-5).** Developed pump and valve controls for a platform monitoring 130+ stations and 8,000+ data points. Deployed predictive control on selected loops and built 48-hour heat load forecasts for two boiler plants.
- **[LLM inference optimization](/projects/llm-inference/).** Deployed Qwen and DeepSeek on Ascend hardware. Ran seven rounds of DeepSeek tuning to measure response time, decoding speed and throughput under concurrent load.
- **[Production scheduling](/projects/production-scheduling/).** Reduced runtime by 61.7% on a 30-day benchmark with 3,000 synthetic orders, preserving the optimal objective value.
- **[Data science and optimization agents](/projects/project-4).** Connected language models to Python, SQL and optimization solvers. Built checks for model outputs, interruption recovery and human approval.
- **[Ride-sourcing Gym](/projects/project-2).** Built a simulator for studying driver assignment, pricing and vehicle repositioning with reinforcement learning.

## Other industry and research projects

- **[Industrial Agent Benchmark](/projects/industrial-agent-benchmark/).** Built an offline evaluation system for detecting interruptions, following up on incidents and handing work to the next shift. Evaluated rule-based systems on 52 historical windows and piloted a language model on six.
- **[Mine gas monitoring](/projects/project-6).** Combined multichannel sensor data, time-frequency analysis and historical trace retrieval. Deployed an online warning service covering more than 30 priority working faces.
- **[Enterprise data and reporting assistant](/projects/enterprise-analytics/).** Integrated database queries, knowledge retrieval, reports and business models into a production application.
- **[Digital Engineer](/projects/digital-engineer/).** Developed a prototype with separate modelling, optimization and simulation tools. Tested model and schedule exchange using synthetic data.

## Education

**Beijing Jiaotong University, combined graduate programme** <span class="cv-date">2018 – 2024</span><br>
Ph.D. in System Science, 2024. I studied passenger–driver matching and vehicle dispatch in ride-sourcing markets.

**Visiting Ph.D. Researcher, Hiroshima University** <span class="cv-date">2022 – 2023</span>

**B.Eng. in Traffic Engineering, Qingdao University of Technology** <span class="cv-date">2014 – 2018</span>

## Research and open source

My [journal articles](/publications/) cover reassignment, dispatch across service classes and collaboration between ride-sourcing platforms. My current research covers predictive control, scheduling and optimization agents.

{% include open-source.html %}

## Technical skills

- **Modelling and simulation** · Python, PyTorch, LightGBM, scikit-learn, time series forecasting and reinforcement learning.
- **Operations research** · Mathematical programming, OR-Tools CP-SAT, CPLEX, DOcplex, PuLP, scheduling, matching and routing.
- **Data and services** · SQL, Pandas, NumPy, Spark, Django, FastAPI, Docker, React, vLLM and vLLM-Ascend.
- **AI agents** · Tool use, retrieval, solver feedback, supervised fine-tuning and reinforcement learning with verifiable rewards.

## Honors

- 2025 Striver of the Year, China Unicom Data Intelligence Co., Ltd.
- National Second Prize, Digital China Innovation Competition, 2020.
- National Third Prize, Mathematical Contest in Modeling for Chinese Graduate Students, 2019.
- Beijing Jiaotong University Doctoral Scholarship, 2019–2021.

Earlier detailed CVs from July 2026 · [English](/files/WANGYinquan-CV-En.pdf) · [中文](/files/WANGYinquan-CV.pdf)
