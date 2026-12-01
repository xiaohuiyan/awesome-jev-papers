# arXiv 第 26 轮检索（2026-11-30–12-01，两段式收口）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-01.md)

本轮为目录建立以来**最大单轮收录**，且是首个两段式收口的轮次。**第一段（11-30 ~01:43 UTC）**：探针显示搜索索引停在 11-25，新窗口 11-25..11-30 仅命中 2 条已编目同窗记录，全窗口重扫池 541 条、0 台账外；列举网（11-24..11-30，日×类分片）11-26 之后零记录；但**社媒轨道浮出新的第五份外部论文清单** `Eurekaleo/awesome-jev-survey`，其与目录+台账的 diff 暴露 18 个**窗口内**遗漏，另有新采用的 `all:"decision head(s)"` 变体（由该清单暴露的 2609.35039 措辞反推，全窗口 16 条：13 已编目、3 台账外）——会话在抓取 7 篇候选全文后中断，未及筛选。**第二段（12-01 ~01:55 UTC 收口）**：重跑十条常设+变体查询发现**索引已移动到 11-27**——周日 20:00 ET 批次在 11-30 首扫后才落地（首扫后约 24 小时），新窗口直接命中 **17 条**去重记录（11-25: 3、11-26: 9、11-27: 5），其中 **15 条台账外**（11-26/11-27 首发）；全窗口重扫（2026-09-15 起，不设取回上限）把池扩至 **556 条**。**本轮候选合计 37 个：30 收录（6 直接、24 相关）、7 排除**。目录 481 → **511 篇**（288 直接、219 相关、4 奠基）；台账 670 → **707 条**（511 收录、194 排除、2 待核实）；**主窗口右界移至 2026-11-27**。

**全窗口计数与上轮收尾对比**：`all:"Jev"` 275→280、`all:"decision model"` 315→326、`all:"decision models"` 316→327、`all:"System One"` 130→131、`all:"System-One"` 130→131、`all:"typed decision"` 91→92、`all:"System 1"` 73→75、`all:JevBench` 10（持平）、`all:MedJev` 2（持平）、`all:"decision encoder"` 8（持平）——全部移动由迟到的 11-26/11-27 批次解释，无更名/掉 token 记录。

**候选来源**：周日批次 15（12 收录、3 排除）；Eurekaleo 窗口内遗漏 18（16 收录、2 排除）；decision-head 变体 2（全部收录，2609.35039 已计入 Eurekaleo 组）；yibie 项目清单 1（排除）；四清单对照补筛 1（排除）。

## 收录（30 篇）

