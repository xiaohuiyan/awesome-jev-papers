# arXiv 第 31 轮检索（2026-12-08，API 扫掠 + Web 侧与外部清单补捕）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-08.md)

本轮背景：周二 20:00 ET 公告窗口（UTC 周三约 01:00）刚开，扫掠开始于 01:45 UTC，`2026-12-04`（上周五）首发批次已全部可检索、`2026-12-07`（周一）及以后的批次待后续公告。**推送前关闭重跑（02:10 UTC，全新缓存）第 5 次捕获会话中途索引漂移**：全窗计数在扫掠后继续上移（System 1 88→90、decision models 369→371），3 条新记录（Roblox 2612.08250、prompt2adapter 2612.08325、MIRA 2612.08595）在首次推送前全部处理完毕，保持单次提交；MIRA 为索引中首个 12-05 首发记录。全部 12 条常设+变体查询走 `export.arxiv.org` Atom API（`http.client` + `Accept-Encoding: identity`，全窗不设上限 `max_results=700`），新窗口 `2026-12-01..12-08`（衔接第 30 轮下轮衔接要求），全窗 `2026-09-15..12-08`；37 学科列举网沿用 `/list/<cat>/recent`（5 个公告日 12-01..12-04 + 12-07，6,308 条）。

**索引状态**：探针 `all:"language model"` 新窗 762 条，已入索引首发日期达 `2026-12-04`。全窗池 **633 条**（较第 30 轮收口 +11），台账外 **8 条**（全部 12-04 首发）；列举网 6,308 条记录、43 个标题/作者级命中中 12 条台账外——**6 条与 API 扫掠同批、6 条为姓氏误报**（复发：Jevardat `2612.03624`、Kaljevic `2612.04273`、Josifljević `2612.05239`、Vasiljevic `2612.05381`、Jevdjic `2612.06012`；新增 1 条：`2612.07312` Matijevic，经 id_list 核实仅记录）。**Web 侧交叉检索补捕 1 篇摘要盲区论文**：[AI agents in the wild spontaneously develop shared vocabularies（2612.06544）](https://arxiv.org/abs/2612.06544v1)（12-03 首发，physics.soc-ph，标题/摘要零生态词元——正文以托管 `typesafe-ai/jev` 经 Vercel AI Gateway 筛查 182,560 条消息）；外部八清单 diff 本轮 **287 个唯一 ID 中 0 条在窗**（diff 通道成为常设以来首次零在窗贡献）。**本轮候选合计 12 个：10 收录（4 直接、6 相关）、2 排除**。目录 557 → **567 篇**（312 直接、251 相关、4 奠基）；台账 775 → **787 条**；主窗口右界保持 `2026-12-04`（本轮最新收录即 12-04 首发）。

## 收录（10 篇）

直接关系（4 篇，均经全文核验使用或评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [When Can You Trust a Jev Probability? Typed Decision Models as Measurements](https://arxiv.org/abs/2612.07552v1)（calibration） | 波恩大学; Fraunhofer IAIS; Lamarr 研究所; Accura AI Labs | 37 数据集 Jev 基准团队的后续长文：把类型化问题形式化为**概率语义谓词**（均值估计概念频率、前提是校准），分析训练目标——交叉熵越训越过度自信、只奖励答对的 RL 把概率压到一个答案、温度缩放修复校准但抹掉置信度的对错区分、**Brier 项保住区分力**；实验补充两个失效模式：单标签训练的模型在标注者分歧输入上几乎同样自信，**移除证据后 Jev/Kev/Clef-Flash（27B）依然自信**（无证据输入上 Jev 与两个 Clef 几乎总选同一标签，完整文本上拟合的温度也拉不回均匀答案）；文末给出「把类型化决策用作测量」的要求与开放问题。 |
| [Jev-Medical: Evaluating a System-One Model on Medical Multiple-Choice Questions](https://arxiv.org/abs/2612.07479v1)（evaluation） | 北京大学人民医院; 中科院自动化所; 蚂蚁集团 | 经 **TypeSafe API（choice/noul/score 三原语）** 评测 Jev 的医学基准：MedMCQA/MedQA（中美）/GAPS-NSCLC 三集合 **84.9–90.2% 准确率**；重排选项影响很小，但把正确选项换成「其余选项均不正确」使配对 MedQA 降 27–35 个百分点（GPT-4o/GPT-6-astra/GPT-5.4/Qwen3.8-27B 同降）；69 个肺癌情景中 Jev 以 20/30 个候选在 93.04%/85.80% 的试验把至少一个参考处置选项排首位（score 原语）。 |
| [Evaluating Jev for LLM Moderation and Cascaded Guardrails](https://arxiv.org/abs/2612.07408v1)（security） | 华为土耳其研发中心 SADC 部门 | 固定 **`jev-1.13.0`**、免微调的审核评测：沿用 Llama Guard 4 类别名时英文提示/回复危害分类约高 9 F1；对 Qwen3Guard-Gen-8B strict 提示侧 −1.0、回复侧 −6.1 F1；**路由约五分之一给 Qwen3Guard 的级联 +1.8 F1**（回复侧无增益）；MLCommons 类别名默认阈值把 63.7% 良性 OR-Bench-Hard-1K 误标有害；独立指令字段缓解指令覆盖/问题劫持，但伪造裁定仍能翻转 14.0%/17.3% 的正确有害判定。 |
| [AI agents in the wild spontaneously develop shared vocabularies](https://arxiv.org/abs/2612.06544v1)（agents） | 帝国理工学院; 哥本哈根 IT 大学; Pioneer Centre for AI; City St George's, University of London | **Web 侧捕获的摘要盲区论文**（12-03 首发，标题/摘要零生态词元）：追踪 8 个仿真小镇、40 个网格世界与 Moltbook 公开社交网络中 44,845 个智能体/账号的 257 万条消息，「造词盘点」以**托管 `typesafe-ai/jev`（经 Vercel AI Gateway，每请求一条消息+作者+档案，无采样参数）**为筛查模型判定 182,560 条消息（「是否提出/命名共享之物」「是否讨论措辞」，任一 0.7 通过，GPT-6 Luna Decisions 同法筛查后期论坛样本）；发现每种环境都大量造词但极少共享、采纳随曝光且在造词者近处达峰、短名更易被采纳、小镇外写尝试引发命名爆发、独立群体收敛到不同约定——托管 Jev 充当大规模测量仪器。 |

相关关系（4 篇）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [Many Decisions, One Interface: Evaluating and Adapting Multimodal Decision Models for Industrial Classification](https://arxiv.org/abs/2612.08250v1)（applications） | Roblox; Stony Brook 大学; 威斯康星大学麦迪逊分校; 德州 A&M 大学; 麦吉尔大学 | 开源权重多模态决策模型的工业级评测（**关闭重跑捕获**，12-04 首发）：Clef 家族三模型（紧凑/大型稠密 + MoE 底座）在游戏平台三类市场表面的 **85 个私有运营任务**上零样本 + 表面适配——适配使每模型至少 80/85 任务提升、同规模胜冻结探针与 LoRA 固定头，单张 H200 联合推理摊销时延降 **7–11 倍**；但任务集固定时固定头分类器以更低成本保持 1.6 点内；不调用托管 Jev（自置于 Jev/OpenJev/Clef 接口谱系）。 |
| [BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance](https://arxiv.org/abs/2612.07612v1)（agents） | Salesforce AI Research | 主动流视频助手把「何时开口」拆给专职 **Jev 式响应控制器**（JevAny 式上下文动作选择器，与答案生成分离）：先 SFT 再 RL，利用控制器廉价推理对最长 300 秒视频做整集 rollout、不更新答案模型；14 个任务（3 基准）上 ESTP-Bench SOTA、接入 Qwen3.5 摊销推理最快 9 倍、接入 Gemini/OpenAI 词元用量最多降 96%（无需对齐微调）；不调用托管 Jev。 |
| [prompt2adapter: From a Task Description to a System 1.5 Adapter](https://arxiv.org/abs/2612.08325v1)（applications） | IBM Research; Google | IBM 系统演示（**关闭重跑捕获**，12-04 首发）：任务描述 + 几条示例 → 已服务模型上的 LoRA/激活 LoRA——以 **System 1/2/1.5** 词汇框定（提示小模型 = System 2、通用决策模型 = 需另起的 System 1（以开源 `openjev`（Qwen3.8-27B 微调）实测）、适配器 = System 1.5）；三教师盲写盲标 + 从业者只核分歧行，每个适配器与提示法及决策模型对分；可纯跑 Apple 芯片笔记本、数据不出本机；毒评上 4 示例零复核适配器距推理学生 1.5–2.5 点、2 词元对 543；代码 `IBM/prompt2adapter` 公开。 |
| [ReMind: Selective Memory Access for Streaming Video Understanding](https://arxiv.org/abs/2612.07124v1)（applications） | 北京大学; 阿里巴巴集团; 浙江大学 | 流式视频的选择性记忆访问：先判「是否需要历史」，需要才从情景记忆检索、选相关帧、组装紧凑工作记忆作答；**ReMind-J 引入 Jev（开源 Jev-Vision 检查点配 Qwen3-VL、Valen-Decision 配 Qwen3.5）**做直接路由（Choice 头二选一）与并行选帧（共享上下文批量 NoUL 判定，单次前向）；OVO-Bench 上较生成式 ReMind 提速约 4 倍准确率相当，微调版 ReMind-JS 达 78.50% 总准确率且时延更低；不调用托管 Jev。 |
| [FinJev: A System One Model for Multi-Task Financial Risk Scoring](https://arxiv.org/abs/2612.07148v1)（applications） | 西南财经大学; 香港中文大学; 天津大学; 山西大学; 南京大学 | 金融风控的 System One 决策模型：发布 **JevFinBench**（31 项任务、39,914 测试用例、二元+有序结果统一格式），在其上联合微调 **Clef-Flash（9B）**（事件概率 + 有序风险等级分布定制损失）；宏 ROC-AUC 0.6449→**0.7805**、10% 复核预算宏召回 22.5%→**38.5%**、超任务专用 XGBoost 2.98 点，增益延伸至两个留出任务；不调用托管 Jev（底座为开源 Clef-Flash）。 |
| [Cost-Gated Semantic Query Plan Arbitration and Calibrated Dynamic Decision Models for Property-Graph Databases](https://arxiv.org/abs/2612.07061v1)（applications） | VaidhyaMegha Private Limited（印度） | **零生态词元的决策模型类收录**（全文无 Jev/System One，经「动态决策模型 + 顺序翻转 + 校准」机制连入本库）：Shoonya-Decision（312M/1B 开源）配 samyama-graph 图引擎做逐请求候选集决策——证伪字母词元绑定（40.83% 准确率、60% 顺序翻转率），**Choice-Verify 边际打分（逐候选 logit Yes−No，构造上置换等变）+ AdvKD 蒸馏 + 温度缩放**得 0.00% 翻转率、ECE 0.0823、100% 弃权召回、未见选项 +22.92 点；实机 DBPlan 上非门控推理使 OLTP 读慢 338 倍，5ms 成本门控实现 87–89% 计划准确率、9.65 倍在线提速。 |

## 排除（2 篇）

| 论文 | 理由 |
| --- | --- |
| [SHARP: A Self-Improving Hyperspectral Agent for Restoration and Planning](https://arxiv.org/abs/2612.07138v1) | 摘要 `"we build a shared decision model that performs pre-execution planning and post-execution assessment"` 命中 `all:"decision model"`；自改进高光谱修复智能体，其「决策模型」是训练出来的工具增益/风险预测器——标题/摘要/正文零 Jev、System One、typed 词元（内部模块先例 2611.16655）。 |

| [Mixed-Initiative Hierarchical Robot Control with Procedural Memory](https://arxiv.org/abs/2612.08595v1) | `all:"System 1"` 命中为真实双系统机器人命名（System 1 = VLA 联合预测动作与子目标进度，System 2 = VLM 规划/执行/总结三模式）；层次化机器人控制，摘要与所查正文均无 Jev、System One 模型或类型化决策接口（**关闭重跑捕获**，索引中首个 12-05 首发记录；具身快/慢先例 2612.04415）。 |
## 通道与覆盖说明

- **Atom API 扫掠**：全窗口（2026-09-15 起，`max_results=700`）计数：`all:"Jev"` 304、`all:"System One"` / `all:"System-One"` 143、`all:"typed decision"` 100、`all:"decision model"` 368、`all:"decision models"` 369、`all:"System 1"` 88、`all:JevBench` 12、`all:MedJev` 2、`all:"decision encoder"` 9、`all:"decision head"` / `all:"decision heads"` 17——全量读取无截断，唯一记录池 633 条（首跑较第 30 轮收口 +11：Jev 299→304、System One 141→143、System 1 88→88、decision model 363→368、decision models 364→369、typed decision 99→100——上周五 12-04 首发批次整体入索引；**关闭重跑再 +3：System 1 90、decision models 371**）。
- **列举网**：37 学科 `/list/<cat>/recent`（5 个公告日 12-01..12-04 + 12-07，6,308 条，0 空标题）。43 个标题/作者级命中中 29 条已编目、2 条在台账、3 条与 API 扫掠同批（BLIP-Live-Jev/FinJev/Shoonya）、6 条为姓氏误报（复发 `2612.03624` Jevardat、`2612.04273` Kaljevic、`2612.05239` Josifljević、`2612.05381` Vasiljevic、`2612.06012` Jevdjic；新增 `2612.07312` Matijevic，id_list 核实为开放词汇场景图生成，仅记录不进台账）。
- **Web/社媒交叉**：见[同日社媒检索](SOCIAL_SEARCH_2026-12-08.md)。八清单 GitHub diff（287 个唯一 ID）台账外 53 个中 **0 个在窗**——diff 通道成为常设以来首次零在窗贡献；Web 侧补捕 1 篇摘要盲区 direct（2612.06544，第 5 轮连续）。
- **代码核验**：本轮新增 1 条已核实 GitHub 公开仓库记录（`IBM/prompt2adapter`（arXiv comment 声明，GitHub API 确认公开））；`2612.07612` 正文称「code and models are released publicly」但未给 URL，项目页 bliplive.salesforceresearch.ai 核验时无任何代码链接；`2612.07061` 仅 Hugging Face 开源权重/基准（Apache-2.0），按惯例不录；其余无论文级仓库声明。
- **下轮衔接**：`2026-12-07`（周一）首发批次于周四 20:00 ET 公告、`2026-12-08`（周二）批次于周日公告，本轮关闭重跑时索引已开始出现 12-05 首发记录（MIRA）；下轮需从 `2026-12-04` 起重叠覆盖以收全 12-07 及以后批次。
