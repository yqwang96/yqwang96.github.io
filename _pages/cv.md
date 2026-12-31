---
layout: cv
title: "Curriculum Vitae"
permalink: /cv/
cv_lang: en
excerpt: "Yinquan Wang, Data Scientist at China Unicom. Industry projects, published research, education and open source work."
redirect_from:
  - /resume
---

<article class="cv-sheet cv-en" lang="en">
<header class="cv-head"><div><h1>Yinquan Wang<span>王印权</span></h1><p><b>Data Scientist</b><i></i><span>Ph.D.<span class="cv-field"> in System Science</span></span><i></i>Beijing</p></div><address><a href="mailto:bjtuwangyq@bjtu.edu.cn"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2.5" y="4.5" rx="2" width="19" height="15"/><path d="m3 6 9 7 9-7"/></svg>bjtuwangyq@bjtu.edu.cn</a>
<a href="https://yqwang96.github.io/"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"/><ellipse cx="12" cy="12" rx="4.4" ry="9.5"/><path d="M3 12h18"/></svg>yqwang96.github.io</a>
<a href="https://github.com/yqwang96"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 19c-4 1.2-4-2-6-2m12 5v-3.4c0-1-.1-1.5-.7-2 3.2-.4 6.7-1.5 6.7-7.1 0-1.4-.5-2.7-1.4-3.6 0 0 .6-1.6-.1-3.6-2-.2-3.9 1.4-3.9 1.4a12 12 0 0 0-6.8 0s-2-1.6-3.9-1.4c-.8 2 .1 3.6.1 3.6-.9.9-1.5 2.2-1.5 3.6 0 5.6 3.5 6.7 6.6 7.1-.4.5-.7 1.2-.7 2.4v3"/></svg>github.com/yqwang96</a></address></header>
<div class="cv-columns">
<div class="cv-focus">
<section class="cv-jobs"><h2>Experience</h2>
<div class="cv-job"><div class="cv-row"><h3>China Unicom<span class="cv-role">Data Scientist</span></h3><time>Aug 2025 - present</time></div><div class="cv-unit">Beijing Artificial Intelligence Technology Center</div><p>Lead industrial AI projects from design through release. Coordinate platform development and mentor an intern and a master’s student.</p></div>
<div class="cv-job"><div class="cv-row"><h3>China Unicom<span class="cv-role">Data Scientist</span></h3><time>Jul 2024 - Aug 2025</time></div><div class="cv-unit">Digital Intelligence Business Unit</div><p>Built industrial forecasting and anomaly detection services, integrated sensor data and supported on-site deployment.</p></div>
<div class="cv-job"><div class="cv-row"><h3>Beijing Transportation Commission<span class="cv-role">Assistant Engineer</span></h3><time>Mar - Jun 2019</time></div><p>Contributed to standards for labelling text in traffic video images.</p></div>
</section>
<section class="cv-projects"><h2>Selected projects</h2>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/industrial-time-series/">Industrial time series platform</a></h3><span class="cv-meta">R&D lead · ClearML</span></div><p>Integrated Chronos-2 and TimesFM 2.5 into a forecasting service. Designed model training, approval and deployment workflows. Verified rollbacks by reproducing the original predictions in staging.</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/project-5">District heating control and AI assistant</a></h3><span class="cv-meta">MPC · OPC UA</span></div><p>Built pump and valve controls for a platform monitoring <strong>130+ stations and 8,000+ data points</strong>. Deployed predictive control on selected loops and tracked indoor temperatures after adjustments.</p><p>Automated inspections and incident follow-up. Developed <strong>48-hour</strong> heat load forecasts for two Beijing boiler plants, updated hourly.</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/project-4">Data science and enterprise AI agents</a></h3><span class="cv-meta">Python · SQL · Docker</span></div><p>Designed tool orchestration, sandboxed code execution, approvals and task recovery for an analytics platform serving <strong>100+ team members</strong>.</p><p>Integrated schema retrieval, read-only SQL checks, sensitive field filters and two business models into an <a href="https://yqwang96.github.io/projects/enterprise-analytics/">enterprise reporting assistant</a>.</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/llm-inference/">LLM inference optimization</a></h3><span class="cv-meta">Ascend · vLLM</span></div><p>Deployed Qwen and DeepSeek. In seven rounds of DeepSeek tests, tuned speculative decoding, caching and routing. Single-client decoding on matched coding tasks rose from <strong>155.64 to 195.96 tokens/s</strong>. Kept the original service after throughput fell 1.9% with eight clients.</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/production-scheduling/">Production scheduling</a></h3><span class="cv-meta">OR-Tools · CP-SAT</span></div><p>Removed infeasible dates for <strong>3,000 synthetic orders</strong> over 30 days. Constraints fell from 24,030 to 6,030. Runtime dropped <strong>61.7%</strong>, from 13.455 to 5.155 seconds, with the same optimal objective value.</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/project-6">Mine gas anomaly detection</a></h3><span class="cv-meta">ResNet · ClickHouse</span></div><p>Combined recurrence plots and wavelet transforms of 72-hour sensor data. Added similar-event search and charts for six anomaly types. Deployed the warning service at <strong>30+ mine working faces</strong>.</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/industrial-agent-benchmark/">Industrial Agent Benchmark</a></h3><span class="cv-meta">Offline evaluation</span></div><p>Built an offline test for detection, follow-up, handovers and recovery. Evaluated five baselines on <strong>26 interruptions and 26 matched controls</strong>. Tested a language model on six of the 52 windows.</p></div>
</section>
</div>
<aside class="cv-side">
<section><h2>Education</h2>
<div class="cv-school"><h3>Beijing Jiaotong University</h3><p>Ph.D. in System Science<br>Combined graduate programme</p><time>Sep 2018 - Jun 2024</time></div>
<div class="cv-school"><h3>Hiroshima University</h3><p>Visiting Ph.D. researcher</p><time>May 2022 - May 2023</time></div>
<div class="cv-school"><h3>Qingdao University of Technology</h3><p>B.Eng. in Traffic Engineering</p><time>Sep 2014 - Jun 2018</time></div>
</section>
<section><h2>Research</h2>
<div class="cv-item"><h3><a href="https://yqwang96.github.io/publications/">Ride-sourcing and dispatch</a></h3><p>Built <a href="https://yqwang96.github.io/projects/project-2">Ride-sourcing Gym</a>. Published <strong>four first-author papers</strong> on dispatch, two in <em>IEEE Transactions on Intelligent Transportation Systems</em>.</p></div>
<div class="cv-item"><h3><a href="https://yqwang96.github.io/projects/project-5">Heating model adaptation</a></h3><p>Fine-tuned Qwen with LoRA on <strong>8,185 samples</strong> from 144 stations over three heating seasons.</p></div>
</section>
<section><h2>Open source</h2>
<div class="cv-item"><h3><a href="https://github.com/yqwang96/openor-synth">OpenOR-Synth</a></h3><p>Optimization data generator with HiGHS and CBC checks.</p></div>
<div class="cv-item"><h3><a href="https://github.com/yqwang96/OR-Agent-R1">OR-Agent-R1</a></h3><p>Training environment for solver-guided model revision.</p></div>
</section>
<section class="cv-skills"><h2>Technical skills</h2>
<p><b>ML</b> PyTorch, LightGBM, time series, reinforcement learning</p>
<p><b>Optimization</b> CP-SAT, CPLEX, integer programming</p>
<p><b>Engineering</b> Python, SQL, Docker, vLLM, OPC UA</p>
</section>
<section class="cv-honors"><h2>Honors</h2>
<div><time>2025</time><p>Striver of the Year, China Unicom Data Intelligence</p></div>
<div><time>2021</time><p>China Scholarship Council fellowship</p></div>
<div><time>2020</time><p>National second prize, Digital China Innovation Competition</p></div>
<div><time>2019</time><p>National third prize, graduate math modelling contest</p></div>
</section>
</aside>
</div>
<footer class="cv-foot"><a href="https://orcid.org/0000-0001-8845-9665">ORCID &nbsp;0000-0001-8845-9665</a><span>Yinquan Wang &nbsp; / &nbsp; December 2026</span></footer>
</article>
