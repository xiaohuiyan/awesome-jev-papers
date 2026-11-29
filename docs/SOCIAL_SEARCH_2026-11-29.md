# 社媒与聚合器检索（2026-11-29，第 25 轮）

[中文目录](../README.zh-CN.md) · [English catalogue](../README.md) · [同日 arXiv 检索](ARXIV_SEARCH_2026-11-29.md) · [数据](../data/social-search-2026-11-29.json)

与第 25 轮 arXiv 扫描同步执行的四平台社媒检索（微信公众号、知乎、新浪微博、X/Twitter）加 Jev Daily 聚合器与四个外部 awesome 清单对照；窗口 2026-11-23 至 11-29（含前两周遗留线索的解析）。**本轮为静默轮：所有可解析线索均落在已编目论文上，无论文级新发现。**搜索索引仍停在 11-25（周日 20:00 ET 公告窗口之前），社媒侧亦无论文线索，两相一致。

## 各平台结果

- **微信公众号**（`Jev 决策模型 论文 微信公众号 2026年11月` 等）：无新的 mp.weixin.qq.com 十一月论文线索；返回项为 9–10 月已知发布解读、魔搭 ModelScope 的 JEV-27B-VL 帖（autotrust watch lead，已在跟踪）；连享会教程《文本分类与标注：Laya 与 Jev 两类决策模型怎么选》（lianxh.cn/details/1992）为计量社区教程（年报示例、概率阈值、中文微调），无 arXiv ID；知乎专栏与 CSDN 系列的 JevLite（Qwen3-4B 蒸馏、64.5 ms/决策、诈骗电话筛查）解析为已编目的 CallScreenBench 论文 [2609.23959](https://arxiv.org/abs/2609.23959)——其模型即名为 JevLite；arxivdaily 条目（JevRec [2610.36937](https://arxiv.org/abs/2610.36937)）已编目。
- **知乎**（`site:zhuanlan.zhihu.com Jev 论文 2026年11月` 及定向探针）：全部可解析——SO-Arena（2919 题）→ 已编目 [2611.15777](https://arxiv.org/abs/2611.15777)；JevLite → [2609.23959](https://arxiv.org/abs/2609.23959)；《3.7万token/s 家庭仿真》（S²-MAS）→ [2610.27746](https://arxiv.org/abs/2610.27646)（按：正确 ID 为 [2610.27746](https://arxiv.org/abs/2610.27746)）；其余为 9–10 月已知解读与第 21–24 轮已记的十一月专栏；无论文线索。
- **新浪微博**（`微博 Jev 决策模型 开源 论文 site:weibo.com 2026年11月`）：无 weibo.com 十一月结果，仅九月旧文；无论文线索。
- **X / Twitter**（多组查询，含 48 小时定向窗与 watch-lead 探针、Guth Labs/Grafy「决策模型当老师」新闻报道）：
  - 论文线索全部在库：钓鱼检测 JEV-vs-LLMs（[2611.23683](https://arxiv.org/abs/2611.23683)）、ordinal-scale bias（[2609.38827](https://arxiv.org/abs/2609.38827)）、微调分类器替换（[2611.20191](https://arxiv.org/abs/2611.20191)）、阿拉伯语 Jev 评测（[2611.10802](https://arxiv.org/abs/2611.10802)）、Actor-Judge-Teacher（[2611.17167](https://arxiv.org/abs/2611.17167)，经 Guth Labs/Grafy/i10x 新闻覆盖浮出）、JevRec（[2610.36937](https://arxiv.org/abs/2610.36937)，CIKM 2026）；
  - 生态注记：X 帖与外部清单开始引用托管版 **Jev 1.14**（jev-1.14.0：VisualJevBench [2611.25435](https://arxiv.org/abs/2611.25435)、S1-Evo [2611.16937](https://arxiv.org/abs/2611.16937)、policy gates [2611.02155](https://arxiv.org/abs/2611.02155) 均已评测）——模型版本而非论文，目录按篇 pin 版本，无需动作；
  - watch leads 均仍无 arXiv 报告（Sarvam Prism 仅模型卡/博客；其相关 Prism-1 论文 [2610.22066](https://arxiv.org/abs/2610.22066) 已在库）。
- **Jev Daily**：issues/2026-11-28 已发布（第 24 轮检查时 404）：生态-only——Matt Van Horn 用本地 abliterated 模型绕过 Opus 5.5 的拒答（「护栏只在单个模型内成立」）、John Yeo 的聊天机器人租房表单吐槽；无 arXiv ID、无准确率/延迟数字；**11-29 期至检索时（~01:45 UTC）未发布（404）**，发布时点（通常 ~17:00 UTC）晚于检索属正常时序。
- **外部清单对照**（四清单 raw README diff，本轮起脚本化 `_diff_round25.py`）：**连续第六轮干净**——四清单共 128 个唯一 arXiv ID；台账外 10 个全部为 2023–2025 窗口前背景 ID（RLCD 2307.12950、System-2 Attention 2311.11829、2403.12031、Distilling System 2 into System 1 2407.06023、BRIGHT 2407.12883、System-1.x 2407.14414、Talker-Reasoner 2410.08328、LLaDA 2502.09992、RouteArena 2503.10657、SalesRLAgent 2503.23303）；AnotiaWang 与 Sarim 两清单 100% 已编目。**无窗口内新线索。**

## 线索处置

论文线索（paper_leads）与非论文线索（non_paper_leads）的逐条处置见 [数据文件](../data/social-search-2026-11-29.json)。watch leads：原有各项（Sarvam Prism、书生·明决/Intern-Decision、Microsoft-Decision-1.1、HeyGen Decision 1、autotrust JEV-27B-VL、preprints.org Jev-Like Models survey）均仍无 arXiv 报告，无新增 watch item。接近项均为非 arXiv 产物：连享会 Laya-vs-Jev 教程、JevLite 博客系列（其论文已编目）。
