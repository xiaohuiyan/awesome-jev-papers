# arXiv 第 28 轮检索（2026-12-03，export API 恢复常态 + 盘中补捕 12-02 批次）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-03.md)

本轮背景：**`export.arxiv.org` Atom API 主机已从第 27 轮的 Fastly 边缘 403 恢复为正常 200 响应**。全部 12 条常设+变体查询恢复走官方 Atom API（`http.client` + `Accept-Encoding: identity`，不设上限全窗 `max_results=700`），覆盖新窗口 `2026-11-28..2026-12-03`（衔接第 27 轮复扫要求）与全窗口 `2026-09-15..2026-12-03`；37 学科列举网沿用 `/list/<cat>/recent`（覆盖 11-25..12-02 五个公告日，7,049 条）。因 export API 恢复，本轮同步补跑 `scripts/verify_sources.py` 在线核验第 27 轮与第 28 轮全部条目指纹。

**索引状态与盘中落盘**：首轮扫掠（01:47 UTC）探针健康（`all:"language model"` 新窗 639 条，已入索引首发日期达 `2026-12-01`），全窗池 **601 条**，检出 **11 条台账外新记录**（11-30..12-01 首发）；37 学科列举网（7,049 条）池外 4 条命中均为已记录的 `*-jevic` 姓氏误报；**Web 侧交叉检索补捕 1 篇摘要盲区论文** [DiagTune（2612.01313）](https://arxiv.org/abs/2612.01313v1)（标题/摘要无 Jev 词元、正文 32 次直接调用托管 JEV）。推送前新鲜缓存收口复扫（02:04 UTC）再次捕获盘中索引移动——`2026-12-02` 首发批次于 ~02:07 UTC 开始落盘，`all:"decision model"` 351→353（全窗池 601→**603 条**），新增 **2 篇直接相关论文** [UniBays（2612.02918）](https://arxiv.org/abs/2612.02918v1) 与 [ReSOAR（2612.02952）](https://arxiv.org/abs/2612.02952v1)；随后在全新缓存（02:11 UTC）再次重跑全部 12 条全窗查询确认计数完全稳定、0 条新增。**本轮候选合计 14 个：10 收录（7 直接、3 相关）、4 排除**。目录 533 → **543 篇**（303 直接、236 相关、4 奠基）；台账 735 → **749 条**（543 收录、204 排除、2 待核实）；**主窗口右界移至 2026-12-02**。

## 收录（10 篇）

直接关系（7 篇，均经全文核验使用或评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952v1)（agents） | CSIRO Technology; École Centrale de Nantes; CentraleSupélec; Adelaide; UQ; Responsible AI Research Centre | 硬件无关具身机器人框架（收口复扫捕获，12-02 首发）：MLLM 规划器移出控制环，经 OpenRouter 调用托管 `typesafe/jev-1.14`（~0.6s 周期）驱动后台反射与步级门控，携 Razmo 传感头部署于 Unitree G1 人形机器人。 |
| [Prune First, Optimize Globally: Scalable Semantic Query Processing with UniBays](https://arxiv.org/abs/2612.02918v1)（applications） | Purdue University; KAIST; University of Utah | JEVDB（2610.02046）续作（收口复扫捕获，12-02 首发）：结合 Yannakakis 关系归约、命题语义索引与布尔血缘全局优化器，以托管 Jev 为主决策模型（对比 d1.2-ultra、按需升级 gpt-6-luna），在全部 21 条 SemBench 查询上快 56.8–82.4 倍。 |
| [Diagnose Before You Tune: Agentic Bottleneck Diagnosis for Database Tuning](https://arxiv.org/abs/2612.01313v1)（applications） | UCAS; ISCAS; CUHK | DiagTune 用多智能体提炼 7 类数据库资源证据文档，再**直接调用托管 JEV** 打分瓶颈严重度并结合折扣 UCB 选瓶颈（Web 侧捕获的摘要盲区论文）；MySQL 平均提速 106.72%，换 DeepSeek-V4.1-Flash 慢逾 6 倍、贵近 4 倍。 |
| [MobSys1-Bench: Benchmarking Decision Models for Next-Location Prediction](https://arxiv.org/abs/2612.01275v1)（evaluation） | Bruno Kessler Foundation; University of Trento | 54,177 个下一地点预测决策基准（Foursquare 纽约/东京 + YJMob100K），经 OpenRouter 零样本评测 17 个决策模型（含托管 `typesafe/jev-1.14`、GPT-6 Luna、Clef、Span-02 等）：排序胜过启发式但极少拒答且严重过自信（Jev-1.14 NLL 4.74）。 |
| [Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection](https://arxiv.org/abs/2612.01182v1)（calibration） | The Vanguard Group, Inc. | 在 HelpSteer2 与 MultiPref 上对比托管 Jev（`jev-1.13`/`jev-1.14`）、4 个开源 Jev 式模型（JEV-9B/Kev-4B/MiniCPM5-2B-Jev/Jev-Omni）、各自底座读出与 MiMo-V2.6-Flash：开源仿品未继承托管 Jev 校准，100 条 Platt 校准抹平多数差异，4–12B 底座单遍读出即可追平筛选质量。 |
| [Instinct-Reranker: From Ranking to Decisions in Retrieval](https://arxiv.org/abs/2612.00868v1)（architecture） | ZooWork.ai | 0.8B/2B/4B 单遍决策式重排器，以锚定目标兼顾排序与单阈值留存/拒答决策；在九类排序基准、Jev-Rerank-Bench 及与闭源 `Jev-1.14` API 的直接对比（表 1 与附录 D.10）中，4B 模型双双追平或领先。 |
| [World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents](https://arxiv.org/abs/2612.00802v1)（security） | Novo Ordo for AI | 面向编程/电脑操控智能体的独立运行时安全监控器（DSS + 并行类型化决策查询 + Chain-of-Decision），训练 WDM-4B/27B 并在四基准上与闭源决策基线（托管 `Jev 1.14`、OpenAI Decisions）及开放决策模型对比，WDM-27B 达 91.03% AUROC。 |

相关关系（3 篇）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014v1)（architecture） | Independent Researcher | 提出架构后训练（APT）：冻结 200k 推理模型主干、原地挂接决策头转为单步即时决策模型（另含循环推理实例），梳理 Jev/AnyJev/Kev/Von/TypeLLM 与 RLM 分类体系；托管 Jev 仅定位未实测。 |
| [DecideSQL: Probabilistic Semantic Query Processing with Decision Models](https://arxiv.org/abs/2612.00962v1)（applications） | IBM | 基于 DuckDB 的开源概率语义查询引擎，将自然语言谓词映射为决策模型供给的概率关系，含缓存库、Explain、多参考校准与血缘标注规划器；封装 `elephant-1`/`pplx-decider` 等开放模型，未测托管 Jev。 |
| [Do Semantic Query Engines Need LLMs? An Experimental Study of Decision Models](https://arxiv.org/abs/2612.00949v1)（evaluation） | IBM | 在 DecideSQL 上围绕 SemBench 与 DecideBench 对比三个开放权重决策模型（9B `elephant-1`、26B `pplx-decider-v1.2`、4B `pplx-decider-flash-v1.2`）与开源/托管 LLM 及升级级联；托管 Jev 仅作背景引用。 |

## 排除（4 篇）

| 论文 | 理由 |
| --- | --- |
| [Deep Learning Transfer and Multimodal Evidence for Sonar UXO Classification](https://arxiv.org/abs/2612.02203v1) | 仅因摘要词干匹配 `"class-decision modeling"` 命中 `all:"decision model"`；声呐 UXO 分类，无 Jev/System One/类型化决策内容。 |
| [Manufactured Matches: Generative Face Restoration Inflates False Alarms in Open-Set Low-Resolution Recognition](https://arxiv.org/abs/2612.01644v1) | 摘要跨标点相邻词 `"than the system's 1% false-alarm rate allows"` 命中 `all:"System 1"`；人脸复原与开集识别，无决策模型内容。 |
| [From Process Logs to Overload Decisions: Modeling and Controlled Stress Probing](https://arxiv.org/abs/2612.01631v1) | 标题跨标点相邻词 `"Overload Decisions: Modeling"` 命中 `all:"decision model"`；流程挖掘过载仿真，无 Jev/System One 内容。 |
| [Aria-Structure: Methods for Structural Reasoning in Music](https://arxiv.org/abs/2612.00553v1) | 摘要跨标点相邻词 `"for building this system: (1)"` 命中 `all:"System 1"`；交互式音乐生成，无决策模型内容。 |

## 通道与覆盖说明

- **Atom API 扫掠与收口复扫**：全窗口（2026-09-15 起，不设上限 `max_results=700`）最终稳定计数：`all:"Jev"` 292、`all:"System One"` / `all:"System-One"` 138、`all:"typed decision"` 99、`all:"decision model"` 353（首轮 351→收口复扫 353，新增 `2612.02918`/`2612.02952`）、`all:"decision models"` 352、`all:"System 1"` 83、`all:JevBench` 12、`all:MedJev` 2、`all:"decision encoder"` 8、`all:"decision head"` / `all:"decision heads"` 17——全量读取无截断，唯一记录池 603 条。
- **列举网**：37 学科 `/list/<cat>/recent`（5 个公告日 11-25..12-02，7,049 条，0 空标题）。48 个标题/作者级命中中，39 条已编目或已在台账、5 条与 API 扫掠同批、4 条为已核验的 `*-jevic` 姓氏误报（`2611.32823`/`2611.36039` Spasojevic、`2611.34825` Gjorgjevikj、`2611.36630` Djidjev，仅记录不进台账）。
- **代码核验**：本轮新增 6 条已核实 GitHub 公开仓库记录（DiagTune、mobsys1-bench、decide-sql ×2、decide-study、instinct-reranker）；`2612.02014` 首页声明的 `github.com/bhaochen/apt` 核验时返回 HTTP 404，按惯例不录。
- **在线元数据复核（`scripts/verify_sources.py`）**：随 `export.arxiv.org` 恢复全量复跑 543 条——第 28 轮 10 篇全部通过；第 27 轮 HTML 降级录入的 21 篇中 19 篇完全一致，顺手修正 2 处 HTML 解析差异（`2611.41434v1` 作者列表截断 25→41 人；`2611.39842v1` 摘要指纹对齐 Atom 原文），复核结果回到既有的 13 条历史基线差异。
- **下轮衔接**：`2026-12-02` 批次刚在盘中起量，下轮需从 `2026-12-01` 起重叠覆盖以收全 12-02 与 12-03 批次。
