---
layout: cv
title: "Curriculum Vitae"
permalink: /cv/
cv_lang: en
excerpt: "Yinquan Wang, Data Scientist at China Unicom. Industry projects, published research, education and open source work."
redirect_from:
  - /resume
---

<article class="vita vita-en vita-full" lang="en">
<div class="vsheet vsheet-1">
<div class="vcontent">
<header class="vita-head"><div><h1>Yinquan Wang<span>王印权</span></h1><p>Data Scientist · Ph.D. in System Science · Beijing</p></div><address><a href="mailto:bjtuwangyq@bjtu.edu.cn"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2.5" y="4.5" rx="2" width="19" height="15"/><path d="m3 6 9 7 9-7"/></svg>bjtuwangyq@bjtu.edu.cn</a>
<a href="https://yqwang96.github.io/"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"/><ellipse cx="12" cy="12" rx="4.4" ry="9.5"/><path d="M3 12h18"/></svg>yqwang96.github.io</a>
<a href="https://github.com/yqwang96"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 19c-4 1.2-4-2-6-2m12 5v-3.4c0-1-.1-1.5-.7-2 3.2-.4 6.7-1.5 6.7-7.1 0-1.4-.5-2.7-1.4-3.6 0 0 .6-1.6-.1-3.6-2-.2-3.9 1.4-3.9 1.4a12 12 0 0 0-6.8 0s-2-1.6-3.9-1.4c-.8 2 .1 3.6.1 3.6-.9.9-1.5 2.2-1.5 3.6 0 5.6 3.5 6.7 6.6 7.1-.4.5-.7 1.2-.7 2.4v3"/></svg>github.com/yqwang96</a></address></header>
<section class="career"><h2>Experience</h2><div class="v-job"><div class="vline"><h3>China Unicom Beijing Artificial Intelligence Technology Center</h3><span class="v-role">Data Scientist</span><time>Aug 2025 - present</time></div><p>Lead development of an industrial time series platform. Set the technical roadmap, coordinate integration and releases, and mentor an intern and a master’s student. Develop heating controls, AI agents and inference services.</p></div>
<div class="v-job"><div class="vline"><h3>China Unicom Digital Intelligence Business Unit</h3><span class="v-role">Data Scientist</span><time>Jul 2024 - Aug 2025</time></div><p>Processed sensor readings, trained forecasting and anomaly detection models and deployed prediction APIs at industrial sites.</p></div>
<div class="v-job"><div class="vline"><h3>Beijing Transportation Commission</h3><span class="v-role">Assistant Engineer</span><time>Mar - Jun 2019</time></div><p>Contributed to specifications for labelling text in traffic video images.</p></div></section>
<div class="v-tech"><b>Technical skills</b> Python, SQL, PyTorch, LightGBM, CPLEX, CP-SAT, FastAPI, Docker, vLLM, OPC UA</div>
<section class="mainwork"><h2>Selected projects</h2><div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/industrial-time-series/">Industrial time series platform</a></h3><span class="v-role">R&amp;D lead</span><span class="v-meta">Chronos-2 · TimesFM 2.5 · ClearML</span></div>
<p><b>Forecasting</b> Connected read-only MySQL and PostgreSQL data sources. Implemented schema discovery and aggregation, then gave Chronos-2 and TimesFM 2.5 a shared interface for sequence preparation and forecasting.</p>
<p><b>Model releases</b> Separated deployment from activation in the model approval workflow. In staging, switched between two model versions, rolled back and verified identical predictions for the original inputs.</p>
<p><b>Team delivery</b> Coordinated integration of forecasting, optimization solvers and agent tools. Added task traces, inference timing and usage reports. Prepared online and offline installation packages and deployment guides.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-5">District heating controls and AI assistant</a></h3><span class="v-role">Core developer</span><span class="v-meta">LightGBM · MPC · OPC UA</span></div>
<p><b>Station control</b> Integrated weather, indoor temperatures and equipment readings for a platform monitoring <strong>130+ stations and 8,000+ data points</strong>. Combined forecasts with similar operating histories to set water temperature and pump speed. Deployed round-the-clock model predictive control on selected loops.</p>
<p><b>Hydraulic balancing</b> Balanced flows using return temperatures and refined valve positions using indoor readings. Coordinated pump and valve settings within pressure and flow limits. Added household valve monitoring.</p>
<p><b>Abnormal conditions</b> Used weather, pump status and indoor temperatures to flag interruptions and recommend preheating or recovery adjustments. Added operator confirmation, expiry and follow-up checks.</p>
<p><b>Command verification</b> Linked each request to a device acknowledgement, a fresh setpoint reading and subsequent room temperatures. After correcting pump selection and readback logic, verified the setpoints of <strong>79 out of 79</strong> accepted commands in a historical batch, up from 73.</p>
<p><b>Operations assistant</b> Built cross-season queries, scheduled inspections and alarm follow-up. Aligned pump, flow and temperature readings in time to help operators investigate interruptions, water loss and communication failures.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-4">Data science agents and enterprise reporting</a></h3><span class="v-role">Core developer</span><span class="v-meta">Python · SQL · Docker</span></div>
<p><b>Agent execution</b> Built task planning, context selection, tool orchestration and failure recovery for an analytics platform serving <strong>100+ team members</strong>. Added sandboxed code execution, resource limits, approval checks and resumable tasks.</p>
<p><b>Natural language queries</b> Mapped questions to metrics, time ranges and filters. Used schema graphs, field search and previous SQL to select joins. Checked read-only access and sensitive fields, then used database errors to correct queries.</p>
<p><b>Production delivery</b> Built template checks, cancellation, progress updates and exports for an <a href="https://yqwang96.github.io/projects/enterprise-analytics/">enterprise assistant</a>. Integrated two partner models for site planning and assessment, tested the workflow and supported release.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/llm-inference/">LLM inference and performance tuning</a></h3><span class="v-role">Inference engineering</span><span class="v-meta">Ascend · vLLM-Ascend</span></div>
<p><b>Serving</b> Benchmarked Qwen on A100 and Ascend hardware. Ran <strong>seven rounds</strong> of DeepSeek tests covering speculative decoding, prefix caching and routing. Measured first-token latency, decoding speed and total response time separately.</p>
<p><b>Results</b> On matched coding prompts, single-client decoding rose from 155.64 to <strong>195.96 tokens/s</strong> and mean completion time fell from 2.09 to 1.70 seconds. Sustained throughput fell 1.9% with eight clients and one response failed a task requirement. Restored the original service.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/production-scheduling/">Manufacturing production scheduling</a></h3><span class="v-role">Optimization developer</span><span class="v-meta">OR-Tools · CP-SAT</span></div>
<p><b>Formulation</b> Modelled capacity, material availability, order priority and workload balance. Removed infeasible dates from order assignments and precomputed objective coefficients before solving.</p>
<p><b>Benchmark</b> In a 30-day benchmark with <strong>3,000 synthetic orders</strong>, the revised model had 6,030 constraints, down from 24,030. On identical hardware with the same solver, both versions reached the same optimum. Time to return one plan fell from 13.455 to 5.155 seconds, a <strong>61.7% reduction</strong>.</p>
</div></section>
</div><footer class="vfoot"><a href="https://orcid.org/0000-0001-8845-9665">ORCID  0000-0001-8845-9665</a><span>December 2026　 / 　1  /  2</span></footer>
</div>
<div class="vsheet vsheet-2">
<div class="vcontent">
<header class="vrun"><strong>Yinquan Wang <span>王印权</span></strong><span>Data science and operations research</span></header>
<section class="otherwork"><h2>Industry applications and research</h2><div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-5">Short-term heat load forecasting</a></h3><span class="v-role">Forecast modelling</span><span class="v-meta">Beijing · 24- and 48-hour horizons</span></div>
<p><b>Design</b> Built weather-based load and output forecasts for two boiler plants. Aligned power, water temperatures and flow with available weather forecasts. Separated training and test periods by time and forecast release.</p>
<p><b>Backtest</b> Issued a new 48-hour forecast every hour for 30 days, with <strong>673 runs per plant</strong>. Output forecasts had weighted absolute percentage errors of <strong>13.20% and 6.27%</strong>. Repeated the runs after cutting off later readings at each forecast origin to check for leakage.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-6">Mine gas anomaly detection</a></h3><span class="v-role">Model development and deployment</span><span class="v-meta">ResNet-18 · ClickHouse · Flask</span></div>
<p><b>Detection</b> Combined recurrence plots with wavelet transforms of two-channel, 72-hour traces. Weighted uncertain labels by confidence and used dynamic time warping to retrieve similar historical events.</p>
<p><b>Deployment</b> Connected live sensor streams to a containerized prediction API and built visualization endpoints for six anomaly types. Deployed and supported an online warning service covering <strong>30+ mine working faces</strong>.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/industrial-agent-benchmark/">Industrial agent evaluation and policy learning</a></h3><span class="v-role">Offline research</span><span class="v-meta">Historical replay · LoRA</span></div>
<p><b>Shift simulation</b> Built an hourly replay of <strong>26 heating interruptions and 26 matched controls</strong>. Scored detection, follow-up, handover and recovery separately. Evaluated five baselines on all 52 windows and piloted a language model on six.</p>
<p><b>Handover study</b> With or without a handover record, the same tracking policy detected 24 of 26 interruptions. Removing the record cut recognized recoveries from <strong>24 to 12</strong>, revealing a failure that detection scores alone missed.</p>
<p><b>Model adaptation</b> Fine-tuned Qwen2.5-0.5B with LoRA on a dataset of <strong>8,185 examples</strong> from 144 stations and three winters. Compared prompting and fine-tuning on new sites for temperature, pump speed and parameter extraction tasks.</p>
<p><b>Imitation learning</b> Reconstructed <strong>143,109 decision points</strong> at 124 stations. Used time splits and station holdouts to study sampling bias when learning from issued commands alone.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-8">Physics-guided solar radiation downscaling</a></h3><span class="v-role">Research</span><span class="v-meta">GeoAN · Scientific machine learning</span></div>
<p><b>Model and evaluation</b> Reconstructed fine-scale hourly radiation fields using clear-sky radiation as a reference. Trained on data from 2021 to 2023. Compared models of matched capacity against a 2024 reference weather product, evaluating both numerical error and spatial structure.</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-7">Traffic analysis and ride-sourcing simulation</a></h3><span class="v-role">Research and development</span><span class="v-meta">Operations research · RL</span></div>
<p><b>Intersection analytics</b> Built APIs for Xiaoshan traffic flows and signal plans. Removed duplicate counts from 10-minute directional data, handled missing values and clustered adjacent periods with similar demand.</p>
<p><b>Doctoral research</b> Built <a href="https://yqwang96.github.io/projects/project-2">Ride-sourcing Gym</a> to compare matching, dispatch, repositioning and pricing under identical demand. Studied reassignment and joint dispatch across service classes and platforms.</p>
</div></section>
<section class="voss"><h2>Open source</h2><p><b><a href="https://github.com/yqwang96/openor-synth">OpenOR-Synth</a></b> Generated linear and mixed-integer programs and checked solutions with HiGHS and CBC.</p>
<p><b><a href="https://github.com/yqwang96/OR-Agent-R1">OR-Agent-R1</a></b> Built an environment for training agents to revise models using solver feedback.</p></section>
<section class="vpapers"><h2>Journal publications<small>Four first-author articles</small></h2><div class="paper-row"><time>2024</time><div><a href="https://yqwang96.github.io/publication/paper-number-3">Reinforcement learning-based order-dispatching optimization in the ride-sourcing service</a>. <em>Computers &amp; Industrial Engineering</em></div></div>
<div class="paper-row"><time>2024</time><div><a href="https://yqwang96.github.io/publication/paper-number-4">Promoting collaborative dispatching in the ride-sourcing market with a third-party integrator</a>. <em>IEEE Transactions on Intelligent Transportation Systems</em></div></div>
<div class="paper-row"><time>2023</time><div><a href="https://yqwang96.github.io/publication/paper-number-1">Reassignment algorithm of the ride-sourcing market based on reinforcement learning</a>. <em>IEEE Transactions on Intelligent Transportation Systems</em></div></div>
<div class="paper-row"><time>2023</time><div><a href="https://yqwang96.github.io/publication/paper-number-2">Order dispatching optimization in ride-sourcing market by considering cross service modes</a>. <em>Journal of Central South University</em></div></div></section>
<section class="education"><h2>Education</h2><div class="vline"><h3>Beijing Jiaotong University</h3><span class="v-role">Ph.D. in System Science, combined graduate programme</span><time>Sep 2018 - Jun 2024</time></div>
<div class="vline"><h3>Hiroshima University</h3><span class="v-role">Visiting Ph.D. researcher in transport planning</span><time>May 2022 - May 2023</time></div>
<div class="vline"><h3>Qingdao University of Technology</h3><span class="v-role">B.Eng. in Traffic Engineering</span><time>Sep 2014 - Jun 2018</time></div></section>
<section class="vprizes"><h2>Honors</h2><div class="prizes"><div><time>2025</time><span>Striver of the Year, China Unicom Data Intelligence</span></div>
<div><time>2021</time><span>China Scholarship Council doctoral fellowship</span></div>
<div><time>2020</time><span>Digital China Innovation Competition, 2nd prize</span></div>
<div><time>2019</time><span>Graduate math modelling contest, 3rd prize</span></div></div></section>
</div><footer class="vfoot"><a href="https://orcid.org/0000-0001-8845-9665">ORCID  0000-0001-8845-9665</a><span>December 2026　 / 　2  /  2</span></footer>
</div>
</article>
