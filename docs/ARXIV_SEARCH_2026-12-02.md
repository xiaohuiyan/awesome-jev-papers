# arXiv 第 27 轮检索（2026-12-02，export API 封禁下的 HTML 搜索通道）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [查询记录](../data/search-log.json) · [筛选台账](../data/screening.json) · [同日社媒检索](SOCIAL_SEARCH_2026-12-02.md)

本轮的特殊背景：**export.arxiv.org（Atom API 主机）自本轮起对本 IP 返回 Fastly 边缘 403**（urllib、http.client、curl、任意 UA 均被拒,主站 arxiv.org 正常）。扫掠遂整体迁移到 **arxiv.org/search/advanced HTML 端点**——同样的字段化短语语义（`terms-0-field=all` + 引号短语）、`submitted_date` 范围过滤、200 条/页全量翻页,首轮即恢复全部 12 条常设+变体查询（含 round-26 新采用的 decision head 单复数两条）。注意:HTML 日期过滤匹配**当前版本**的提交日期,旧论文的近期修订也会入池（55 条台账外记录中 30 条为此类,按首次提交日期过滤后均为窗口外旧文,round-17 先例不进台账）。列举网同步改为 **37 类 `/list/<cat>/recent` 页**（show=2000,覆盖 11-24..12-01 五个公告日,7,513 条）。**摘要指纹改从 abs 页 `citation_abstract` meta 计算**——已在 3 条已固定条目上验证与 API 指纹逐字节一致。scripts/verify_sources.py 依赖 export API,本轮**无法运行**,待封锁解除后补跑。

**索引状态**：探针健康,新窗口（11-25..12-02）公告已落地到 12-01——周日+周一 20:00 ET 两批（11-28..11-30 首发）合计 **25 条台账外记录**,另 30 条为旧文修订（见上）。全窗口重扫（2026-09-15 起,不设上限）池 **629 条**（574 已编目）。**本轮候选合计 25 个：21 收录（8 直接、13 相关）、4 排除**。目录 512 → **533 篇**（296 直接、233 相关、4 奠基）；台账 707 → **732**…（screening.json 735 条,533 收录、200 排除、2 待核实——含此前 pending）;**主窗口右界移至 2026-11-30**。

**候选来源**：11-28..11-30 公告批次 25（21 收录、4 排除）;列举网与九清单 diff 零新增（6 条池外命中均为 *-jevic 姓氏误报:Gligorijevic、Spasojevic×3、Gjorgjevikj、Djidjev,摘要核验后仅记录）。

## 收录（21 篇）

