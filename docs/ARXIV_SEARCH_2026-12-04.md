# arXiv 第 29 轮检索（2026-12-04，API 扫掠 + Web 侧补捕两篇正文级盲区论文）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-04.md)

本轮背景：周四 20:00 ET 公告窗口刚开（扫掠开始于 01:42 UTC），`2026-12-02` 首发 batch 正在陆续入检索索引。全部 12 条常设+变体查询走 `export.arxiv.org` Atom API（`http.client` + `Accept-Encoding: identity`，全窗不设上限 `max_results=700`），新窗口 `2026-12-01..2026-12-04`（衔接第 28 轮复扫要求），全窗 `2026-09-15..2026-12-04`；37 学科列举网沿用 `/list/<cat>/recent`（5 个公告日 11-25..12-02，6,951 条）。

**索引状态**：探针 `all:"language model"` 新窗 385 条，已入索引首发日期达 `2026-12-02`。全窗池 **611 条**，台账外 **8 条**（12-01/12-02 首发）；列举网 6,951 条记录、46 个标题/作者级命中中 9 条台账外——**4 条与 API 扫掠重合、5 条为 `*-jevic`/`Jevardat` 姓氏误报**（复发 3 条：Spasojevic×2、Gjorgjevikj、Djidjev 中 sighted 3 条；新增 2 条：`2612.03624` G. Jevardat de Fombelle、`2612.04273` Tomas Kaljevic，经 id_list 核实仅记录）。**Web 侧交叉检索补捕 2 篇摘要盲区论文**：[WorldLeague（2611.30989）](https://arxiv.org/abs/2611.30989v1)（11-23 首发，标题/摘要零 Jev 词元，正文 19 处 Jev——`Jev-1.14.0` 是 13 个被测系统之一，还测了 Gemini-Decision-1；经 SO-Arena 引用链发现）与 [Mighty Models, Terrible Teammates（2612.01514）](https://arxiv.org/abs/2612.01514v1)（12-01 首发，零标题/摘要词元，正文经 OpenRouter Decisions API 调用 `typesafe/jev-1.14` 做沟通维度裁判）。**本轮候选合计 10 个：6 收录（2 直接、4 相关）、4 排除**。目录 543 → **549 篇**（305 直接、240 相关、4 奠基）；台账 749 → **759 条**（549 收录、208 排除、2 待核实）；主窗口右界维持 `2026-12-02`（本轮最新收录即 12-02 首发）。

## 收录（6 篇）

直接关系（2 篇，均经全文核验使用或评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [WorldLeague: Benchmarking Physical Agency](https://arxiv.org/abs/2611.30989v1)（evaluation） | xML Lab, National University of Singapore | 60 个仿真机器人任务的物理 agency 基准（**Web 侧捕获的摘要盲区论文**，11-23 首发）：以轨迹推进度（Interactive Score + 物理成功率）对比 13 个系统——含作为执行体的 **托管 `Jev-1.14.0`** 与 Gemini-Decision-1（固定选项接口选指令与重复次数）；Jev 完成其发起动作的 95.26% 却仅在开局即达成目标的 T52 上成功；VLM 全部答对收尾问题时仍有 71.8% 回合 Interactive Score 为零。 |
| [Mighty Models, Terrible Teammates](https://arxiv.org/abs/2612.01514v1)（agents） | Human-Centred Transformative AI Lab (HTAIL), Hasso-Plattner Institute | 七个前沿模型在带私有约束的协作工程任务上组队（702 回合）：即便满分完赛，「信息不足」（隐去任务关键私有规则）仍使匿名队友偏好骤降、中途接管崩塌（GPT-6.2 Astra 内 100.0%→45.6%）；**后续实验经 OpenRouter Decisions API 调用 `typesafe/jev-1.14`**（与 liquid/d1.2、pplx-decider-v1.2）作为三个独立单遍裁判对七个沟通维度打分（**Web 侧捕获的摘要盲区论文**，12-01 首发）。 |

相关关系（4 篇）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [JeVLM: System 1.5 Made Easy for VLMs](https://arxiv.org/abs/2612.04177v1)（architecture） | National University of Singapore | 免训练 System 1.5 范式：单个冻结 VLM 交替 Pilot（快速 System 1 式决策：何时思考、看哪些证据）与 Jet（System 2 推理），闭环互喂；3 个底座 10 个图像/视频基准追平 System 2 思维链并显著提速；托管 Jev（`Jev-1.13.0`）仅出现在第三方 SOMA 基线官方配置内（融合词标题 `JeVLM` 对 `all:"Jev"` 隐形，Web 侧先于索引捕获）。 |
| [Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions](https://arxiv.org/abs/2612.04027v1)（architecture） | Idiap Research Institute; EPFL; CIMAT; Brno University of Technology | 与选项数完全解耦的统一读出 `[OPT]`：每个选项后跟一个词元、与解码器状态点积打分，是非题/选择/评分共用一读出；与 Qwen-Audio-Jev 决策头同数据同配方训练，域内追平、50 选项保 86–90%（Jev 头跌至 22–24%）、219 选项仍答 73–81%；自称首个音频 System One 开放模型家族，托管 Jev 仅作背景（八清单 diff 亦命中该篇）。 |
| [Beyond Decodability: Visual-JEV for Auditing Frozen Multimodal Decisions](https://arxiv.org/abs/2612.03252v1)（architecture） | Chuzhou University | 把外部视觉表征迁移进冻结 Open-Jev 27B/9B 接收器（底座、LoRA、打分头不动）：四种编码器平均相对提升 40.31%，较显式理由生成快 11.61 倍；空间干预与换标签图像对审计接收器真正使用的内容；不调用托管 Jev。 |
| [Jev Digital Twin: Accurate, Cheap Twins of Individuals for Millions, via Theory of Mind Learned from Choices](https://arxiv.org/abs/2612.03130v1)（applications） | Maryland; CMU; Texas A&M; Alabama; Stanford; NUS; UMIHC; UMSOM | 以开源 Jev 式模型 Vev（Qwen3.5-4B）为决策层、从 949 人选择中学出共享低秩人设适配器的 4B 个体数字孪生：档案+既往选择→校准选择概率，新用户几行文字免训练；397 名留出人员达人类重测一致性 92%，预注册测试中胜过贝叶斯观测器；不调用托管 Jev。 |

## 排除（4 篇）

| 论文 | 理由 |
| --- | --- |
| [Mind the Manifold: Representation Choices in Learning Stable Full-Pose Dynamical Systems](https://arxiv.org/abs/2612.04053v1) | 摘要跨标点相邻词 `"three full-pose dynamical systems: one without stability guarantees"` 命中 `all:"System One"`；流形上机器人运动动力系统，无 Jev/决策模型内容。 |
| [Conservative dark-companion mass limits from partial astrometric orbits](https://arxiv.org/abs/2612.02630v1) | 摘要跨标点相邻词 `"of recognisable systems (1-3 kpc)"` 命中 `all:"System 1"`（`systems` 词干化为 `system`）；Gaia DR4 天体测量，无决策模型内容。 |
| [High-Resolution and High-Precision CT Reconstruction Using Quantum Annealing under a Limited Qubit Budget](https://arxiv.org/abs/2612.03117v1) | arXiv 词干将 `"Decision-encoded Quantum Reconstruction"`/`"this decision encoding"` 匹配到 `all:"decision encoder"`；量子退火 CT 重建，无 Jev/System One 内容。 |
| [SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation](https://arxiv.org/abs/2612.02556v1) | `all:"System 1"` 为双系统机器人命名的真实命中（System 1 任务规划器 10Hz + System 0 高频交互专家 40Hz），但摘要与正文均无 Jev、System One 模型或类型化决策接口——按具身快/慢策略框架先例排除。 |

## 通道与覆盖说明

- **Atom API 扫掠**：全窗口（2026-09-15 起，`max_results=700`）计数：`all:"Jev"` 295、`all:"System One"` / `all:"System-One"` 140、`all:"typed decision"` 99、`all:"decision model"` 354、`all:"decision models"` 355、`all:"System 1"` 86、`all:JevBench` 12、`all:MedJev` 2、`all:"decision encoder"` 9、`all:"decision head"` / `all:"decision heads"` 17——全量读取无截断，唯一记录池 611 条（较第 28 轮收口 +8：Jev 292→295、System One 138→140、System 1 83→86、decision model 353→354、decision models 352→355、decision encoder 8→9——12-02 批次正随周四公告落地）。
- **列举网**：37 学科 `/list/<cat>/recent`（5 个公告日 11-25..12-02，6,951 条，0 空标题）。46 个标题/作者级命中中 37 条已编目或在台账、4 条与 API 扫掠同批、5 条为姓氏误报（复发 `2611.34825` Gjorgjevikj、`2611.36039` Spasojevic、`2611.36630` Djidjev；新增 `2612.03624` Jevardat de Fombelle（Gaia DR4）、`2612.04273` Kaljevic（PRiCE 断电预测），经 id_list 核实后仅记录不进台账）。
- **Web/社媒交叉**：见[同日社媒检索](SOCIAL_SEARCH_2026-12-04.md)。八清单 GitHub diff（280 个唯一 ID）台账外 54 个全部为窗口前历史，唯一窗口内 ID `2612.04027` 与 API 扫掠同批；新出现的两个 GitHub 追踪仓库（Eliot5566/JEV-Paper-Radar 无 ID、limafang/agent-arxiv-daily 为通用 agent 日报）经 Jev 行级核查仅得窗口前历史与姓氏误报。
- **代码核验**：本轮新增 4 条已核实 GitHub 公开仓库记录（`SuhZhang/JeVLM`（项目页映射）、`staryzj/jev_visual`、`xyangzhou/WorldLeague`（项目页映射）、`gkaissis/mighty-models-terrible-teammates`）；`2612.04027` 正文声明的 `idiap/optio-audio-jev` 核验时 HTTP 404（GitHub 全站搜索亦无此项目），按惯例不录。
- **下轮衔接**：周五（UTC 凌晨）无公告窗口，`2026-12-03`（周四）首发批次要到周日 20:00 ET 公告；下轮需从 `2026-12-01` 起重叠覆盖以收全 12-03 与 12-04 批次。