直接关系（6 篇，均经全文核验使用/评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [Jev 重排可复现性研究](https://arxiv.org/abs/2611.37664v1)（evaluation） | University of Toronto; UC Berkeley | 把三种重排范式映射到 Jev 类型化原语，jev-1.13.0 每调用核验模型 ID：Score 模式与 GPT-4o-mini 相当且最高 28 倍提速、省 80% 成本；**列表式 Choice 在长尾段落分布上对 Jev 与生成式模型都灾难性失败**。 |
| [Delegate or Pay](https://arxiv.org/abs/2611.37204v1)（agents） | University of Southern Denmark | 知识图谱问答的逐实体阅读选择交给决策模型，LLM 导航器只看紧凑摘要：四个 Freebase 基准追平最强免训练智能体而 LLM 少读 4–6 倍 token；导航器可换成 OpenRouter 的 Jev-1.14。 |
| [流失意图检测](https://arxiv.org/abs/2611.35810v1)（applications） | Hochschule Bielefeld; Georg-August-Universität Göttingen | Swisscom 语料上 Jev 1.14（TypeSafe API）等 TDM 对比 LLM 与微调 DeBERTa：5% 保证错误率下 **Jev 可自动决策 53% 的意图查询**，每次预测记录服务版本。 |
| [BLaDe](https://arxiv.org/abs/2611.35411v1)（architecture） | The University of Texas at Austin | 规划间隔的决策=贝叶斯推断：托管 Jev（jev-1.13.0）、d3、Kev 三个执行体在三种上下文下的回答按单权重 w 合成，免训练把平均成功率 14.76%→40.38%。 |
| [决策模型当重排器](https://arxiv.org/abs/2611.35121v1)（applications） | Swietelsky AG | 12 家厂商 19 个决策模型（Jev 1.13 是 OpenRouter 首个决策模型）的 22 种重排配置 vs 九个专用重排器、35 个测试集：Perplexity Decider 以 20–45% 成本打平最强商用重排。 |
| [Gleipnir](https://arxiv.org/abs/2611.35673v1)（security） | Safe AI Netherlands; Independent | 单遍前向的 AI 控制监控器蒸馏自前沿教师，27B 追平最强推理监控器（0.951 vs 0.942 pAUROC@20）；对比表评测托管 Jev 1.13/1.14 等商用决策监控器。 |

相关方法（24 篇，经全文核验均未评测托管 Jev）：architecture 6（[JAMS](https://arxiv.org/abs/2611.37474v1)、[LightDecision-1](https://arxiv.org/abs/2611.37375v1)、[Bartleby-1.2](https://arxiv.org/abs/2611.36690v1)、[Seq-BnB](https://arxiv.org/abs/2610.14835v1)、[校准感知 RL](https://arxiv.org/abs/2601.13284v1)、[Efficient Calibration for Decision Making](https://arxiv.org/abs/2511.13699v1)——后者入 calibration）、evaluation 3（[Jevidence](https://arxiv.org/abs/2611.36493v1)、[The Calibration Floor](https://arxiv.org/abs/2608.04355v1)、[响应契约](https://arxiv.org/abs/2609.07305v1)）、calibration 8（[PhantomFill](https://arxiv.org/abs/2607.20492v2)、[金融 NER 选择性预测](https://arxiv.org/abs/2608.19558v2)、[Conformity Breaks Conformal](https://arxiv.org/abs/2609.04445v1)、[视频 QA 可靠性](https://arxiv.org/abs/2609.13288v2)、[RCDH](https://arxiv.org/abs/2609.35039v1)、[Fiorillo 校准证据推断](https://arxiv.org/abs/2610.07019v2) 等）、agents 5（[Plug-in Decision Heads](https://arxiv.org/abs/2610.20107v1)、[MemJev](https://arxiv.org/abs/2611.35688v1)、[GUI-JEV](https://arxiv.org/abs/2611.35786v1)、[Entity Binding Failures](https://arxiv.org/abs/2606.30531v1)、[When to Call an LLM](https://arxiv.org/abs/2609.17977v1)）、security 3（[VLM 置信门攻击](https://arxiv.org/abs/2608.06571v2)、[GateDrain](https://arxiv.org/abs/2609.33992v1)、[schema 描述权重](https://arxiv.org/abs/2608.08254v1)）、applications 1（[CrystalJev](https://arxiv.org/abs/2610.06985v2)，材料发现）。

## 排除（7 条，逐条核验后记入台账）

[2604.25359](https://arxiv.org/abs/2604.25359v1)（结构化输出生成基准，非选择读出）；[2608.20630](https://arxiv.org/abs/2608.20630v1)（SAGE，v1 提交次日被作者撤回，无可用全文，留作再提交线索）；[2610.13239](https://arxiv.org/abs/2610.13239v1)（Jag，连续框回归，无决策接口）；[2610.07766](https://arxiv.org/abs/2610.07766v6)（OTel 电信资源，v6 正文无 Jev/System One/决策模型措辞——清单描述中的 JevBench 与 /v1/systemone 说法仅存在于项目网页）；[2611.35995](https://arxiv.org/abs/2611.35995v1)（CoE-Agent，「决策模型」实为蒸馏 RL 策略）；[2611.36517](https://arxiv.org/abs/2611.36517v1)（ZETA，双过程游戏智能体，无类型化决策接口）；[2611.36834](https://arxiv.org/abs/2611.36834v1)（HoloNav-0，「导航决策模型」为泛称，全文无选项概率读出）。

## 代码仓库

新增 **9** 个已核实作者公开仓库（GitHub API/页面确认可达）：[JevRerank](https://github.com/alirezamirrokni/JevRerank)、[lightdecision-1](https://github.com/LightDecision/lightdecision-1)、[EntityBindingFailures](https://github.com/R-Suresh/EntityBindingFailures)、[vlm-confidence-attacks](https://github.com/Ledengary/vlm-confidence-attacks)、[prompt-placement-eval](https://github.com/alina-lin-phd/prompt-placement-eval)、[conformity-breaks-conformal](https://github.com/yibo-hu-lab/conformity-breaks-conformal)、[video-hallucination-diagnosis](https://github.com/sydney-machine-learning/video-hallucination-diagnosis)、[fiorillo](https://github.com/johann-e-li/fiorillo)、[GUI-JEV-REPO](https://github.com/XD111ds/GUI-JEV-REPO)。代码仓库总数 169 → **178**。**不可达案例**：2611.35810 作者印刷的 `github.com/fabian-lu/churn-typed-decision-models` 返回 404（用户存在、仓库名不可达），按既定政策**保持未核实**；2611.35673（Gleipnir）与 2608.04355（Calibration Floor）仅声明发布（项目页 / 「released alongside the paper」无 URL），不计入已核实代码。

## 列举网（第二段，11-25..12-01）

37 分类 × 7 天分片、**全部重新抓取不播种**：2,609 条记录（11-25: **920**、11-26: 759、11-27: 782、11-28: 148、11-29..12-01: 0）。**教训记录**：11-30 首扫的列举网播种了第 25 轮的 11-25 分片缓存（762 条），遗漏了晚索引的 2611.35121——本轮全新重抓后 11-25 池增至 920 条、找回该记录。标题/作者级命中 15 条 = 2 条已编目（11-25 同窗）+ 10 条与本轮 API 扫描完全重合的批次候选 + **3 条姓氏误报**（2611.34825 Gjorgjevikj 复现；新增 2611.36039 Spasojevic「Clinical Reports Are Not Image Captions」与 2611.36630 Djidjev「LoRU: Uncertainty Is Relative in LLM Hallucination Detection」——后者经 id_list 摘要核实为主题相邻但无决策接口，按第 23 轮协议只记日志不入台账）。1 个分片在反复 429 后失败（20261201 physics.chem-ph；类别与本目录无关，API 扫描与其余分片覆盖）。

## 版本漂移

**61** 条已编目论文在本轮池中以比 pin 版本更新的 arXiv 版本重新出现（第 23–25 轮为 59 条），按既定政策条目保持 pin 至逐条复审。

## 覆盖说明

周日批次于首扫后约 24 小时才进入搜索索引（11-30 ~01:43 UTC 首扫时索引停在 11-25，12-01 ~01:55 UTC 收口时已到 11-27）；11-28 有 148 条首发已见于列举网但未进搜索索引。**下一轮须自 11-27 起重复覆盖**，并优先复查 11-28..12-01 日期段。

## 收尾补录（索引在会话内继续移动）

按第 20–25 轮流程在文档渲染后重跑十条常设+变体查询（02:43–02:58 UTC，全新缓存 `.cache/round26_close2`，不设上限）：新窗口计数与首过完全一致，但**全窗口计数再次移动**（Jev 280→281、System One 131→133、System 1 75→76、decision model 326→327、decision models 327→328），池 556→559——**3 条台账外记录**：

- **[2611.37999](https://arxiv.org/abs/2611.37999v1)「Option Order and Labels in Jev-Style Visual Decisions」——收录（相关，security）**：11-21 首发却迟至收尾补录才被索引（继第 24 轮 10-06 记录之后的又一迟到者）；「Where the Image Sits」（2611.28535）同组续作——检验文本上两种免训练去偏修正（循环旋转平均 L0、除以标签先验）能否迁移到视觉：翻转选项列表改变 3.5–36%（MMMU 30–45%）的答案，L0 在 Qwen 网格减少翻转 1.1–6.6 倍但并非处处安全；未调用托管 Jev。其印刷仓库 `Youzhi333/Option_Order_Label_Visual_Jev` 返回 404（与姊妹篇同），按政策保持未核实。
- [2611.38236](https://arxiv.org/abs/2611.38236v1) 与 [2611.38234](https://arxiv.org/abs/2611.38234v1) —— **排除**：相邻词「System One」伪命中（"a zero-shot TTS system: one adds calibrated Laplace noise"、"a supplied growth system. One shared cutoff suffices"），延续第 22 轮的相邻词误报族。

终态计数：目录 **512 篇**（288 直接、220 相关、4 奠基）；代码仓库 **178**；台账 **710 条**（512 收录、196 排除、2 待核实）。