直接关系（8 篇,均经全文核验使用/评测托管 Jev）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [Rules of Thumb for Decision Models](https://arxiv.org/abs/2611.39712v1)（evaluation） | Independent Researcher | 在 TypeSafe Jev（jev-1.13）上筛 60 种请求技巧再跨 12 数据集×12 模型复测:近邻样例 +6–11 分、给含糊选项名加一行描述 +10.7–25.0 分、改措辞 <2 分——「加信息,而非改指令」。 |
| [Typed Decision Probabilities Can Fail Silently](https://arxiv.org/abs/2611.40528v1)（calibration） | Independent Researchers (USA) | 对类型化决策 API 的三个开发者假设逐条证伪:13 个系统（含托管 jev-1.13/jev-1.14）上可靠性不跨任务/版本/运行迁移,版本间静默翻转。 |
| [When Jev Helps and Hurts](https://arxiv.org/abs/2611.39088v1)（agents） | Nanjing University; HK PolyU; Horizon Robotics | 十类高层决策×六个宿主 LLM 的委托实验:Jev 能缩小弱宿主差距,但同一决策可帮一宿主伤另一宿主,效果跨工作流反转,叠加委托难再增益。 |
| [Decision Models for Financial NLP](https://arxiv.org/abs/2611.38951v1)（evaluation） | HKU; HKUST | jev-1.13.0（Choice 格式）与 GPT-6 Luna（OpenAI Decisions API）跨 21 个金融任务:12/13 单文本分类胜嵌入分类器,结果预测仅平简单基线。 |
| [BeliefNav](https://arxiv.org/abs/2611.38857v1)（agents） | University of Macau | 可恢复 VLN:Visual Jev（开放适配器）给视角打分+托管文本 Jev 复评阶段/偏好/续路,信念保留「可能已离线」;R2R-CE 100 集成功率 50.0%（+18pp）。 |
| [OLED](https://arxiv.org/abs/2611.40847v1)（agents） | Harbin Institute of Technology; Soochow University | 具身任务的潜藏异常检测:在线 Jev 判断模型（**经 TypeSafe 官方 API**）+离线 DeepSeek 归纳语义规则,异常检测准确率 23.75%→38.75%。 |
| [Tractus](https://arxiv.org/abs/2611.40633v1)（architecture） | University of Shanghai for Science and Technology | 0.8B–9B 双模式决策基座:同一 KV 前缀,单 prefill 打分或继续解码思维链;Thermostasis 零温度模式切换;托管 Jev 1.14 作为外部 API 进入对比表。 |
| [DecisionAD](https://arxiv.org/abs/2611.41111v1)（applications） | Seoul National University | 七个商用决策模型（Jev 1.14、Decider V1.2、GPT-6 Luna、Clef、Mammoth 1 等）零样本工业异常检测胜 ZSAD 基线,但答案不稳定/无定位;开放定位器的证据图优于 Jev 1.14 的边界框。 |

相关关系（13 篇）：

| 论文 | 单位 | 一句话 |
| --- | --- | --- |
| [Confident, Not Calibrated](https://arxiv.org/abs/2612.00235v1)（calibration） | Independent Researcher | 开放 System One 模型 Laya 的独立校准审计（35 配置×11 语言）:置信度高但失准且方向不一致,官方温度双向加剧;闭源 Jev 的校准声明外部无法审计。 |
| [HumanDec](https://arxiv.org/abs/2611.41675v1)（evaluation） | Tohoku University | 配对比较决策检查点 vs 底座预测人类视觉选择:起点占优,但人类选择适配在 18 组对比的 16 组削弱/反转优势;EEGJev 同组。 |
| [AgentDoG2](https://arxiv.org/abs/2611.41434v1)（security） | Shanghai Artificial Intelligence Laboratory | 长程智能体安全:ATBench-Pro+目标操纵攻击;AgentDoG-Jev 受 Jev 启发单次前向输出类型安全决策字段（沿用 TypeSafe 的 noul 问题类型）,~100 倍低成本超闭源护栏。 |
| [ForensicJev](https://arxiv.org/abs/2611.41318v1)（applications） | Harbin Institute of Technology | 图像伪造检测+来源归因统一为 Jev 式选择任务（二元选择+变长多选,候选乱序抗位置偏置,StartLux-Decision 底座低秩适配）;检测 AP 97.39%,85 伪造源基准。 |
| [Jev-GR](https://arxiv.org/abs/2611.41084v1)（applications） | Tianjin University; Hohai University | 生成式推荐:Qwen 主干+OpenJev 初始化适配器,深度特定投影在单次前向给合法后续语义 ID 打分——决策式打分嵌入自回归循环。 |
| [SCAPE](https://arxiv.org/abs/2611.40523v1)（applications） | Seoul National University | 交互式视频世界模型的故事跟随:Perplexity Decider V1.1 作为类型化决策模型在转场前核验玩家是否抵达地标（~0.9s/题）。 |
| [ArtiFix](https://arxiv.org/abs/2611.40165v1)（applications） | New York University; Barnard College | AI 视频局部瑕疵修复;偏好调优用 Video Jev（HF 上的 Jev 式类型化视频决策模型,带概率答是非题）给修复候选排序。 |
| [Clone-Invariant Choice Heads](https://arxiv.org/abs/2611.39947v1)（security） | Daffodil International University | 选项分裂偏置:释义克隆让单遍类型化决策模型准确率 96%→57%;区分 softmax 分区拥挤与跨选项注意力纠缠,Gram-Choice-Head 在开放模型上攻击下 +24%。 |
| [Osler](https://arxiv.org/abs/2611.39842v1)（applications） | Georgia Institute of Technology | Apache-2.0 医疗决策模型 Osler-9B/4B+MedDecide-Bench:逐项加权、动态选项数增广、抗遗忘,对比 14 个开放决策模型;托管 Jev 不在列。 |
| [One Offset, Many Models](https://arxiv.org/abs/2611.39674v1)（architecture） | Knovel Engineering Lab | 26 组 31 个开放决策模型发布的权重空间审计:Offset Split 显示提示无关常数偏移即达 +4.5..10.7 DI 点平台,各团队偏移同向可迁移。 |
| [EpiArb](https://arxiv.org/abs/2611.39382v1)（calibration） | SUSTech; Peng Cheng Laboratory | 级联升级信号:头-读出头冲突（层级残差）按「升级增益」排序优于标量置信度;Clef-flash/StartLux/Open-Jev 作 System 1 对 CoT System 2。 |
| [Small VLMs Are Fast Self-Checking Pointing Decision Models](https://arxiv.org/abs/2611.38866v1)（architecture） | NAVER Cloud AI | 以数字书写坐标的 VLM 本身就是指向决策模型:111 个数位前缀一次前向读出整轴分布+自洽检查;与 d3-nano/pplx-decider/MJev-Spatial 等开放模型对比。 |
| [Fast Decisions, Hidden Risks](https://arxiv.org/abs/2611.38709v1)（security） | Griffith; Maincode; RMIT; Melbourne; Adelaide | System One 模型应用生态的首个安全测量:1,359 个已报告漏洞的版图/根因/六类缓解与安全-功能权衡;应用层测量,未红队托管 Jev 本身。 |

## 排除（4 篇）

| 论文 | 理由 |
| --- | --- |
| [What Survives a Loop?](https://arxiv.org/abs/2611.40948v1) | 作者自创「decision model」指其循环 Transformer 常识答题架构（RWTH Aachen）;标题/摘要/正文零 Jev、System One、类型化决策 token。 |
| [RoboVerify](https://arxiv.org/abs/2611.40769v1) | 「System 1」为双过程心理学义（VLA=System 1、慎思 agent=System 2）;自验证采样与 Jev/决策模型无关。 |
| [Large-Language Models Validate the CRT](https://arxiv.org/abs/2611.40251v1) | 「System 1」匹配认知反射测验的直觉条件;无决策模型内容。 |
| [Adaptive Authorization as a Second Line of Defense](https://arxiv.org/abs/2611.39811v1) | 自适应认证/授权中的形式化「decision model」（UCD/Lero 软件工程义）;非 ML 决策模型。 |

## 通道与覆盖说明

- **HTML 搜索通道**：`/search/advanced?terms-0-term=<短语>&terms-0-field=all&date-filter_by=date_range&date-date_type=submitted_date...`（200/页全翻）;分页深度按 total 全量读取,等效于 API 的不设上限。全窗口计数:`"Jev"` 295、`"System One"`/`"System-One"` 149、`"decision model"` 351、`"typed decision"` 96、`"System 1"` 89、`"decision models"`（新窗）36、JevBench 11、MedJev 2、`"decision encoder"` 8、`"decision head(s)"` 17——与上轮 API 基线的差异全部由新批次+当前版本日期匹配解释。
- **列举网**：`/list/<cat>/recent`（5 个公告日 11-24..12-01,show=2000;cs.AI 2,043 条超单页上限,skip 翻页覆盖）。58 个标题/作者级命中中 30 已编目、22 与搜索扫掠同批、6 姓氏误报（已核验,仅记录:2611.28356 Gligorijevic、2611.28986/2611.32823/2611.36039 Spasojevic、2611.34825 Gjorgjevikj 复现、2611.36630 Djidjev 复现）。
- **verify_sources.py**：export API 403 导致本轮无法运行;`source_abstract_sha256` 改由 abs 页 `citation_abstract`（HTML 反转义+空白归一）计算,已在 2611.37664/2611.35810/2610.17205 三条旧条目上验证与 API 指纹一致,预期封锁解除后不产生新 diff。
- **收口复扫**：见 CHANGELOG 的收口段——新鲜缓存重跑 12 条查询+列举网 grep,0 新增后关闭。
