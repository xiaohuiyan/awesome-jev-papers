# 社媒与聚合器检索（2026-12-04，第 29 轮）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [同日 arXiv 检索](ARXIV_SEARCH_2026-12-04.md) · [数据](../data/social-search-2026-12-04.json)

与第 29 轮 arXiv API 扫掠同步执行的四平台社媒检索（微信公众号、知乎、新浪微博、X/Twitter）、Web 侧 arXiv 交叉检索、Jev Daily 聚合器、Datawhale Jev Cookbook、**八清单**外部对照以及两个新出现的 GitHub 追踪仓库；窗口 2026-11-28 至 12-04。**本轮 Web 侧交叉检索连续第三轮贡献关键盲区论文——补捕 2 篇直接相关**：[WorldLeague（2611.30989）](https://arxiv.org/abs/2611.30989v1)（标题/摘要零 Jev 词元，正文 19 处 Jev，`Jev-1.14.0` 是 13 个被测系统之一，11-23 首发但此前八轮全覆盖其窗口均漏网，经 SO-Arena 引用链发现）与 [Mighty Models, Terrible Teammates（2612.01514）](https://arxiv.org/abs/2612.01514v1)（零标题/摘要词元，正文经 OpenRouter Decisions API 调用 `typesafe/jev-1.14` 做沟通维度裁判）；四社媒平台本身无新增未编目论文。

## 各平台结果

- **Web / arXiv 交叉检索**（`Jeveration` / `SO-Arena` / `XDecideBench` / `StartLux` / `Qwen-Audio-Jev` / `MedDecider` 逐条解析）：Jeveration=[2611.24738](https://arxiv.org/abs/2611.24738)、SO-Arena=[2611.15777](https://arxiv.org/abs/2611.15777)、XDecideBench=[2611.01370](https://arxiv.org/abs/2611.01370)、StartLux-Decision=[2610.17309](https://arxiv.org/abs/2610.17309)、Qwen-Audio-Jev=[2610.21614](https://arxiv.org/abs/2610.21614)、Swapping Typed Decision Models=[2611.20191](https://arxiv.org/abs/2611.20191)——全部已在库；MedDecider 解析为在库的 Osler（[2611.39842](https://arxiv.org/abs/2611.39842)）加 thelion.ai 模型卡；SO-Arena 的引用链带出 **WorldLeague**（2611.30989，摘要盲区 direct，见[同日 arXiv 检索](ARXIV_SEARCH_2026-12-04.md)）；X 汇总提及的 OpenRouter `jev.py` 用法带出 **Mighty Models**（2612.01514，摘要盲区 direct）；**JeVLM**（2612.04177，融合词标题）亦先于 API 索引被 Web 侧发现。
- **微信公众号**（`Jev 决策模型 微信公众号 12月`）：12-01「千问语音团队开源 Qwen-Audio-Jev」为在库 [2610.21614](https://arxiv.org/abs/2610.21614) 的模型发布生态新闻（FunAudioLLM 模型卡）；昇腾 Jev 适配大赛为赛事、QQ音乐接入为生态动态；腾讯技术工程《聊聊最近爆火的 Jev 模型》为科普长文，无论文。
- **知乎**（`site:zhuanlan.zhihu.com` 12 月综合查询）：可解析线索全部在库或为非论文内容（AutoTrust JEV-27B-VL 对比测评、北京通研院 System 1 开源模型帖=模型卡 watch；「JEV 工程学」系列、385ms 浏览器 Agent 实测、官方文档中文版均为博客/文档）；无新 arXiv ID。
- **新浪微博**（`site:weibo.com` 与 12 月综合查询）：无新论文线索；结果均为 9 月发布期的旧报道（凤凰网、MIT 科技评论中文、51CTO）。
- **X / Twitter**：[@arnaudmercier](https://x.com/arnaudmercier/status/2128069777046356022) 转发讨论的在库 [2612.01182](https://arxiv.org/abs/2612.01182v1)（Vanguard 数据筛选忠实度评测）；[@AlexObuchowski](https://x.com/) 的 MedDecider 帖解析为在库 Osler+模型卡；[@DanHMcInerney](https://x.com/) 报 Gemini Decision 1 已入 Gemini API——仍无 arXiv 报告（watch 不变，且已作为被测系统出现在本轮新收录的 WorldLeague 中）；web 汇总提到的 [2612.00235](https://arxiv.org/abs/2612.00235) 审计论文在库。
- **Jev Daily**：`issues/2026-12-03` 已发布但纯生态向（Exa Search Jev decisions 字段、Parallel Decisions API、SideQuestions 优化器），无论文。
- **Datawhale Jev Cookbook**：第 8 章「前沿研究」继续收录预印本（与本地目录同源），无新 arXiv ID。
- **外部清单对照（八清单 + 新追踪仓库）**：五份论文清单加三份项目清单共 280 个唯一 ID，台账外 54 个**全部**为窗口前历史，唯一窗口内 ID `2612.04027`（Optio-Audio-Jev）与同日 API 扫掠同批；新出现的 **Eliot5566/JEV-Paper-Radar**（0 个 ID）与 **limafang/agent-arxiv-daily**（5,151 个 ID 的通用 agent 日报）经 Jev 行级核查仅得窗口前历史与 `Milivojevic` 姓氏误报——均不纳入常设 diff。

## 线索处置

论文线索（`paper_leads`）与非论文线索（`non_paper_leads`）的逐条处置见[数据文件](../data/social-search-2026-12-04.json)。既有 watch leads（Sarvam Prism、书生·明决/Intern-Decision、Microsoft-Decision-1/1.1、HeyGen Decision 1、autotrust JEV-27B-VL、Gemini Decision 1、preprints.org Jev-Style Decision Models 综述）均仍无独立 arXiv 报告；**本轮新增 watch lead：Vev**（`Xiaooolong/vev`，「Jev-like Decision Models that Can Also See Images」，仅 GitHub 无 arXiv 报告，作为新收录 Jev Digital Twin 的决策层被引用）。
