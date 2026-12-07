# arXiv 第 30 轮检索（2026-12-07，API 扫掠 + Web 侧与外部清单补捕）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-07.md)

本轮背景：周日 20:00 ET 公告窗口（UTC 周一约 01:00）刚开，扫掠开始于 01:43 UTC，`2026-12-03`（周四）首发批次已可检索、`2026-12-04` 及以后的批次待后续公告。**推送前关闭重跑（02:17 UTC，全新缓存）第 4 次捕获会话中途索引漂移**：全窗计数在扫掠后继续上移（Jev 298→299、decision model 361→363、decision models 362→364），3 条新记录（JASCO 2612.06384、DrillMem 2612.06747、BRYCE 2612.06564）在首次推送前全部处理完毕，保持单次提交。全部 12 条常设+变体查询走 `export.arxiv.org` Atom API（`http.client` + `Accept-Encoding: identity`，全窗不设上限 `max_results=700`），新窗口 `2026-12-01..2026-12-07`（衔接第 29 轮复扫要求），全窗 `2026-09-15..2026-12-07`；37 学科列举网沿用 `/list/<cat>/recent`（5 个公告日 11-30..12-04，7,077 条）。

**索引状态**：探针 `all:"language model"` 新窗 592 条，已入索引首发日期达 `2026-12-03`。全窗池 **622 条**（较第 29 轮收口 +11），台账外 **11 条**（12-01..12-03 首发）；列举网 7,077 条记录、47 个标题/作者级命中中 10 条台账外——**3 条与 API 扫掠重合（InSync/Objev/MedDM-Bench）、7 条为姓氏误报**（复发：Spasojevic `2611.36039`、Djidjev `2611.36630`、Jevardat `2612.03624`、Kaljevic `2612.04273`、Jevdjic `2612.06012`；新增 2 条：`2612.05239` Josifljević、`2612.05381` Vasiljevic，经 id_list 核实仅记录）。**Web 侧交叉检索补捕 1 篇摘要盲区论文**：[What the Judge Sees Decides What It Measures（2612.04322）](https://arxiv.org/abs/2612.04322v1)（12-02 首发，标题/摘要零 Jev 词元，正文以托管 `jev-1.14.0` 为主裁判）；**外部八清单 diff 贡献 1 篇零词元记录**：[Drift Monitor（2612.06122）](https://arxiv.org/abs/2612.06122v1)（标题/摘要/正文全无生态词元，按先例排除并台账记录），另命中 Objev 与 MedDM-Bench（与 API 扫掠同批）。**本轮候选合计 16 个：8 收录（3 直接、5 相关）、8 排除**。目录 549 → **557 篇**（308 直接、245 相关、4 奠基）；台账 759 → **775 条**；主窗口右界 `2026-12-02` → **`2026-12-04`**（关闭重跑收入的 DrillMem 为索引中首个 12-04 首发记录）。

## 收录（8 篇）

直接关系（3 篇，均经全文核验使用或评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [What the Judge Sees Decides What It Measures](https://arxiv.org/abs/2612.04322v1)（evaluation） | The Vanguard Group, Inc. | 在 19,269 道可执行计算验证参考答案的金融问答上研究裁判效度（**Web 侧捕获的摘要盲区论文**，12-02 首发）：五个裁判为「答案支持度」与「问题确定性」打分，**主裁判为托管 `jev-1.14.0`**（商用类型化决策模型）；发现「裁判看到什么会改变它测量的构念」——答案可见时确定性问题也能区分对错（较大裁判达支持度问题的 94–99%），隐藏答案则按构造消除成对区分；模型-参考一致分歧项上，为已验证参考答案打分比为模型答案打分区分更好（AUROC 0.64–0.86 对 0.49–0.62），Jev 分数高度稳定。 |
| [From Confidence to Reliability: Error-Controlled Online LLM Judging with Adaptive JEV Cascades](https://arxiv.org/abs/2612.06384v1)（calibration） | 中国科学技术大学; 香港理工大学; 南洋理工大学 | 在 JEV 级联上构建在线错误控制框架 JASCO（**关闭重跑捕获**，12-03 首发）：评分细则作为 **Choice 问题发给 JEV**（A/B 概率交换顺序聚合，API 原生置信度字段刻意不用作校准分），叠加在线置信度校准、共享错误预算的自适应双阈值级联与选择性金标反馈——无需预部署校准数据即可在线控错；理论给出条件渐近误差界，PPE/RM-Bench/RewardBench 2 上错误率守住 5% 目标、覆盖 83.5%–94.2%，延续 JEV-as-a-Judge（Li 等 2026）升级线。 |
| [MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine](https://arxiv.org/abs/2612.05872v1)（evaluation） | DAMO Academy, Alibaba Group; 湖畔实验室; 浙江大学; 华东师范大学 | 以明确时间窗关联胸片与临床记录的医疗决策基准（7,515 次就诊、10,021 份记录、14 项任务），审计 **`JEV-1.14` 与 `JEV-1.13`**（加 Microsoft-Decision-1）对照六个生成式 VLM：官方 API 下 JEV-1.14 平均 0.53 秒/查询（直接查询低 10 倍）、8 项影像发现中 6 项 AUROC 点估计最高、4 个风险队列原始 Brier 全部更低，但患者分组校准后最强生成式 VLM 反超；空白灰图使 JEV-1.14 与 GPT-6.1-sol 确定性偏移方向相反，答案置信度把死亡率复核错误减半（21.8% 对 43.0%）。 |

相关关系（5 篇）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2612.06747v1)（applications） | 香港科技大学; 香港理工大学 | 决策模型驱动的渐进检索记忆框架（**关闭重跑捕获**，索引中首个 12-04 首发记录）：交互历史按事件分层（摘要/带关键帧记录/完整视频），轻量 Memory Driller——**开源 `OmniJev-4B`（v1.1，Qwen3.5-4B 微调）**——按未解决信息需求定位事件、按需下钻、判充分即停，证据包一次调用交给 VLM 规划器驱动冻结 VLA；RoboMemArena 上成功率 +5.4–11.6 点、规划时延降 41.2%–64.5%；不调用托管 Jev（OmniJev 项目本身仍仅 GitHub/HF，无 arXiv 报告）。 |
| [Cutivis: Multimodal Decision Making for Dermatological Disease Recognition](https://arxiv.org/abs/2612.05874v1)（applications） | Baidu | 首个皮肤科专用决策模型：在开源 **`JEV-27B-VL`**（AutoTrust 基于 Qwen3.8-27B 的开放决策模型，自第 13 轮起的 watch lead 首次作为被引基础出现）上 LoRA 续训其 verbalizer 决策读出 + 24 维槽位偏置，单次前向输出候选答案概率分布；Derm1M 六种题型两种格式准确率最高、校准全指标最佳，「作答或转介」规则下只答置信度最高的 50% 选择题达 98.96% 准确率，其余建议临床就诊；不调用托管 Jev。 |
| [PingParty: Real-Time Coordination of Embodied Agent Teams](https://arxiv.org/abs/2612.04935v1)（agents） | 上海交通大学; 中国科学技术大学; 武汉大学; 南开大学; 山大地纬 | 世界持续运转时的多智能体协作基准（120 Hz Platformer + 魔兽世界 10/25 人副本）：七个开权重模型在共享权重上对比 LLM（生成式对话）与 **Jev-LLM（Jev 式非生成接口，HTTP 打分端点对候选动作打分、不解码文本）**两种模式；世界等待时 LLM 更强，松耦合实时 10 人副本中紧凑 Jev 栈守住 3 秒过期门限反超对话、实时损失减半，紧耦合场景全部崩溃——决策时延是实时协作的主要障碍；不调用托管 Jev（Jev 指作者自有模型上的接口范式）。 |
| [ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.05833v1)（applications） | Georgia Institute of Technology; Neuromeka Co., Ltd. | 按需推理的人形 loco-manipulation：语言智能体决定「做什么」，**快速决策模型（DM，非生成式 VLM，经 OpenAI Decisions API 对显式选项返回概率）**决定「怎么做、何时想」——编辑动作贴合场景、随场景静默再编辑、无把握选项时才触发 rethink；仅机载 RGB-D、免任务专项训练，15 个仿真任务成功率 80.7%（对照待理体策略至多 36.7%），真机完成摆绳抓香蕉等演示；不调用托管 Jev（类型化选项打分运行在商用决策模型 API 上）。 |
| [Objev: A Unified Object-Centric Decision Model](https://arxiv.org/abs/2612.04416v1)（architecture） | 复旦大学 | 统一物体中心决策模型：图像/视频 + 问题 + 外部生成器给出的候选掩码/框/轨道 → 单次前向输出每候选概率（**融合词标题 `Objev` 对 `all:"Jev"` 隐形**，经外部八清单 diff 与 `all:"decision model"` 双通道捕获）；混合实例表示（自身视觉特征池化词元 + 文本框）+ Yes/No 读出不生成答案，每规模一个检查点（0.8B/4B/9B）训全部任务；Objev-4B 在自建 Objev-Bench 达 64.6% 精确集合准确率（零样本开源基线 Imajev-4B/d1-3B/Visual Jev-4B 至多 18.2%）；不调用托管 Jev。 |

## 排除（8 篇）

| 论文 | 理由 |
| --- | --- |
| [Two-dimensional Coherent Spectroscopy of Composite Collective Excitations](https://arxiv.org/abs/2612.04503v1) | 摘要跨标点相邻词 `"the nonlinear response of a system. One route"` 命中 `all:"System One"`；量子材料声子激发的二维相干光谱，无 Jev/决策模型内容。 |
| [Efficient Sample Size Determination with Net Benefit](https://arxiv.org/abs/2612.06107v1) | 摘要 `"clinical risk prediction, Markov decision models, and nonparametric health economics analyses"` 命中 `all:"decision model"`；经典卫生经济学决策分析建模（马尔可夫决策模型），非 Jev/System One 模型类。 |
| [ExAb-OPT: Reducing Exact-Payload Exposure in LLM-Based Optimization](https://arxiv.org/abs/2612.05290v1) | 摘要 `"deploy decision models across supply chains"` 命中 `all:"decision model"`；此处「决策模型」指运筹优化程序，无 Jev/System One 内容。 |
| [A Bayesian Learning-to-Rank Pipeline for Narrative-Based Data Envelopment Analysis](https://arxiv.org/abs/2612.04450v1) | arXiv 词干将摘要 `"a synthetic decision-modeling approach"` 匹配到 `all:"decision model"`；叙事数据包络分析（运筹学），无 Jev/System One 内容。 |
| [Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation](https://arxiv.org/abs/2612.04982v1) | `all:"System 1"` 仅以其评测的 InternVLA-N1「System-1 benchmark」命中；扩散局部导航无 Jev、System One 模型或类型化决策接口（具身快/慢先例）。 |
| [InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning](https://arxiv.org/abs/2612.04415v1) | 真实双系统机器人命名（System 2 VLM 规划器 + System 1 低层策略），但摘要与所查正文均无 Jev、System One 模型或类型化决策接口（具身快/慢先例）。 |
| [Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts](https://arxiv.org/abs/2612.06122v1) | 标题/摘要/正文（全文 grep）均无 Jev/System One/decision model/typed 词元；自训 3.35B 智能体漂移分类器输出单个漂移数字，外部清单以其「单数字打分形似 System 1」收录，但作者从未以决策模型框架表述——按 Seer/具身先例排除（**外部八清单 diff 捕获的零词元记录**）。 |

| [Bayesian Models for Clinical Decisions over Multi-Modal Data in Oncology](https://arxiv.org/abs/2612.06564v1) | 摘要 `"studies comparing them with Bayesian decision models"` 命中 `all:"decision model"`（**关闭重跑捕获**，12-03 首发）；经典贝叶斯网络临床决策分析对照 MedGemma 的肿瘤学研究，无 Jev、System One 模型或类型化决策接口（与本轮 2612.06107 同属决策分析类）。 |
## 通道与覆盖说明

- **Atom API 扫掠**：全窗口（2026-09-15 起，`max_results=700`）计数：`all:"Jev"` 298、`all:"System One"` / `all:"System-One"` 141、`all:"typed decision"` 99、`all:"decision model"` 361、`all:"decision models"` 362、`all:"System 1"` 88、`all:JevBench` 12、`all:MedJev` 2、`all:"decision encoder"` 9、`all:"decision head"` / `all:"decision heads"` 17——全量读取无截断，唯一记录池 622 条（首跑较第 29 轮收口 +11：Jev 295→298、System One 140→141、System 1 86→88、decision model 354→361、decision models 355→362——周日公告批次的 12-01..12-03 首发论文正陆续进入检索索引；**关闭重跑再 +3：Jev 299、decision model 363、decision models 364**）。
- **列举网**：37 学科 `/list/<cat>/recent`（5 个公告日 11-30..12-04，7,077 条，0 空标题）。47 个标题/作者级命中中 36 条已编目、1 条在台账、3 条与 API 扫掠同批、7 条为姓氏误报（复发 `2611.36039` Spasojevic、`2611.36630` Djidjev、`2612.03624` Jevardat、`2612.04273` Kaljevic、`2612.06012` Jevdjic；新增 `2612.05239` Josifljević、`2612.05381` Vasiljevic，经 id_list 核实后仅记录不进台账）。
- **Web/社媒交叉**：见[同日社媒检索](SOCIAL_SEARCH_2026-12-07.md)。八清单 GitHub diff（287 个唯一 ID）台账外 56 个中 3 个在窗（Objev、MedDM-Bench 与 API 扫掠同批；Drift Monitor 零词元，排除后台账记录）。
- **代码核验**：本轮新增 2 条已核实 GitHub 公开仓库记录（`FudanCVL/Objev`（题页 \metadata[GitHub] 链接）、`byhwhite/MedDM-Bench`（arXiv comment 声明））；`2612.05874` 正文声明的 `Cutivis-Team/Cutivis` 核验时 HTTP 404，按惯例不录。
- **下轮衔接**：`2026-12-04..12-06` 首发批次于周二/周四 20:00 ET 公告，本轮关闭重跑时索引已开始出现 12-04 首发记录（DrillMem）；下轮需从 `2026-12-01` 起重叠覆盖以收全 12-04 及以后批次。
