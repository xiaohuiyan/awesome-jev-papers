# 社媒与聚合器检索（2026-12-08，第 31 轮）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [同日 arXiv 检索](ARXIV_SEARCH_2026-12-08.md) · [数据](../data/social-search-2026-12-08.json)

与第 31 轮 arXiv API 扫掠同步执行的四平台社媒检索（微信公众号、知乎、新浪微博、X/Twitter）、Web 侧 arXiv 交叉检索、Jev Daily 聚合器、八清单外部对照；窗口 2026-12-01 至 12-08。**关闭重跑捕获 2 篇追加收录**（Roblox 工业决策模型评测 2612.08250、IBM prompt2adapter 2612.08325，见[同日 arXiv 检索](ARXIV_SEARCH_2026-12-08.md)）；**本轮 Web 侧交叉检索连续第 5 轮贡献摘要盲区论文**：[AI agents in the wild spontaneously develop shared vocabularies（2612.06544）](https://arxiv.org/abs/2612.06544v1)（12-03 首发，physics.soc-ph，标题/摘要零生态词元——社交网络研究的外衣下，正文以托管 `typesafe-ai/jev` 经 Vercel AI Gateway 筛查 18 万条消息，任何 API 查询均不可见）；Web 侧还提前确认了 [When Can You Trust a Jev Probability?（2612.07552）](https://arxiv.org/abs/2612.07552v1)（与扫掠同批收录）。**外部八清单 diff 首次零在窗贡献**（287 个唯一 ID，台账外 53 个均不在窗）。四社媒平台无论文级新增，但记录 **2 个新 watch lead：Qwen-Audio-Jev（千问语音团队开源音频决策模型）与港大 YN 决策模型（内容农场报道，无论文）**；关闭重跑收入的 prompt2adapter 以开源 `openjev`（Qwen3.8-27B 微调）为决策模型对比基线，延续 System 1.5（JeVLM）谱系。

## 各平台结果

- **Web / arXiv 交叉检索**（`Jev arXiv paper December 2026` 等逐条解析）：**2612.07552「When Can You Trust a Jev Probability?」经 Web 侧提前发现、扫掠同批确认**（direct，见[同日 arXiv 检索](ARXIV_SEARCH_2026-12-08.md)）；**2612.06544「AI agents in the wild spontaneously develop shared vocabularies」为摘要盲区 direct**（引用格式 `Jev (typesafe-ai/jev). An evaluation model... accessed through the Vercel AI Gateway` 经全文核验）；opentrain 汇总的 [2612.01182](https://arxiv.org/abs/2612.01182v1)、[2610.17205](https://arxiv.org/abs/2610.17205)、Jev-GR [2611.41084](https://arxiv.org/abs/2611.41084v2)、[2609.24965](https://arxiv.org/abs/2609.24965v1)、[2609.26550](https://arxiv.org/abs/2609.26550v6)、LLM-as-Jev [2610.02076](https://arxiv.org/abs/2610.02076v1)、[2610.03935](https://arxiv.org/abs/2610.03935v1)、[2609.22753](https://arxiv.org/abs/2609.22753v1) 均已在库；preprints.org Jev-Style 决策模型综述仍为既有 watch lead。
- **微信公众号**（`Jev 决策模型 论文 微信 12月`）：腾讯云开发者社区 System One 科普、虎嗅「今年最贵 A 轮」、36氪具身智能报道、观察者网质疑文均为已收录内容的转述；无新 arXiv ID。
- **知乎**（`site:zhuanlan.zhihu.com` 与 12 月综合查询）：StartLux-Decision-v1.1 实测（2610.17309 已在库）、vLLM-SR Decision 3.0 与 JEV-27B-VL 榜单（生态）、学习笔记与原理解析（无论文）；**「3.7 万 token/s 千万级家庭仿真」帖解析为港大罗晔团队 YN 决策模型故事——检索仅见百度智能云等内容农场转载，无 arXiv 报告，记 watch lead**；其引用的 Light Society（[2506.12078](https://arxiv.org/abs/2506.12078)，2025-06 首发）为窗口前 pre-Jev 工作，不属收录范围，仅记录。
- **新浪微博**（`site:weibo.com` 12 月综合查询）：**12-01 千问语音团队开源 Qwen-Audio-Jev（Tiny 约 0.8B、160ms 流式决策、Base 侧重音频理解；ModelScope 官方发布，无论文）——新 watch lead**；「砍掉 95% 的大模型调用」App 测试智能体拆解对应已收录 Laya 论文线（2611.16499/2609.33843）；进迭时空 K3 芯片跑通 Laya 类 Jev 模型为生态向；无新 arXiv ID。
- **X / Twitter**（`Jev typesafe December 2026` 等查询）：Jev-as-a-Judge NeurIPS 2026 提及（[2609.26550](https://arxiv.org/abs/2609.26550v6) 在库）、OpenChamber 12,759 推文分析、Joseph Barrow 决策模型深读、模型路由讨论均为生态向；无新 arXiv ID。
- **Jev Daily**：`issues/2026-12-05`、`issues/2026-12-07` 页面 404（尚未发布）；12-04 期为生态向（上轮已核）。
- **外部清单对照（八清单）**：五份论文清单加三份项目清单共 287 个唯一 ID，台账外 53 个、**在窗（≥2609）0 个**——diff 通道自第 23 轮成为常设以来的首次零在窗贡献。

## 线索处置

论文线索（`paper_leads`）与非论文线索（`non_paper_leads`）的逐条处置见[数据文件](../data/social-search-2026-12-08.json)。既有 watch leads（Sarvam Prism、书生·明决/Intern-Decision、Microsoft-Decision-1/1.1、HeyGen Decision 1、Gemini Decision 1、autotrust JEV-27B-VL、Vev、OmniJev、LingDT-Decision-1.0、阿里云百炼正式版决策模型、preprints.org 综述）均仍无独立 arXiv 报告。**本轮新增 watch leads：Qwen-Audio-Jev（千问语音团队，ModelScope 官方开源，Tiny 0.8B/160ms 流式决策 + Base，三类决策能力，最高 82.38%）与港大 YN 决策模型（千万级家庭仿真，内容农场报道，无 arXiv 报告，待证）**。
