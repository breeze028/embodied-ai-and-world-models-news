# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-12-06** ｜ [日报原文](news/2026-12-06.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-12-06.md 自动镜像，请勿手工编辑 -->

## 2026-12-06 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师的研究与工程资讯。
>
> **来源检查不完整：本期为检索核查版，不是完整成果筛选版。** 主窗口为北京时间 12 月 6 日 00:00—23:59，补充窗口为 12 月 4—5 日。官方列表最新公告仍为 12 月 4 日；三日 API 返回 118 条，分类/关键词召回 44 条，逐条 abs 的标题、摘要与 v1 提交时间均已抓取核验，全部属于补充窗口。独立主窗口 API 查询返回 HTTP 429，不能将其解释为没有投稿。剩余候选完整相关性裁决及独立双评分未完成，本期不据此作“无达标资讯”结论。

### 🔥 今日必读

暂不新增未经完整筛选的论文条目。主窗口尚未确认可收录的首发研究，来源覆盖又存在缺口；这不是对 12 月 6 日研究产出的完整判断。

前一期已发布的 [SageVLA-A2、SeeingTouch 与 WDDQ 精读](paper-reading/news/2026-12-05/README.md)可继续阅读，它们实际提交于 12 月 4 日。本文不把这些旧稿重新标为 6 日首发，也不把未完成筛选的其他候选当作已经排除。

### 📄 论文雷达

本期不新增未经双评分的雷达。44 条补充窗口候选已完成时间与摘要页获取，但完整内容筛选尚未完成；不能用抓取成功代替技术价值判断。精读数量为 0，原因是本期尚未形成完成筛选的论文入选集合，而非认定当天没有值得精读的论文。

### 🛠 工程与开源

#### 官方版本发布时间核对

以下仅为版本核对，不是当天新发布。四个官方 GitHub releases API 均成功响应；时间已换算为北京时间。

| 项目 | 最新返回版本 | 发布时间（北京时间） | 本期处理 |
|---|---|---|---|
| [MuJoCo 4.1.0](https://github.com/google-deepmind/mujoco/releases/tag/4.1.0) | 4.1.0 | 12 月 2 日 00:22 | 窗口外，不重复报为更新 |
| [Isaac Lab v3.0.0](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0) | v3.0.0 | 10 月 20 日 10:05 | 窗口外 |
| [LeRobot v0.7.0](https://github.com/huggingface/lerobot/releases/tag/v0.7.0) | v0.7.0 | 11 月 6 日 01:13 | 窗口外 |
| [Genesis v1.5.0](https://github.com/Genesis-Embodied-AI/genesis-world/releases/tag/v1.5.0) | v1.5.0 | 11 月 23 日 10:15 | 窗口外 |

版本标签发布时间不能代替未打标签的代码、权重或研究发布检查；这里只对所列 releases 结果负责。

#### 新仓库发现

按 `created:2026-12-06` 查询 robotics、VLA、world-model，分别返回 492、66、39 个结果；每个查询仅抓取按 stars 排序的前 10 项，含大量关键词误匹配，也不是北京时间精确发布时间筛选。没有将检索计数当作独立研究事件数。

[NikoHsu/VLN-Dog](https://github.com/NikoHsu/VLN-Dog) 的描述声称提供四足机器人视觉语言导航栈；目前仅查到仓库元数据，尚未核验 README、实验、代码可运行性和具体首发时间，保留为 UNKNOWN 线索，不赋予研究结论，也不以少量 star 推断热度。其他教学作业、普通集成和同名 VLAN 网络配置不构成可确认的具身研究发布。

### 💬 社区信号

HN 的按时间 robot 关键词查询成功，但只取最近 50 条，含评论和无关结果，不能代表整日社区讨论。出现 [Physical Intelligence 研究解读线索](https://generalrobots.substack.com/p/physical-intelligence-wins-the-olympics)，尚未回溯并核验其一手研究、首发日期和技术细节；PI 官方访问本次返回 429，因此不将二手标题中的胜负主张写成事实。

机器人表演视频、产品和政策消息不作为技术成果收录。Reddit 请求发生 TLS/连接中断；其他社区未完成系统检查。本期不作“没有社区热度”判断。

### 🔎 补充窗口筛选记录

[cs.RO recent](https://arxiv.org/list/cs.RO/recent)、[cs.AI recent](https://arxiv.org/list/cs.AI/recent)、[cs.LG recent](https://arxiv.org/list/cs.LG/recent)、[cs.CV recent](https://arxiv.org/list/cs.CV/recent) 均已直接访问，未用通用网页搜索发现新投稿。列表公告日期与提交日期分开处理。44 条候选的窗口归属来自 abs 的首次提交时间，而不是网页公告日。

| 检查项 | 结果 | 限制 |
|---|---|---|
| 官方四分类 recent 列表 | HTTP 200；最新公告 12 月 4 日 | 周末尚未公告的内容可能不在列表 |
| 主窗口加 48 小时补充 API | 118 条，44 条相关召回；abs 44/44 可解析 | 不代表完整人工筛选 |
| 仅主窗口 API | HTTP 429 | 查询失败，不能当作零结果 |
| 重点机构、会议、仿真生态页面 | 多数 HTTP 200；PI 429 | 访问性检查不等于所有动态内容的日期级核对 |
| NVIDIA、LeRobot HF 端点 | 超时 | 权重发布覆盖不完整 |
| 四项目 releases API | 全部 HTTP 200 | 只检查最近五个 release |
| GitHub 新仓库搜索 | 三组查询成功 | 只看各组前十项元数据 |
| HN / Reddit | HN 成功，Reddit 连接失败 | HN 截断、跨平台覆盖不足 |

本期没有已完成独立双评分的新入选事件，不伪造分数，不把 UNKNOWN 当作 BLOCK。完整筛选与精读范围仍待后续补齐；已通过全部校验的往期笔记不复制成新日期产物。[本期精读状态](paper-reading/news/2026-12-06/README.md)。

### 📊 今日技术趋势

当前证据不足以概括 12 月 6 日的技术趋势。官方周末公告滞后和源站限流应与真实研究产出区分；旧版本、旧论文和待核仓库均不能用于凑出当天的新趋势。本期可确认的是上述来源检查结果及其边界。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
| 2026-12-06 | [日报](news/2026-12-06.md) | — |
| 2026-12-05 | [日报](news/2026-12-05.md) | [3 篇](paper-reading/news/2026-12-05/README.md) |
| 2026-11-30 | [日报](news/2026-11-30.md) | [1 篇](paper-reading/news/2026-11-30/README.md) |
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
