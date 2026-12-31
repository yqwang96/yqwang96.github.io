---
layout: cv
title: "王印权 · 个人简历"
permalink: /cv/zh/
cv_lang: zh
excerpt: "王印权，中国联通北京人工智能科技中心数据科学家，系统科学博士。工作经历、工业项目、学术研究与开源项目。"
---

<article class="cv-sheet cv-zh" lang="zh-CN">
<header class="cv-head"><div><h1>王印权<span>Yinquan Wang</span></h1><p><b>数据科学家</b><i></i>系统科学博士<i></i>北京</p></div><address><a href="mailto:bjtuwangyq@bjtu.edu.cn"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2.5" y="4.5" rx="2" width="19" height="15"/><path d="m3 6 9 7 9-7"/></svg>bjtuwangyq@bjtu.edu.cn</a>
<a href="https://yqwang96.github.io/"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"/><ellipse cx="12" cy="12" rx="4.4" ry="9.5"/><path d="M3 12h18"/></svg>yqwang96.github.io</a>
<a href="https://github.com/yqwang96"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 19c-4 1.2-4-2-6-2m12 5v-3.4c0-1-.1-1.5-.7-2 3.2-.4 6.7-1.5 6.7-7.1 0-1.4-.5-2.7-1.4-3.6 0 0 .6-1.6-.1-3.6-2-.2-3.9 1.4-3.9 1.4a12 12 0 0 0-6.8 0s-2-1.6-3.9-1.4c-.8 2 .1 3.6.1 3.6-.9.9-1.5 2.2-1.5 3.6 0 5.6 3.5 6.7 6.6 7.1-.4.5-.7 1.2-.7 2.4v3"/></svg>github.com/yqwang96</a></address></header>
<div class="cv-columns">
<div class="cv-focus">
<section class="cv-jobs"><h2>工作经历</h2>
<div class="cv-job"><div class="cv-row"><h3>中国联通北京人工智能科技中心<span class="cv-role">数据科学家</span></h3><time>2025.08 - 至今</time></div><p>牵头工业时序平台研发，负责技术路线、跨模块联调和版本发布。参与供热调控与智能体应用开发，指导一名实习生和一名工程硕士。</p></div>
<div class="cv-job"><div class="cv-row"><h3>联通数科数据智能事业部<span class="cv-role">数据科学家</span></h3><time>2024.07 - 2025.08</time></div><p>开发工业预测与异常检测模型，负责从传感器数据接入、特征构建到模型服务封装和业务系统集成，参与现场部署与故障排查。</p></div>
<div class="cv-job"><div class="cv-row"><h3>北京市交通委员会<span class="cv-role">助理工程师</span></h3><time>2019.03 - 2019.06</time></div><p>参与编制交通视频图像文字信息标注规范。</p></div>
</section>
<section class="cv-projects"><h2>代表项目</h2>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/industrial-time-series/">工业时序分析与模型部署平台</a></h3><span class="cv-meta">研发负责人 · ClearML</span></div><p>接入 MySQL 和 PostgreSQL，将 Chronos-2、TimesFM 2.5 封装为预测服务。设计模型训练、审批和发布流程。在测试环境切换模型版本并执行回滚，使用相同输入验证预测值恢复。</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/project-5">智慧供热调控与供热智能体</a></h3><span class="cv-meta">模型预测控制 · OPC UA</span></div><p>接入气象、室温和设备数据，开发二次网水力平衡、泵阀协同调控与停运恢复逻辑。监测平台覆盖 <strong>130 余座换热站、8,000 余个数据点</strong>。</p><p>在部分回路部署模型预测控制，核对设备回读并跟踪室温变化。开发供热智能体，支持定时巡检、异常诊断和复核提醒。为北京两座锅炉房开发 <strong>48 小时</strong>热负荷预测模型，每小时滚动更新。</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/project-4">数据科学智能体与企业问数</a></h3><span class="cv-meta">Python · SQL · Docker</span></div><p>参与开发面向 <strong>100 余名团队成员</strong>的数据分析平台，负责工具调度、代码沙箱、任务恢复和执行审批，支持文件分析、代码执行与报告生成。</p><p>在<a href="https://yqwang96.github.io/projects/enterprise-analytics/">企业问数系统</a>中结合表关系、指标定义和历史查询生成 SQL，实施只读校验与敏感字段检查。接入两个业务模型并参与生产部署。</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/llm-inference/">大模型推理部署与性能优化</a></h3><span class="cv-meta">昇腾 · vLLM</span></div><p>部署 Qwen 和 DeepSeek，围绕推测解码、前缀缓存和请求路由完成七轮 DeepSeek 调优。同题编程测试中，单路解码速度从 <strong>155.64 增至 195.96 tokens/s</strong>。八路持续并发下总吞吐量下降 1.9%，测试后恢复原服务。</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/production-scheduling/">制造业生产排程优化</a></h3><span class="cv-meta">OR-Tools · CP-SAT</span></div><p>剔除不可选的排产日期，预先计算目标函数系数。在 30 天排程、3,000 个合成订单的基准测试中，约束数从 24,030 减至 6,030。最优目标值相同，生成单套方案的耗时从 13.455 秒降至 5.155 秒，<strong>缩短 61.7%</strong>。</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/project-6">煤矿瓦斯异常预警</a></h3><span class="cv-meta">ResNet · ClickHouse</span></div><p>基于 72 小时双通道传感器序列，融合递归图与小波时频图，检索相似历史片段。开发六类异常可视化接口，将模型封装为在线预警服务，覆盖 <strong>30 余个重点工作面</strong>。</p></div>
<div class="cv-project"><div class="cv-row"><h3><a href="https://yqwang96.github.io/projects/industrial-agent-benchmark/">工业智能体评测</a></h3><span class="cv-meta">历史回放 · 离线研究</span></div><p>开发逐小时回放与评分系统，评测中断识别、复核、交接和恢复确认。用 <strong>52 段历史记录</strong>对比五种基线，选取其中 6 段试测大语言模型。</p></div>
</section>
</div>
<aside class="cv-side">
<section><h2>教育背景</h2>
<div class="cv-school"><h3>北京交通大学</h3><p>系统科学博士 · 硕博连读</p><time>2018.09 - 2024.06</time></div>
<div class="cv-school"><h3>日本广岛大学</h3><p>联合培养博士 · 交通运输规划</p><time>2022.05 - 2023.05</time></div>
<div class="cv-school"><h3>青岛理工大学</h3><p>交通工程学士</p><time>2014.09 - 2018.06</time></div>
</section>
<section><h2>学术研究</h2>
<div class="cv-item"><h3><a href="https://yqwang96.github.io/publications/">网约车调度与强化学习</a></h3><p>开发 <a href="https://yqwang96.github.io/projects/project-2">Ride-sourcing Gym</a>，研究订单重分配与跨平台调度。以第一作者发表 <strong>4 篇期刊论文</strong>，其中 2 篇发表于 <em>IEEE Transactions on Intelligent Transportation Systems</em>。</p></div>
<div class="cv-item"><h3><a href="https://yqwang96.github.io/projects/project-5">供热领域模型微调</a></h3><p>从 144 个站点的三个供暖季提取 <strong>8,185 条样本</strong>，用 LoRA 微调 Qwen，评估其在新站点的表现。</p></div>
</section>
<section><h2>开源项目</h2>
<div class="cv-item"><h3><a href="https://github.com/yqwang96/openor-synth">OpenOR-Synth</a></h3><p>生成运筹训练数据，用 HiGHS 与 CBC 交叉验证结果。</p></div>
<div class="cv-item"><h3><a href="https://github.com/yqwang96/OR-Agent-R1">OR-Agent-R1</a></h3><p>训练语言模型根据求解器反馈修正数学模型。</p></div>
</section>
<section class="cv-skills"><h2>技术专长</h2>
<p><b>机器学习</b> PyTorch、LightGBM、时序预测、强化学习</p>
<p><b>运筹优化</b> CP-SAT、CPLEX、混合整数规划</p>
<p><b>工程开发</b> Python、SQL、Docker、OPC UA、vLLM</p>
</section>
<section class="cv-honors"><h2>荣誉与奖励</h2>
<div><time>2025</time><p>联通数科年度奋斗者</p></div>
<div><time>2021</time><p>国家公派博士联合培养奖学金</p></div>
<div><time>2020</time><p>数字中国创新大赛全国二等奖</p></div>
<div><time>2019</time><p>全国研究生数学建模三等奖</p></div>
</section>
</aside>
</div>
<footer class="cv-foot"><a href="https://orcid.org/0000-0001-8845-9665">ORCID &nbsp;0000-0001-8845-9665</a><span>王印权 &nbsp; / &nbsp; 2026 年 12 月</span></footer>
</article>
