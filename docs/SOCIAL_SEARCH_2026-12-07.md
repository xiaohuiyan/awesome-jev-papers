# 社媒与聚合器检索（2026-12-07，第 30 轮）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [同日 arXiv 检索](ARXIV_SEARCH_2026-12-07.md) · [数据](../data/social-search-2026-12-07.json)

与第 30 轮 arXiv API 扫掠同步执行的四平台社媒检索（微信公众号、知乎、新浪微博、X/Twitter）、Web 侧 arXiv 交叉检索、Jev Daily 聚合器、八清单外部对照；窗口 2026-12-01 至 12-07。**关闭重跑捕获 2 篇追加收录**（JASCO 2612.06384 direct、DrillMem 2612.06747 related，见[同日 arXiv 检索](ARXIV_SEARCH_2026-12-07.md)）；**本轮 Web 侧交叉检索连续第四轮贡献摘要盲区论文**：[What the Judge Sees Decides What It Measures（2612.04322）](https://arxiv.org/abs/2612.04322v1)（12-02 首发，标题/摘要零 Jev 词元——「五 LLM 裁判」的表述掩盖了正文以托管 `jev-1.14.0` 为主裁判的事实，任何 API 查询均不可见）；**外部八清单 diff 贡献零词元记录 Drift Monitor（2612.06122，全文无生态词元，排除后台账记录）与 Objev/MedDM-Bench（与扫掠同批）**；四社媒平台本身无新增未编目论文，但记录 **2 个新 watch lead：LingDT-Decision-1.0（蚂蚁数科）与阿里云百炼正式版决策模型**；关闭重跑收入的 DrillMem 再次确认 **OmniJev**（`tinnel123666888/OmniJev`，GitHub/HF-only 全模态 System 1 决策模型，被多篇已收录论文用作基座但自身无 arXiv 报告）为长 standing watch 项。

## 各平台结果

- **Web / arXiv 交叉检索**（`Jev arXiv paper December 2026` 等逐条解析）：Pebblous 博客分析的「Jev vs LLM Judges: Data Selection Calibration」解析为在库 [2612.01182](https://arxiv.org/abs/2612.01182v1)（其引用的 [2611.00505](https://arxiv.org/abs/2611.00505v1) 亦在库）；[JEV-as-a-Judge 2609.26550](https://arxiv.org/abs/2609.26550v6) 在库；**「Checking Training Labels with LLM Judges on Verifiable Financial QA」= 2612.04322（摘要盲区 direct，见[同日 arXiv 检索](ARXIV_SEARCH_2026-12-07.md)，Web 汇总中「jev-1.14.0 作主裁判」的表述经全文核验）**；同页出现的 [2612.02014](https://arxiv.org/abs/2612.02014v1)、[2612.00802](https://arxiv.org/abs/2612.00802v1)、[2611.39088](https://arxiv.org/abs/2611.39088v1)、JeVLM [2612.04177](https://arxiv.org/abs/2612.04177v1) 均已在库。
- **微信公众号**（`Jev 决策模型 论文 微信 12月`）：腾讯云开发者社区《Jev 是炒作还是颠覆》、Datawhale Jev Cookbook 微信文章版、博客园/开源中学科普均为已收录内容的转述；无新 arXiv ID。
- **知乎**（`site:zhuanlan.zhihu.com` 与 12 月综合查询）：SO-Arena 体检帖、AgenticOps 实测（已入 Alibaba Cloud AI Agent Handbook）、OneJev1.5-0.8B 训练复盘（模型发布生态，无独立论文）、《一周 13 篇论文》为 9 月旧文——可解析线索全部在库或为非论文内容；**「更适合产业 AI 的决策模型」帖带出新 watch lead：LingDT-Decision-1.0（蚂蚁数科，4B/27B，新闻/模型卡，arXiv 无报告）**；**「阿里云百炼正式版决策模型（HiRoute 实测）」记录第二个 watch lead：百炼稳定版 decision-model（`higress-group/HiRoute` GitHub 路由引擎集成实测，非论文；与 arXiv 2608.12821 安全对齐同名论文无关，已核实）**。
- **新浪微博**（`site:weibo.com` 12 月综合查询）：无新论文线索，均为 9 月发布期旧报道与生态讨论。
- **X / Twitter**（`Jev typesafe new paper` 12 月查询）：Shreya Shankar（TypeSafe）关于 Jev 命名的旧讨论帖、KDnuggets Laya 报道、System1-Arena 引用（[2610.21244](https://arxiv.org/abs/2610.21244v1) 在库）——无新 arXiv ID。
- **Jev Daily**：`issues/2026-12-04` 为生态向（jevmem 拦截 Claude Code 删除操作），无论文；12-05/12-06/12-07 尚未发布（页面 404）。
- **外部清单对照（八清单）**：五份论文清单加三份项目清单共 287 个唯一 ID，台账外 56 个中仅 3 个在窗——`2612.04416` Objev（**融合词标题，对 `all:"Jev"` 隐形**，八清单 diff 是其首发通道之一，`all:"decision model"` 亦同批捕获）、`2612.05872` MedDM-Bench（与扫掠同批）、`2612.06122` Drift Monitor（零生态词元，验证后排除并台账记录）。

## 线索处置

论文线索（`paper_leads`）与非论文线索（`non_paper_leads`)的逐条处置见[数据文件](../data/social-search-2026-12-07.json)。既有 watch leads（Sarvam Prism、书生·明决/Intern-Decision、Microsoft-Decision-1/1.1、HeyGen Decision 1、Gemini Decision 1、autotrust JEV-27B-VL、Vev、preprints.org Jev-Style Decision Models 综述）均仍无独立 arXiv 报告；**autotrust JEV-27B-VL 本轮首次作为被引基础出现在收录论文中**（Cutivis 2612.05874 的后训练底座）。**本轮新增 watch leads：LingDT-Decision-1.0（蚂蚁数科，4B/27B，宣称多选/按序决策与信息抽取首发，新闻称超 Jev 1.13.0）与阿里云百炼正式版决策模型（HiRoute 集成实测称选组准确率 79.81%→96%+）**。
