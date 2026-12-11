# arXiv 第 32 轮检索（2026-12-11，API 扫掠 + 列举网 + Web 侧与外部清单交叉）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-11.md)

本轮背景：周四 20:00 ET 公告窗口（UTC 周五约 01:00）刚开，扫掠开始于 01:45 UTC，探针 `all:"language model"` 新窗（12-04..12-11）**899 条**、索引中首发日期已达 **`2026-12-09`**（18:51 UTC）——周一 12-07 批次整体入索引，周三 12-09 的部分首发也已可检索（第 6 轮观察到公告前即入索引）。全部 12 条常设+变体查询走 `export.arxiv.org` Atom API（`http.client` + `Accept-Encoding: identity`，全窗不设上限 `max_results=700`），新窗口 `2026-12-04..12-11`（衔接第 31 轮下轮衔接要求），全窗 `2026-09-15..12-11`；37 学科列举网沿用 `/list/<cat>/recent`（5 个公告日 12-04..12-09，6,065 条）。

**索引状态**：全窗池 **674 条**（较第 31 轮收口 +41），计数整体上移（Jev 304→**318**、System One 143→**149**、System 1 90→**98**、decision model 368→**395**、decision models 371→**396**、typed decision 100→**103**、JevBench 12→15、decision encoder 9→10、decision head 17→17）——12-05 至 12-09 五个公告批次整体落地，是第 26 轮以来最大的单轮移动。台账外 **39 条**（首发 12-02 至 12-09，含两条 12 月编号却记录 10 月首发的异常记录 2612.11744/2612.11745，已经 id_list API 复核）。列举网 6,065 条记录、39 个标题/作者级命中中 27 条台账外——**11 条与 API 扫掠同批、8 条为姓氏误报**（复发：Josifljević `2612.05239`、Vasiljevic `2612.05381`、Jevdjic `2612.06012`、Matijevic `2612.07312`；新增 4 条：`2612.09258` Jevita Potheegadoo（名）、`2612.13986`/`2612.14076` Sladojevic、`2612.14017` Gligorijević，均经 id_list 核实仅记录）。**外部八清单 diff 本轮 293 个唯一 ID 中 2 条在窗**（`2612.10543` gwskills、`2612.11370` Careful with your Decisions——与扫掠同批收录，diff 通道恢复在窗贡献）；Web 侧交叉检索提前确认了 `2612.09244`/`2612.15110` 等多篇（见[同日社媒检索](SOCIAL_SEARCH_2026-12-11.md)）。**本轮候选合计 39 个：26 收录（14 直接、12 相关）、13 排除**。目录 567 → **593 篇**（326 直接、263 相关、4 奠基）；台账 787 → **826 条**；主窗口右界 `2026-12-04` → **`2026-12-09`**（本轮最新收录即 12-09 首发的三篇）。

## 收录（26 篇）

