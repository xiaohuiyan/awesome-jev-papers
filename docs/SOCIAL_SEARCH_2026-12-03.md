# 社媒与聚合器检索（2026-12-03，第 28 轮）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [同日 arXiv 检索](ARXIV_SEARCH_2026-12-03.md) · [数据](../data/social-search-2026-12-03.json)

与第 28 轮 arXiv API 扫掠（`export.arxiv.org` 恢复 200 响应）同步执行的四平台社媒检索（微信公众号、知乎、新浪微博、X/Twitter）、Web 侧 `2612.` arXiv 交叉检索、Jev Daily 聚合器、Datawhale Jev Cookbook 与**八清单**外部对照（`logicrw` 已于上轮 404 后移除）；窗口 2026-11-28 至 12-03。**本轮 Web 侧交叉检索贡献 1 篇直接相关论文**——[DiagTune（2612.01313）](https://arxiv.org/abs/2612.01313v1)（标题与摘要不含任何 Jev/System One/decision model 词元，正文 32 次直接调用托管 JEV，对全部 12 条 arXiv API 查询与 37 学科列举网完全隐形）；四社媒平台本身无新增未编目论文。

## 各平台结果

- **Web / arXiv 交叉检索**（`("2612." OR "2611.4") ("Jev" OR "System One" OR "decision model") arxiv`）：捕获盲区论文 **DiagTune**（[2612.01313](https://arxiv.org/abs/2612.01313v1)，2026-12-01 首发），HTML 全文核实其在自适应瓶颈选择中直接调用托管 JEV 评估 7 份资源诊断证据文档（并做了 DeepSeek-V4.1-Flash 替换消融），按直接相关收录。
- **微信公众号**（`"Jev" OR "System One" 决策模型 论文 微信公众号 2026年12月`、新智元/机器之心/量子位）：无新论文线索；量子位 Intern-Decision 报道、魔搭 JEV-27B-VL 与 Datawhale Cookbook 为既有 watch/生态项；Chinese-Jev（[2609.36965](https://arxiv.org/abs/2609.36965)）与 Jev-Mem（[2609.23986](https://arxiv.org/abs/2609.23986)）均已在库。
- **知乎**（`site:zhihu.com` / `site:zhuanlan.zhihu.com` 2026 年 12 月查询）：可解析线索全部在库（Jev-Mem、YN 家庭仿真、RLCD 详解、Jev-Omni、12-01 行业简报为生态动态）；无新 arXiv ID。
- **新浪微博**（`site:weibo.com` 与 12 月综合查询）：无新论文线索；复现 Deußer 等评测（[2609.37647](https://arxiv.org/abs/2609.37647)，在库）及 11 月评论/行业报道。
- **X / Twitter**：[@omarsar0](https://x.com/omarsar0/status/2128145167756697732)（Elvis Saravia）「new paper on decision models」帖经合著者 Ritvik Rastogi 查实为已在库的 *Small Heads, Strong Decisions*（[2611.15592](https://arxiv.org/abs/2611.15592)）；其关联报道的 MemCredit（[2611.15600](https://arxiv.org/abs/2611.15600)）拉取 64KB HTML 全文核验为零 Jev/System One/类型化决策内容（排除于范围外）；Artificial Analysis Decision Index v2 / SubQ Snap 1.2 为榜单生态动态。
- **Jev Daily**：`issues/2026-12-01` 与 `2026-12-02` 均 404；首页最新仍为 Week of November 30 周刊（生态向，无论文）。
- **Datawhale Jev Cookbook**：最新材料仍停在 #40–#43（EmbodiedJev、open-annie、Jev 1.14.0、评测方法论）；页面唯一 arXiv ID 为已在库的 LLM2Jev（[2610.02076](https://arxiv.org/abs/2610.02076)）。
- **外部清单对照（八清单）**：五份论文清单（Promethe-us/awesome-jev、andyrewlee/awesome-system-one、AnotiaWang/awesome-decision-models、Sarim-MBZUAI/awesome-jev-security、Eurekaleo/awesome-jev-survey）加三份项目清单（yibie、wh000wh000、cobanov）共 279 个唯一 ID，台账外 54 个**全部**为窗口前（`<2609`）历史参考文献，窗口内 0 遗漏。

## 线索处置

论文线索（`paper_leads`）与非论文线索（`non_paper_leads`）的逐条处置见[数据文件](../data/social-search-2026-12-03.json)。既有 watch leads（Sarvam Prism、书生·明决/Intern-Decision、Microsoft-Decision-1/1.1、HeyGen Decision 1、autotrust JEV-27B-VL、preprints.org 202611.2945 Jev-Style Decision Models 综述）均仍无独立 arXiv 报告。
