---
layout: cv
title: "王印权 · 个人简历"
permalink: /cv/zh/
cv_lang: zh
excerpt: "王印权，中国联通北京人工智能科技中心数据科学家，系统科学博士。工作经历、工业项目、学术研究与开源项目。"
---

<article class="vita vita-zh vita-full" lang="zh-CN">
<div class="vsheet vsheet-1">
<div class="vcontent">
<header class="vita-head"><div><h1>王印权<span>Yinquan Wang</span></h1><p>数据科学家 · 系统科学博士 · 北京</p></div><address><a href="mailto:bjtuwangyq@bjtu.edu.cn"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2.5" y="4.5" rx="2" width="19" height="15"/><path d="m3 6 9 7 9-7"/></svg>bjtuwangyq@bjtu.edu.cn</a>
<a href="https://yqwang96.github.io/"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9.5"/><ellipse cx="12" cy="12" rx="4.4" ry="9.5"/><path d="M3 12h18"/></svg>yqwang96.github.io</a>
<a href="https://github.com/yqwang96"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8 19c-4 1.2-4-2-6-2m12 5v-3.4c0-1-.1-1.5-.7-2 3.2-.4 6.7-1.5 6.7-7.1 0-1.4-.5-2.7-1.4-3.6 0 0 .6-1.6-.1-3.6-2-.2-3.9 1.4-3.9 1.4a12 12 0 0 0-6.8 0s-2-1.6-3.9-1.4c-.8 2 .1 3.6.1 3.6-.9.9-1.5 2.2-1.5 3.6 0 5.6 3.5 6.7 6.6 7.1-.4.5-.7 1.2-.7 2.4v3"/></svg>github.com/yqwang96</a></address></header>
<section class="career"><h2>工作经历</h2><div class="v-job"><div class="vline"><h3>中国联通北京人工智能科技中心</h3><span class="v-role">数据科学家</span><time>2025.08 - 至今</time></div><p>牵头工业时序平台研发，负责技术路线、任务拆分、跨模块联调与版本发布。对接现场调度人员，负责供热企业二次网调控需求和供热智能体研发，指导一名实习生和一名工程硕士。</p></div>
<div class="v-job"><div class="vline"><h3>联通数科数据智能事业部</h3><span class="v-role">数据科学家</span><time>2024.07 - 2025.08</time></div><p>参与工业预测和异常预警项目，负责传感器数据处理、特征设计、模型训练、在线服务封装及现场部署排障。</p></div>
<div class="v-job"><div class="vline"><h3>北京市交通委员会</h3><span class="v-role">助理工程师</span><time>2019.03 - 2019.06</time></div><p>参与编制交通视频图像文字信息标注规范。</p></div></section>
<div class="v-tech"><b>技术专长</b> Python、SQL、PyTorch、LightGBM、CPLEX、CP-SAT、FastAPI、Docker、vLLM、OPC UA</div>
<section class="mainwork"><h2>核心项目</h2><div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/industrial-time-series/">工业时序分析与模型部署平台</a></h3><span class="v-role">研发负责人</span><span class="v-meta">Chronos-2 · TimesFM 2.5 · ClearML</span></div>
<p><b>预测建模</b> 接通 MySQL、PostgreSQL 只读数据源，支持自动发现表结构、筛选与聚合。为 Chronos-2 和 TimesFM 2.5 统一序列预处理、推理调用与预测结果展示，支持在同一平台切换预测模型。</p>
<p><b>版本发布</b> 设计训练、评估、审批、部署和版本切换流程，分开管理已部署模型与实际接收预测请求的版本。在独立测试环境发布两个版本，回滚后使用相同输入，验证预测结果恢复到原版本。</p>
<p><b>研发协作</b> 统筹数据分析、运筹建模、求解器调用和图表生成的联调。为多步任务增加执行记录、调用统计和耗时监测，组织 x86 与 ARM 镜像打包，交付在线与离线安装包、部署手册及版本说明。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-5">区域供热预测、二次网调控与供热智能体</a></h3><span class="v-role">核心研发</span><span class="v-meta">LightGBM · 模型预测控制 · OPC UA</span></div>
<p><b>站级控制</b> 接入设备、气象和室温数据，监测平台覆盖 <strong>130 余座换热站、8,000 余个数据点</strong>。融合 LightGBM 预测、相似工况与室温反馈计算供温和泵频，在部分回路部署全天模型预测控制。</p>
<p><b>水力平衡</b> 先按回水温度调节楼栋间流量，再用室温反馈微调阀门开度。增加逐阀调节间隔、压力与通流约束，协调共用泵和单元阀，并开发户阀采集、报警与调节功能。</p>
<p><b>异常工况</b> 分别处理寒潮前蓄温、停站判断和恢复供热后的补热。结合天气预报、运行泵状态和室温生成建议，加入人工确认、过期撤销和重复提示检查，跟踪恢复后的参数回落。</p>
<p><b>执行核验</b> 将调度指令、设备受理记录、设定值回读和室温变化按时间关联。修正多泵选择和回读判断后，同一批 79 笔已受理的历史指令中，可核对设定值的记录从 <strong>73 笔增至 79 笔</strong>。</p>
<p><b>智能巡检</b> 建立站点、回路、用户室温、气象、告警及工单查询工具，支持跨供暖季分析。对齐同一时段的泵频、流量、温度和仪表状态，辅助排查停运、失水与通信异常，定时复核恢复情况。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-4">数据科学智能体与企业问数系统</a></h3><span class="v-role">核心开发</span><span class="v-meta">Python · SQL · Docker · WebSocket</span></div>
<p><b>执行框架</b> 为 <strong>100 余名团队成员</strong>开发数据分析平台。组织任务规划、工具选择、上下文裁剪与执行反馈，在 Docker 沙箱中运行 Python 和 SQL，通过 WebSocket 推送进度，支持资源限制、审批与中断恢复。</p>
<p><b>自然语言问数</b> 将业务提问拆成指标、时间范围和筛选条件，结合表关系图、字段检索与历史 SQL 选择关联路径。检查字段、只读权限和敏感信息，利用执行错误修正查询。</p>
<p><b>企业交付</b> 开发<a href="https://yqwang96.github.io/projects/enterprise-analytics/">企业报告助手</a>的模板校验、进度推送、任务取消与结果导出。将合作方提供的站点规划预测、站点合理性评价两个模型接入助手，完成调用、状态查询与结果展示的端到端验证，参与生产发布。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/llm-inference/">大模型推理部署与性能优化</a></h3><span class="v-role">推理工程</span><span class="v-meta">昇腾 · vLLM-Ascend · Qwen · DeepSeek</span></div>
<p><b>服务调优</b> 对比 Qwen 在 A100 和昇腾平台上的推理表现。针对 DeepSeek 开展 <strong>七轮调优</strong>，调整推测解码、前缀缓存与请求路由，分别对编程、工具调用和中文问答测量首字延迟、解码速度与请求总耗时。</p>
<p><b>对照测试</b> 末轮同题编程测试中，单路平均解码由 155.64 提升至 <strong>195.96 tokens/s</strong>，平均完成耗时从 2.09 秒降至 1.70 秒。八路持续并发吞吐下降 1.9%，一条输出未满足题目约束，测试后恢复原服务。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/production-scheduling/">制造业生产排程优化</a></h3><span class="v-role">优化算法开发</span><span class="v-meta">OR-Tools · CP-SAT</span></div>
<p><b>约束建模</b> 将产能、物料齐套、订单先后和周期均衡规则转化为数学约束。仅为每个订单可选的开工日保留决策变量，在建模前计算目标系数和日期索引，减少对全部订单和日期组合的重复遍历。</p>
<p><b>基准验证</b> 在同一台机器上使用相同求解器，排程周期 30 天、合成订单 3,000 个。约束数从 24,030 减至 6,030，最优目标值相同，生成单套方案的总耗时从 13.455 秒降至 5.155 秒，<strong>缩短 61.7%</strong>。</p>
</div></section>
</div><footer class="vfoot"><a href="https://orcid.org/0000-0001-8845-9665">ORCID  0000-0001-8845-9665</a><span>2026 年 12 月　 / 　1  /  2</span></footer>
</div>
<div class="vsheet vsheet-2">
<div class="vcontent">
<header class="vrun"><strong>王印权 <span>Yinquan Wang</span></strong><span>数据科学与运筹优化</span></header>
<section class="otherwork"><h2>行业应用与研究</h2><div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-5">锅炉房短期热负荷预测</a></h3><span class="v-role">预测建模</span><span class="v-meta">北京 · 24 / 48 小时滚动预测</span></div>
<p><b>数据与方法</b> 为两座锅炉房分别开发气象负荷估计和实际出力预测模型。将历史功率、供回水温度和流量，与起报时已有的逐小时气温、风速和辐射预报对齐。按时间拆分训练与测试，核对预报批次和目标时段没有重叠。</p>
<p><b>离线评测</b> 在 30 天测试期内每小时预测未来 48 小时，每站完成 <strong>673 轮预测</strong>。两站出力预测的加权绝对百分比误差（WAPE）分别为 <strong>13.20% 和 6.27%</strong>。逐次截断起报后的观测重新计算，核对预测没有使用未来实测值。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-6">煤矿瓦斯异常征兆识别</a></h3><span class="v-role">算法与部署</span><span class="v-meta">ResNet-18 · ClickHouse · Flask</span></div>
<p><b>异常识别</b> 对两个传感器通道的 72 小时序列提取极值、波动幅度和变化趋势。融合递归图与连续小波时频图，按置信度处理弱标签，采用动态时间规整检索相似历史片段，帮助值班人员复核告警。</p>
<p><b>在线服务</b> 对接实时传感器数据流，开发六类典型异常可视化接口。用 Flask 和 Docker 封装预测服务，参与部署、监控和故障排查，核心服务覆盖 <strong>30 余个重点工作面</strong>。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/industrial-agent-benchmark/">工业智能体评测与调控策略学习</a></h3><span class="v-role">离线研究</span><span class="v-meta">历史回放 · LoRA · 行为克隆</span></div>
<p><b>值班评测</b> 用 <strong>26 段中断恢复记录和 26 段正常对照</strong>构建逐小时回放环境，分别给中断识别、主动复核、跨班交接和恢复确认评分。五种基线跑完全部 52 段，另选 6 段试测大语言模型。</p>
<p><b>交接实验</b> 移除交接记录前后，同一跟踪方法均识别出 26 次中断中的 24 次，但正确识别恢复的次数由 <strong>24 降至 12</strong>。将恢复确认和中断检出分开计分，定位交接时丢失的状态。</p>
<p><b>模型适配</b> 从 144 个站点、三个供暖季整理 <strong>8,185 条样本</strong>，用 LoRA 微调 Qwen2.5-0.5B，对比少样本提示、上下文学习和领域微调在供温调整、泵频调整及参数解析任务中的表现。</p>
<p><b>行为克隆</b> 从 124 个站点重建 <strong>143,109 次调度机会</strong>，匹配预判、触发、实际指令和回路状态。按时间和整站划分样本，对比仅学习已发指令和纳入全部决策机会两种方案，分析动作样本的选择偏差。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-8">物理引导的太阳辐射降尺度</a></h3><span class="v-role">模型研究</span><span class="v-meta">GeoAN · 科学机器学习</span></div>
<p><b>模型与验证</b> 引入晴空辐射作为物理参照，从粗分辨率气象场重建逐小时辐射分布。用 2021 至 2023 年数据训练，在 2024 年参考气象产品上进行同容量对照与消融实验，分开评估数值误差和局地空间结构。</p>
</div>
<div class="v-proj"><div class="vline"><h3><a href="https://yqwang96.github.io/projects/project-7">交通流分析与网约车调度仿真</a></h3><span class="v-role">后端与算法</span><span class="v-meta">交通工程 · 运筹优化 · 强化学习</span></div>
<p><b>路口分析</b> 承担萧山交通流量分析后端开发。按 10 分钟粒度清洗各方向车流，处理缺失和重复记录。通过聚类合并相近时段，优化存储分区与查询索引，开发路口运行、工作日与节假日流量、分时信号方案三类接口。</p>
<p><b>博士研究</b> 开发 <a href="https://yqwang96.github.io/projects/project-2">Ride-sourcing Gym</a> 仿真环境，在相同供需条件下比较订单匹配、车辆调度、空车再平衡和定价策略。研究订单重分配、跨服务模式匹配和多平台协同派单。</p>
</div></section>
<section class="voss"><h2>开源项目</h2><p><b><a href="https://github.com/yqwang96/openor-synth">OpenOR-Synth</a></b> 生成线性规划与混合整数规划训练样本，使用 HiGHS、CBC 交叉验证解，并标记同源变体。</p>
<p><b><a href="https://github.com/yqwang96/OR-Agent-R1">OR-Agent-R1</a></b> 构建运筹建模强化学习环境，支持从自然语言问题生成模型、调用求解器、检查约束并根据反馈修正。</p></section>
<section class="vpapers"><h2>学术论文<small>第一作者 · 4 篇</small></h2><div class="paper-row"><time>2024</time><div><a href="https://yqwang96.github.io/publication/paper-number-3">Reinforcement learning-based order-dispatching optimization in the ride-sourcing service</a>. <em>Computers &amp; Industrial Engineering</em></div></div>
<div class="paper-row"><time>2024</time><div><a href="https://yqwang96.github.io/publication/paper-number-4">Promoting collaborative dispatching in the ride-sourcing market with a third-party integrator</a>. <em>IEEE Transactions on Intelligent Transportation Systems</em></div></div>
<div class="paper-row"><time>2023</time><div><a href="https://yqwang96.github.io/publication/paper-number-1">Reassignment algorithm of the ride-sourcing market based on reinforcement learning</a>. <em>IEEE Transactions on Intelligent Transportation Systems</em></div></div>
<div class="paper-row"><time>2023</time><div><a href="https://yqwang96.github.io/publication/paper-number-2">Order dispatching optimization in ride-sourcing market by considering cross service modes</a>. <em>Journal of Central South University</em></div></div></section>
<section class="education"><h2>教育经历</h2><div class="vline"><h3>北京交通大学</h3><span class="v-role">系统科学博士 · 硕博连读</span><time>2018.09 - 2024.06</time></div>
<div class="vline"><h3>日本广岛大学</h3><span class="v-role">国家公派联合培养博士研究生 · 交通运输规划与管理</span><time>2022.05 - 2023.05</time></div>
<div class="vline"><h3>青岛理工大学</h3><span class="v-role">交通工程学士</span><time>2014.09 - 2018.06</time></div></section>
<section class="vprizes"><h2>荣誉奖励</h2><div class="prizes"><div><time>2025</time><span>联通数科年度奋斗者</span></div>
<div><time>2021</time><span>国家公派联合培养博士研究生奖学金</span></div>
<div><time>2020</time><span>数字中国创新大赛全国二等奖（队长）</span></div>
<div><time>2019</time><span>中国研究生数学建模竞赛全国三等奖（队长）</span></div></div></section>
</div><footer class="vfoot"><a href="https://orcid.org/0000-0001-8845-9665">ORCID  0000-0001-8845-9665</a><span>2026 年 12 月　 / 　2  /  2</span></footer>
</div>
</article>