直接关系（14 篇，均经全文核验使用或评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [System One Decision Models Match or Outperform LLM Judges in Physician-Validated Rubric Grading](https://arxiv.org/abs/2612.09244v1)（evaluation） | Ashoka 大学 CRASH Lab | 「AI 医生」对话按医生评分细则打分：7 个 System One 决策模型 + 2 个 LLM 裁判对照医生主导评分（8,496 条评定、180 段对话、10 罕见病、印度多语）；**Jev 1.14（经 OpenRouter 的 typesafe/jev-1.14）一致率 98.0% 胜 Gemini 3.8 Flash 的 94.0%**，全量评分成本 0.21 美元 vs 15 美元、每段 11 秒 vs 130 秒。 |
| [TableJEV: Evaluating and Adapting Typed-Decision Models for Tabular Classification](https://arxiv.org/abs/2612.09765v2)（evaluation） | 网商银行（MYBank）; 浙江大学 | 类型化决策模型的表格分类评测：12 数据集零样本（开源+闭源含托管 Jev）对照 LLM 与梯度提升树，AUC/AP/宏 F1/时延 + 规模、格式、示例、推理模式与 SFT 研究——**决策模型零样本平均分最高但多数数据集不敌训练过的树**；均衡数据增强最有效；发布 TableJEV-SFT 检查点与代码。 |
| [Can Decision Models Authorize Actions Safely When Visual Relations Change?](https://arxiv.org/abs/2612.10068v1)（security） | 南方科技大学; Affirm; 独立研究者 | 视觉关系漂移下的授权安全：8 模板 × 576 留出配对（事件顺序/空间关系/信息可达/适用规则），**Jev 1.14（TypeSafe API）在 12 组中 7 组修复充分后转批准、但其中 5 组另一要求未满足仍批准**；GPT-6.1 Sol 更准但更贵；预测事实引入不安全批准、核验事实纠正但引入误拦截。 |
| [gwskills: Curated skills and low-cost Jev routing close the weak-to-frontier agent gap](https://arxiv.org/abs/2612.10543v1)（applications） | 德州大学奥斯汀分校; 普林斯顿大学 | 引力波科研智能体的技能选择研究：满 112 技能库后智能体不再加载精选技能；**轻量 Jev 路由器（会话前逐技能问一个 yes/no，选 p≥0.5 的至多四个）在全部四任务恢复技能加载**，SkillsBench 上 8%→96%；精选技能 + 工具环让 Claude Haiku 4.5 追平专家基线（误差降 2.5 个数量级）。 |
| [Checkpoints and Rollbacks: Towards Operational Governance in Agentic AI Networking in 6G](https://arxiv.org/abs/2612.11301v1)（applications） | 布伦瑞克工业大学 | 6G 智能体网络的运营治理：分层多智能体意图式系统中**Jev 取代 LLM 做「动作-智能体」映射决策**，域智能体仅经类型化工具行动、逐变更打检查点、检查不过即回滚；仿真 6G 测试台上不安全运行 25–32%→1–2%、词元省 2.5–3 倍；Jev 映射快 7 倍略更准但置信未校准；25–29% 的 PASS 汇报未被独立 oracle 确认。 |
| [VLX-Decide: A System One Model for Multimodal Agents](https://arxiv.org/abs/2612.11416v2)（agents） | Om AI Research | 跨数字/物理环境的 System 1 决策模型技术报告：**读出混合 MoR**（答案码预测 + 学习门控逐候选匹配，≥10 候选题 +4.1 点）+ 递归自我改进 RSI 训练 2B/27B（2B 在 Decision Index 文本轨 35.3→64.5）；发布 **MADI**（4,400 图像/视频决策、六项接地能力），27B 模型六项全胜 29 基线（含经托管 API 评测的 Jev 1.14、Gemini Decision 1、GPT-6 Luna Decisions）。 |
| [Action Decision Models for Computer Use](https://arxiv.org/abs/2612.11711v2)（agents） | 华盛顿大学; 波士顿大学; 南加州大学; 2077AI; Ai2; 北卡罗来纳大学教堂山分校 | 计算机使用的动作决策模型（ADM）：特权前瞻教师比较竞争动作短续写、学生仅凭观测与历史学动作偏好，可复用于测试时扩展与演员改进；三 Web 基准 +5~7.2%、Qwen3.5-9B SFT 达 OSWorld-Verified 60.1%、4M 小头省 40% FLOPs；**Jev 1.13.0 以 jev-ultrafast 框架作执行智能体，ADM-4B 每步从 Jev 前五动作挑选使其 WebVoyager 成功率近乎翻倍（61/595→121/595）**。 |
| [Where Decisions End and Generation Begins: Discriminative Decision Primitives for Medical Agents](https://arxiv.org/abs/2612.11744v1)（evaluation） | 香港中文大学; 西湖大学 | 医疗智能体的「低熵决策」论：九类只需选一的步骤交由判别式模型打分——发布 **MedDecisionBench**（18 轨 9,310 题），**Jev 对照 gpt-5.6-sol 共 18,620 次调用**：四轨统计等价、一轨显著领先，18 轨均值 0.758 vs 0.790、成本低 228 倍、时延低 10 倍以上；置信级联 152 例闭环成本 59%、成功率 −2.0 点（90% 区间 −6.9~+3.0）。 |
| [Decision Models on Bengali: Accuracy, Calibration and Robustness to Romanization](https://arxiv.org/abs/2612.11745v1)（evaluation） | 贾汉吉尔纳加尔大学 | 五项孟加拉语任务零样本评测：**1 托管（Jev）+ 10 开源决策模型 + 1 通用 LM**——Jev 全五任务最高（Belebele 0.918）；规则罗马化平均降 13.5–35.9 点且 12 系统排名不变；温度缩放在全部 26 个模型-任务格降 ECE（9 系统）。 |
| [Decision Models Are Fast but Lenient Judges](https://arxiv.org/abs/2612.12159v1)（evaluation） | Scale AI | 决策模型作裁判的「宽松」失效：六个闭源设置全对的 97 题上，**Jev（jev-1.13.0）仅拒绝 63.4% 错误回答**（开推理的 gpt-6-luna 93.7%）；改提示/给选项/去推理步骤无助，给可信参考答案显著改善；Kev vs Qwen 对照显示判别力提升可与更宽默认裁定共存——强分类 ≠ 可靠核验。 |
| [Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing](https://arxiv.org/abs/2612.12523v1)（agents） | Hemanth HM（个人，h3manth.com） | 大工具目录（60–443+ schema）的校准剪枝三层执行：**TurboQuant 离线检索器（纯 JS 0.106 ms@100 工具）+ 端上 WebGPU/WASM 决策模型 + 云端 TypeSafe System One（Jev）**（τ=0.85 置信门控绕过 LLM）；BFCL_v3 443 工具上两段 Jev 达 99.5%/100.0%/99.5%；1,610 场 Claude Code 实测延迟式 Jev Top-5 剪枝把暖缓存成本减半。 |
| [YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video](https://arxiv.org/abs/2612.13112v1)（applications） | 里斯本高等理工学院 ISR; 哈利法大学 | 「You Only Jev Once」：行车视频核验修正开放地图道路属性——**向 Jev 提一组带声明选项的固定问题、每帧一次调用答全部问题**，相机 + 手机 GPS、免训练、换城只需改问题清单；OCR 作第二读取器，置信级联决定采纳/转 OCR/返回未知；代码 MIT + OSM 数据公开。 |
| [VisualDecision: Stability of Visual Decision Models](https://arxiv.org/abs/2612.14465v1)（evaluation） | 清华大学; 南加州大学; 北京大学; Stevens; 香港大学; Inkmind.AI | 视觉决策模型稳定性基准：386 题 × 4 族 17 种保证据变换 = 5,561 变体（三位盲标注者核验）；**13 个原生决策/贪心生成部署（含托管 JEV 1.14.0、GPT-6 Luna Decisions）**——聚合准确率掩盖大量正确性翻转（GPT-6 Luna 净降 0.40 点却有 5.32% 配对翻转）；JEV 1.14.0 原始重复不一致率 77.1%（Qwen3.5-9B 67.6%）。 |
| [Graph-Based Evidence Retrieval and System 1 Decisions for Insurance Question Answering in Persian and English](https://arxiv.org/abs/2612.15075v1)（applications） | K. N. Toosi 理工大学（伊朗） | 波斯语/英语保险 RAG 四流水线：图扩展使完整证据召回 +28.5/+28 点；**P3 置信门控分支路由比较五个 System 1 模型（含 Jev，路由表记 typesafe/jev-1.14 准确率 92.0%/86.0%）**；P4 以 System 1 模型对十个扩展证据单元重排保留四个。 |

相关关系（12 篇）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [TRACE-J: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation](https://arxiv.org/abs/2612.08977v1)（agents） | 北京理工大学; 西湖大学 | VLN 三组件治三难：**OC-Jev（顺序校准的 Jev 式决策，首词元打分 + 顺序校准聚合）**缓解候选顺序偏置并降时延；可修订经验图 REG 连接子任务状态与证据/前驱依赖；选择性完成验证 SCV 定向审计先确证再撤回；R2R-CE 54.2% SR（超最强全切分基线 5.3 点）、航点决策 0.43 秒；不调用托管 Jev。 |
| [JEV-WAM: In-Context Learning from Human Ego Demonstrations](https://arxiv.org/abs/2612.09104v1)（agents） | （未列单位） | 单段徒手视频的跨具身上下文模仿：人手与机器人演示统一编码为 EGO 虚拟夹爪序列；**JEV（基于 Qwen3.5-4B VLM、遵循 Jev「在候选中离散选择不生成文本」的决策模块）闭环选段**，世界动作模型执行；RoboTwin 2.0 未见场景 63.1%、留出任务 36.4%（超最强基线 16.2/15.0 点）；不调用托管 Jev。 |
| [B-TreeWM: A Watermark for LLM-Based Structured Decision Models](https://arxiv.org/abs/2612.10683v1)（security） | 厦门大学马来西亚分校; 新加坡国立大学 | 结构化决策模型（SDM）水印：文本/轨迹/分类器水印在单趟决策元组上失效，容量改在**近平局决策边际与拓扑约束受挫**——关键盲最小边际扫描 + 联合密钥解码（树 DP + SimHash 上下文 ε 信任域）；三基准（Elephant-1 等）被动检测功效 1.000、中位 p 值最强 10^7 倍、亚毫秒、零 schema 违反；不调用托管 Jev。 |
| [Semantic Decision Models Fused with Crystal Graphs for Materials Property Prediction](https://arxiv.org/abs/2612.11173v1)（applications） | 香港科技大学 | 紧凑决策模型（0.6B–4B，JevEmbed/THIS-THAT/Decider 读出）做材料性质预测并与 3D 晶体图 GNN 融合：单独决策模型追平专用预测器与同规模生成 LLM，2B→0.6B 时延降 38%；冻结语言 + 几何轻量融合六组合全胜、NLL 最多降 12%；置信优先 80% 候选使误分类降 27–28%；代码 MIT。 |
| [Careful with your Decisions: Attacking LLMs with Shared-backbone Decision Models](https://arxiv.org/abs/2612.11370v1)（security） | 鲁汶大学; Blue41 | 新攻击面：**与提供商 LLM 共享底座的决策模型是黑盒攻击的有效代理**——接入既有攻击方法在越狱/提示注入/蒸馏上显著减少对目标 LLM 的查询与成本；暴露共享底座 DM 还泄漏类似词元概率的信号；以 OpenAI 与 Gemini Decisions API 在生产 LLM 上演示；Jev 仅现于参考文献（TypeSafe 无自家 LLM）。 |
| [AnyContrast: Representing Anything with General-Purpose Contrastive Supervision](https://arxiv.org/abs/2612.11604v1)（architecture） | 中佛罗里达大学; Meta AI | 通用 MoE 嵌入器按任务指令**统一双编码器检索与 Jev 式决策（在提示列出的选项中选择）**：任务相关对比学习同时适配损失与负采样；仅 38M 样本训练，在 MMEB-V2/V3、MTEB、MVEB、RTEB、MRMR、VLA 细粒度检索与 JEVBench/MMLU-Pro/MMMU-Pro 上 SOTA 或有竞争力；不调用托管 Jev。 |
| [Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent](https://arxiv.org/abs/2612.11850v1)（applications） | XON（土耳其） | 在产终端编码智能体 puq code 的成本解剖：优化（缓存布局、工具输出摘要）与决策（工具/搜索/努力档/模型路由，**交给一个「多选题 + 逐选项概率」的小决策模型**）两类杠杆；优化使 Opus 5.5 十二轮会话降 51%、决策省最多（努力档高→中降 17–40%）而全部决策成本不足 0.1%；四类缺陷悄悄重复计费、用量报表两个数字即可暴露；单轮增益落到会话归零于噪声。 |
| [DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs](https://arxiv.org/abs/2612.12067v1)（agents） | Interval | 以小决策模型执行流程图：图定允许动作、模型作分类器逐问选择，**强制**流程步骤而非指引 LLM；两基准上生成式 LLM 基线每正确答案推理成本是配 9B Elephant-1 的 9–170 倍；LoRA 适配或选择性升级到推理模型可再提准并压成本；不调用托管 Jev（执行器为开源 Elephant-1）。 |
| [Nullspan: Single-Pass Grounded Extraction, Calibrated Abstention, and Tree-Isolated 8K Typed Decisions](https://arxiv.org/abs/2612.12539v1)（applications） | Hemanth HM（个人，h3manth.com） | 零输出词元的双引擎编码器：345M ELECTRA 抽取头（字符偏移指针 + 弃权 + BIO + 10 路路由 + 分位头）与 395M ModernBERT System One 引擎（**树隔离并行选项掩码，跨选项零旋转泄漏、选项顺序精确置换不变 <1e-7**）；NullspanBench 封存池 94.5%@0.248 ms、全量 SQuAD v2.0 87.09% EM、LocalLLaMA/typed-decisions 79.00%、**JevBench Easy 100%**；零生态词元的机制类收录。 |
| [Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks](https://arxiv.org/abs/2612.14239v1)（architecture） | Apple | 0.8B 在职学习：System 1 从冻结第 7 层库取 50 候选、单趟排序，异步教师为漂移感知子集打标驱动前向 KL 训练；19 语言基准均值 **.675 超 27B 教师（.664）**、每 GPU 196 docs/s（快 69 倍）、前 200 查询收敛教师差距 .63；基准表自置于开源决策模型生态（Laya/Kev/Jeva/SemIf/Cygnet，含污染检查）；「代码将开源」暂无 URL。 |
| [RFGPT-S1: Toward System-One Radio-Frequency Language Models](https://arxiv.org/abs/2612.14949v1)（applications） | 哈利法大学; 港科大; 澳门理工; 洛林大学; 南航 | 射频语言的系统一模型：利用 RF 感知答案空间有限的结构，**跨任务共享单头把观测表征映射为允许答案分布**；两段式转换（先微调底座识信号、再在未见观测上拟合头保校准）；H200 上比自回归快 9–14 倍（工作站上最快 31 倍）、14 任务追平生成准确率；引用 Jev 确立框架；不调用托管 Jev。 |
| [JevPTS: Prefill Time Scaling for System-1 Decision Models](https://arxiv.org/abs/2612.15110v1)（architecture） | 北京航空航天大学; 清华大学; 百度 | 决策模型的预填充期缩放：**免训练重读决策相关字段（不生成词元）+ 单次最终读出**，较原生布局 32 项评测分改进 29 项；混合预算训练 JevPTS-Adaptation 在 JevBench 达 **90.48%** 胜全部基线（朴素损失追平复杂训练的 Eikos）；实验在 Qwen3.5-4B 底座开源决策模型（Eikos/Trutina）上；不调用托管 Jev。 |

## 排除（13 篇）

| 论文 | 理由 |
| --- | --- |
| [RELACE](https://arxiv.org/abs/2610.07349v2) | 全窗掉队记录：理论节「simple binary-decision model」命中 `all:"decision model"`；RL 信用分配框架，经典决策理论词元，零生态词元。 |
| [What Should a Navigator Remember?](https://arxiv.org/abs/2610.38318v3) | 全窗掉队记录（v3 更新）：「decision model」为其导航内部模块；零生态词元（内部模块先例 2611.16655）。 |
| [Uncertainty Is Not Always the Value of Computation](https://arxiv.org/abs/2612.09562v1) | 「two-stage binary Gaussian decision model」；合成证据分配理论，明确「不评估语言模型」；经典决策理论词元。 |
| [Game Agents Are Zero-Shot Robot Agents](https://arxiv.org/abs/2612.10228v1) | 「adaptive System-1/System-2 reasoning」；机器人双系统词汇误报，零类型化决策内容。 |
| [Tabular-Language Predictor](https://arxiv.org/abs/2612.11190v1) | 「its language/decision model components」指其 LLM/表格基线；多模态表格上下文学习模型，零生态词元。 |
| [A Task-Level Analysis of Terminal-Bench-Science](https://arxiv.org/abs/2612.11203v3) | `all:"decision encoder"` 误报；且 comment 记录作者已撤稿（基准污染反馈）。 |
| [Information-Exploration Duality Under Identification](https://arxiv.org/abs/2612.11287v2) | 「scalar repeated-decision model」；自适应控制 regret 理论（Rocq 机检证明），经典决策理论词元。 |
| [SpaVLA](https://arxiv.org/abs/2612.11628v1) | 「System 1」；空间增强 VLA 机器人的双系统架构词汇，机器人双过程误报。 |
| [Orthogonal Scaling in Agentic AI (YPipe)](https://arxiv.org/abs/2612.11826v1) | 「System 1 SLM + System 2 符号验证」；神经符号平台工作预印本，双过程词汇误报、无类型化决策接口。 |
| [Model underspecification…water scarcity](https://arxiv.org/abs/2612.11847v1) | `all:"System One"` 模糊短语误报；水文 XAI 欠定研究，零生态内容。 |
| [Human Understanding at Machine Speed](https://arxiv.org/abs/2612.13798v1) | 标题「A Decision Model of Research Comprehension」；研究理解的决策论模型（模拟读者、明确未实现），经典决策理论用法。 |
| [Large Language Models Can Edit Robot Policies in Weight Space](https://arxiv.org/abs/2612.14417v1) | 「System 1」指机器人双系统栈的低层控制；LLM 权重编辑,机器人双过程误报。 |
| [RoboEscape](https://arxiv.org/abs/2612.14646v1) | 「System 1」指双系统 VLA 的执行器；物理密室逃脱诊断基准，机器人双过程误报。 |

## 通道与覆盖说明

- **Atom API 扫掠**：全窗口（2026-09-15 起，`max_results=700`）计数：`all:"Jev"` 318、`all:"System One"` / `all:"System-One"` 149、`all:"typed decision"` 103、`all:"decision model"` 395、`all:"decision models"` 396、`all:"System 1"` 98、`all:JevBench` 15、`all:MedJev` 2、`all:"decision encoder"` 10、`all:"decision head"` / `all:"decision heads"` 17——全量读取无截断，唯一记录池 674 条（较第 31 轮收口 +41，为第 26 轮以来最大单轮移动：Jev 304→318、System One 143→149、System 1 90→98、decision model 368→395、decision models 371→396、typed decision 100→103）。新窗（12-04..12-11）探针 899 条、索引首发日期达 12-09。
- **列举网**：37 学科 `/list/<cat>/recent`（5 个公告日 12-04..12-09，6,065 条，0 空标题）。39 个标题/作者级命中中 12 条已编目、11 条与 API 扫掠同批、8 条为姓氏/名字误报（复发 `2612.05239` Josifljević、`2612.05381` Vasiljevic、`2612.06012` Jevdjic、`2612.07312` Matijevic；新增 `2612.09258` Jevita（名，Potheegadoo）、`2612.13986`/`2612.14076` Sladojevic、`2612.14017` Gligorijević，均 id_list 核实后仅记录）。
- **Web/社媒交叉**：见[同日社媒检索](SOCIAL_SEARCH_2026-12-11.md)。八清单 GitHub diff（293 个唯一 ID）台账外 55 个中 **2 个在窗**（2612.10543、2612.11370，均与扫掠同批收录）——diff 通道恢复在窗贡献；Web 侧提前确认了 2612.09244、2612.11416、2612.15110 等多篇并率先给出 6 个新 ID。
- **异常记录**：`2612.11744` / `2612.11745` 为 12 月编号却记录 2026-10-23/24 首发（Atom feed 与 id_list API 一致），照实收录并在摘要中注明。
- **代码核验**：本轮新增 **11** 个仓库记录（201→212）：TableJEV、gwskills、indic-bench、MatDecision、action-decision-models、system-one-testing-for-bengali、VLX-Decide、yojo、tool-prune、nullspan、VisualDecision——全部 GitHub API 确认公开。Knack 称「Code will be open source」但无 URL，按惯例不录；DeciderGraph 引用的 vikm2o/proceduralgraph 为第三方基线复现，非作者仓库。
- **下轮衔接**：`2026-12-10`（周三）首发批次预计周日 20:00 ET 公告，本轮索引已含部分 12-09 首发；下轮从 `2026-12-09` 起重叠覆盖。
- **推送前关闭重跑**：02:12 UTC（全新缓存）重跑全部 24 条查询——全窗计数与扫掠完全一致（Jev 318、decision model 395、System 1 98 等），台账外（含本轮已处理集）**0 条新增**：连续 5 轮的会话内索引漂移本轮未再现，单次提交收口。
