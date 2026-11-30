# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-29** ｜ [日报原文](news/2026-11-29.md) · [精读索引](paper-reading/news/2026-11-29/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-29.md 自动镜像，请勿手工编辑 -->

## 2026-11-29 Embodied AI & World Models Daily

> 主窗口：北京时间 11 月 29 日 00:00–23:59；补充窗口：27–28 日。本期为**来源与候选筛选尚不完整的周末核查版**，不能据此判断当天没有新资讯。

### 🔥 今日必读

主窗口暂未取得可核实的新增条目。官方列表与 API 当前返回内容最新首次提交仍落在北京时间 28 日；周末公告与索引延迟仍可能遗漏 29 日内容。以下仅呈现补充窗口中一项已完成全文核实的工作，不将其伪装为 29 日首发，也不声称补充窗口只有这一项达标成果。

### 📄 论文雷达

#### 【补充窗口 / 不确定性规划】BeliefAct：把未知量写成可以检验的持久信念

**来源：** [arXiv:2611.37955v1](https://arxiv.org/abs/2611.37955v1)（Stanford University）  
**首次提交：** 2026 年 11 月 28 日 02:59:52 北京时间  
**类型：** research_paper，T1  
**关键词：** Belief · Embodied Planning · Partial Observability · Dynamic Environments  
**值得关注程度：** 84/100（两评 84.5、83.5；权重 significance/novelty/evidence/relevance/community=4/3/2/1/0）

![BeliefAct 信念更新与动作选择](paper-reading/news/2026-11-29/beliefact/images/page_004_fig_figure_2_review.png)

**核心贡献：** 用自由问题和带概率的竞争答案表示隐藏位置、目标规则及外部变化；每个答案保存测试动作和预期观测。模型每轮对照真实反馈修改信念，并在一次调用中选择动作，框架增量合并未变化条目。它维护的是语言层高层规划信念，不是生成视频的物理世界模型。

**关键证据与边界：**

- DUET-Bench 八任务共 240 个固定模拟回合，主实验成功率 86.7%，BSG 85.4%；平均轮数 61.4，对照 65.3–71.7。60 轮内完成率 75%，基线 65.0–67.5%，但这是原 200 轮轨迹重评分，并非独立紧预算运行。
- 动态任务轮数 44.1，对照 48.6–56.1；物体搜索移动成本却为 153.5m，高于 Naive 的 137.2m。去掉预期观测总轮数 61.2 略优于完整 61.4，但动态任务更差。
- 第二骨干的总体成本也未领先；32 次失败包含 22 次超时和 10 次提前宣布完成。信念不确定性没有强制门控结束动作，概率并非已校准后验。
- 输入是可见性过滤的文本场景图，执行器为运动学 R1 的高层原语，动态变化由隐藏脚本定义。没有真机感知、低层接触控制或开放家庭安全验证。

**为什么值得关注：** 关键接口是保留执行前的“假设—测试—预期”，再用观察审核，而非每轮重写一段看似合理的记忆。可复用到位置过期、规则不明和外部活动不同类型的不确定性，但候选假设遗漏仍可能导致失败。

**资源：** [论文](https://arxiv.org/abs/2611.37955v1) · [作者项目页](https://belief-act.github.io) · [完整精读](paper-reading/news/2026-11-29/beliefact/beliefact.md)。项目页已访问；论文内未直接提供可核实的独立 GitHub 地址，本期不声称已下载代码或模型权重。

### 🛠 工程与开源

检查了 MuJoCo、Genesis、Isaac Lab、LeRobot 官方发布接口及 GitHub 当日新建 VLA、world-model、robotics 仓库检索。尚未完成所有返回仓库的内容和发布时间核查，本期不把仓库创建、Star 或旧版本当作新技术发布。HF 两个机构接口超时，权重来源覆盖不完整。

### 💬 社区信号

HN 和 GitHub 公开入口已获取，但未完成讨论来源与目标日期的逐项核实，本期不宣称存在或不存在社区热潮。

### 🔎 补充窗口筛选记录

BeliefAct 于北京时间 28 日 02:59:52 首次提交，属于 27–28 日补充窗口；本期作为补充成果呈现。官方三日 API 返回 601 条，与总数一致；技术关键词／cs.RO 召回的 158 项均已打开摘要页核实身份、摘要与版本时间，但只对本期呈现的 BeliefAct 完成评分与全文评审。**其余候选尚未完成全部相关性终审与双评分，不能把本期称为全量筛选完成。**

### 📊 今日技术趋势

本期已验证工作提示，高层规划需要同时记录未知量、如何检验它、什么观察会推翻它。模型输出概率和显式记忆仍不足以保证谨慎结束任务；工程上值得继续检查候选覆盖率、证据时效与完成门控。这是一项补充窗口观察，不能代表 29 日全领域研究趋势。

### 来源检查与精读状态

直接取得 cs.RO recent 592 项、cs.AI 1,499 项、cs.LG 1,319 项、cs.CV 1,468 项，分类重复不计为独立论文。检查了 GEAR、DeepMind、Skild、1X、Figure、RAI、TRI、Stanford、Berkeley、CMU、MIT 等公开入口及 CoRL、RSS、ICRA、IROS。入口成功不等于遍历全部子页面；PI 返回 429、HF 超时，部分早期 GitHub 搜索返回 403，另行新建仓库查询成功也不消除站点覆盖缺口。

BeliefAct 已完成 21 页全文抽取覆盖核对、代表图与源页视觉审查、Grounding Lint、八项 Final Note Lint、内容及可读性审查、正式保存和 SHA-256 复核。1 图 materialized、0 placeholder，详见[精读索引](paper-reading/news/2026-11-29/README.md)。未运行论文代码或独立复现实验。本期仍需后续补查周末索引及其余补充窗口候选。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
| 2026-11-29 | [日报](news/2026-11-29.md) | [1 篇](paper-reading/news/2026-11-29/README.md) |
| 2026-11-25 | [日报](news/2026-11-25.md) | [2 篇](paper-reading/news/2026-11-25/README.md) |
| 2026-11-24 | [日报](news/2026-11-24.md) | [3 篇](paper-reading/news/2026-11-24/README.md) |
| 2026-11-23 | [日报](news/2026-11-23.md) | [4 篇](paper-reading/news/2026-11-23/README.md) |
| 2026-11-22 | [日报](news/2026-11-22.md) | [3 篇](paper-reading/news/2026-11-22/README.md) |
| 2026-11-19 | [日报](news/2026-11-19.md) | [4 篇](paper-reading/news/2026-11-19/README.md) |
| 2026-11-18 | [日报](news/2026-11-18.md) | [3 篇](paper-reading/news/2026-11-18/README.md) |
| 2026-11-17 | [日报](news/2026-11-17.md) | [4 篇](paper-reading/news/2026-11-17/README.md) |
| 2026-11-16 | [日报](news/2026-11-16.md) | [4 篇](paper-reading/news/2026-11-16/README.md) |
| 2026-11-15 | [日报](news/2026-11-15.md) | — |
| 2026-11-14 | [日报](news/2026-11-14.md) | [2 篇](paper-reading/news/2026-11-14/README.md) |
| 2026-11-13 | [日报](news/2026-11-13.md) | [5 篇](paper-reading/news/2026-11-13/README.md) |
| 2026-11-12 | [日报](news/2026-11-12.md) | [4 篇](paper-reading/news/2026-11-12/README.md) |
| 2026-11-11 | [日报](news/2026-11-11.md) | [5 篇](paper-reading/news/2026-11-11/README.md) |
| 2026-11-10 | [日报](news/2026-11-10.md) | [5 篇](paper-reading/news/2026-11-10/README.md) |
| 2026-11-09 | [日报](news/2026-11-09.md) | [6 篇](paper-reading/news/2026-11-09/README.md) |
| 2026-11-08 | [日报](news/2026-11-08.md) | [1 篇](paper-reading/news/2026-11-08/README.md) |
| 2026-11-07 | [日报](news/2026-11-07.md) | [1 篇](paper-reading/news/2026-11-07/README.md) |
| 2026-11-06 | [日报](news/2026-11-06.md) | [2 篇](paper-reading/news/2026-11-06/README.md) |
| 2026-11-05 | [日报](news/2026-11-05.md) | [2 篇](paper-reading/news/2026-11-05/README.md) |
| 2026-11-04 | [日报](news/2026-11-04.md) | [2 篇](paper-reading/news/2026-11-04/README.md) |
| 2026-11-03 | [日报](news/2026-11-03.md) | [2 篇](paper-reading/news/2026-11-03/README.md) |
| 2026-11-02 | [日报](news/2026-11-02.md) | [3 篇](paper-reading/news/2026-11-02/README.md) |
| 2026-11-01 | [日报](news/2026-11-01.md) | [4 篇](paper-reading/news/2026-11-01/README.md) |
| 2026-10-31 | [日报](news/2026-10-31.md) | [5 篇](paper-reading/news/2026-10-31/README.md) |
| 2026-10-30 | [日报](news/2026-10-30.md) | [5 篇](paper-reading/news/2026-10-30/README.md) |
| 2026-10-29 | [日报](news/2026-10-29.md) | [4 篇](paper-reading/news/2026-10-29/README.md) |
| 2026-10-28 | [日报](news/2026-10-28.md) | [5 篇](paper-reading/news/2026-10-28/README.md) |
| 2026-10-27 | [日报](news/2026-10-27.md) | [3 篇](paper-reading/news/2026-10-27/README.md) |
| 2026-10-26 | [日报](news/2026-10-26.md) | [3 篇](paper-reading/news/2026-10-26/README.md) |
| 2026-10-25 | [日报](news/2026-10-25.md) | [3 篇](paper-reading/news/2026-10-25/README.md) |
| 2026-10-24 | [日报](news/2026-10-24.md) | [3 篇](paper-reading/news/2026-10-24/README.md) |
| 2026-10-23 | [日报](news/2026-10-23.md) | [4 篇](paper-reading/news/2026-10-23/README.md) |
| 2026-10-22 | [日报](news/2026-10-22.md) | [4 篇](paper-reading/news/2026-10-22/README.md) |
| 2026-10-21 | [日报](news/2026-10-21.md) | [7 篇](paper-reading/news/2026-10-21/README.md) |
| 2026-10-20 | [日报](news/2026-10-20.md) | [4 篇](paper-reading/news/2026-10-20/README.md) |
| 2026-10-19 | [日报](news/2026-10-19.md) | [5 篇](paper-reading/news/2026-10-19/README.md) |
| 2026-10-18 | [日报](news/2026-10-18.md) | — |
| 2026-10-17 | [日报](news/2026-10-17.md) | — |
| 2026-10-16 | [日报](news/2026-10-16.md) | [5 篇](paper-reading/news/2026-10-16/README.md) |
| 2026-10-15 | [日报](news/2026-10-15.md) | [5 篇](paper-reading/news/2026-10-15/README.md) |
| 2026-10-14 | [日报](news/2026-10-14.md) | [5 篇](paper-reading/news/2026-10-14/README.md) |
| 2026-10-13 | [日报](news/2026-10-13.md) | — |
| 2026-10-12 | [日报](news/2026-10-12.md) | [5 篇](paper-reading/news/2026-10-12/README.md) |
| 2026-10-11 | [日报](news/2026-10-11.md) | [6 篇](paper-reading/news/2026-10-11/README.md) |
| 2026-10-10 | [日报](news/2026-10-10.md) | [7 篇](paper-reading/news/2026-10-10/README.md) |
| 2026-10-09 | [日报](news/2026-10-09.md) | [6 篇](paper-reading/news/2026-10-09/README.md) |
| 2026-10-08 | [日报](news/2026-10-08.md) | [6 篇](paper-reading/news/2026-10-08/README.md) |
| 2026-10-07 | [日报](news/2026-10-07.md) | [6 篇](paper-reading/news/2026-10-07/README.md) |
| 2026-10-06 | [日报](news/2026-10-06.md) | [6 篇](paper-reading/news/2026-10-06/README.md) |
| 2026-10-05 | [日报](news/2026-10-05.md) | [6 篇](paper-reading/news/2026-10-05/README.md) |
| 2026-10-04 | [日报](news/2026-10-04.md) | [4 篇](paper-reading/news/2026-10-04/README.md) |
| 2026-10-03 | [日报](news/2026-10-03.md) | [4 篇](paper-reading/news/2026-10-03/README.md) |
| 2026-10-02 | [日报](news/2026-10-02.md) | [7 篇](paper-reading/news/2026-10-02/README.md) |

## 目录结构

| 目录 | 内容 |
| --- | --- |
| `news/YYYY-MM-DD.md` | 每日研究动态日报 |
| `paper-reading/news/YYYY-MM-DD/<短slug>/` | 论文精读笔记（`<短slug>.md` + `images/`） |
| `paper-reading/news/YYYY-MM-DD/README.md` | 当日精读索引 |

## 内容许可

- 本仓库全部文字内容（日报与精读笔记）以 [CC BY 4.0](LICENSE) 授权——转载、改写、商用均可，仅需署名。
- 精读笔记中嵌入的论文插图版权归论文原作者 / 出版社所有（figures © original authors），仅作学术评述之引用；本仓库的 CC BY 4.0 授权不覆盖这些图片。

## 自动化

每天北京时间 08:30，无人值守任务生成前一自然日的日报、对入选论文执行全文精读，并把当日日报镜像到本页后提交推送。arXiv 公告存在批次延迟，部分日期的当日投稿只能部分覆盖，具体缺口写在该期日报的「检索覆盖与精读状态」一节。
