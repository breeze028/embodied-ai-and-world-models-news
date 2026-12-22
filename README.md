# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-12-21** ｜ [日报原文](news/2026-12-21.md) · [精读索引](paper-reading/news/2026-12-21/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-12-21.md 自动镜像，请勿手工编辑 -->

## 2026-12-21 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师。主窗口：12 月 21 日 00:00–23:59；补充窗口：12 月 19–20 日，均为北京时间。**来源检查不完整**，不能理解为当天无资讯。

本期新增重点是从失败状态继续学习：AuroRUA 恢复导致失败的仿真回合，ResetBot 则恢复能够保持接触的完整控制状态。两篇均已全文精读并保存代表图。周一官方列表公告了周五晚提交的论文；下文论文全部按实际北京时间 **12 月 19 日**标为补充窗口，不伪装成 21 日新投稿。

### 🔥 今日必读

#### 【操作与抓取】AuroRUA：从失败根因处重放，让反思变成恢复能力

**来源：** [arXiv:2612.31345v1](https://arxiv.org/abs/2612.31345)（T1；NTU S-Lab / ACE Robotics）  
**类型：** Paper  
**发布时间：** 2026-12-19 02:53:37（北京时间，**补充窗口**）  
**评分：** 89 / 88，平均 **88.5/100**  
**关键词：** Robot-use Agent · Reflective Fine-tuning · Failure Recovery

**一句话：** 审计失败轨迹以定位根因回合，恢复仿真快照后带反思重试，再用成功恢复轨迹监督训练不读取反思的代理。

![AuroRUA 失败审计与重放](paper-reading/news/2026-12-21/aurorua/images/page_004_fig_fig_2_review.png)
*代表图：原文 Fig. 2，采样、审计、恢复、成功轨迹筛选与训练链已对照源页审查。*

**技术要点：** 互补感知与运动工具让代理能切换解决途径，教师收集时随机移除工具以增加覆盖。审计综合仿真状态、视频帧和文字轨迹，反思不能含具体未来答案；成功恢复样本训练时移除反思。LIBERO-PRO 从互补工具 SFT 的 77.1% 到 80.9%，ManiSkill3 为 53.8%。真实单臂成功 17/25，双臂两任务各 7/10；真机没有调用 VLA。

**为什么值得关注：** 将有限采样集中在错误分叉点，而不是反复从头探索。仍依赖可回滚仿真状态与特权审计；平均 3.1 秒是每次工具响应，不能当成整任务耗时或实时控制频率。

**资源：** [Paper](https://arxiv.org/abs/2612.31345) · [项目页](https://auro-rua.github.io/) · [完整精读](paper-reading/news/2026-12-21/aurorua/aurorua.md)。项目页 HTTP 200，但本次未找到可交叉确认的代码及模型权重入口，不将标题中的 Open-Source 当作已核验发布状态。

### 📄 论文雷达

以下全部为北京时间 **2026-12-19 首次 arXiv 提交，补充窗口**。除 ResetBot 外，本栏仅核对摘要页及可用一手说明，未标为全文精读。分数为编辑判断。

#### 【运动与全身控制】ResetBot

**来源：** [arXiv:2612.31359v1](https://arxiv.org/abs/2612.31359)  
**实际提交：** 12 月 19 日 02:58:48（北京时间）  
**关键词：** 带载重置 · 五连杆动作  
**核心贡献：** 恢复物理状态时同时恢复关节目标预载和控制历史，使接触能持续到策略接管。冻结 BFM 提供平衡先验，仿真五任务学到多种策略；真机箱置物仅 17/26，且使用动捕，不应将训练成功率视为泛化保证。  
**值得关注程度：** 87 / 86，平均 **86.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31359)

![ResetBot 重置库与五连杆控制](paper-reading/news/2026-12-21/resetbot/images/page_003_fig_fig_2_review.png)
*代表图：原文 Fig. 2，保留初始化、策略、冻结跟踪器及训练回路，已通过视觉审查。*

[完整精读](paper-reading/news/2026-12-21/resetbot/resetbot.md)。论文给出的项目地址本次 HTTP 404，未确认开放代码与权重。

#### 【数据与Benchmark】Refusal Does Not Reliably Generalize When Models Are Embodied

**来源：** [arXiv:2612.31228v1](https://arxiv.org/abs/2612.31228)  
**实际提交：** 12 月 19 日 01:55:22（北京时间）  
**关键词：** 机器人安全 · 感知退化  
**核心贡献：** 比较六种模型在真实机器人与 VLA 指令接口中的危险指令拒绝表现，发现拒绝行为对观测质量与接口敏感。该结果提示部署需在动作执行层加入独立约束；本期仅概述防御结论，不将语言拒绝等同物理安全保证。  
**值得关注程度：** 84 / 82，平均 **83/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31228)

#### 【世界模型】ExecWorld

**来源：** [arXiv:2612.31059v1](https://arxiv.org/abs/2612.31059)  
**实际提交：** 12 月 19 日 00:07:50（北京时间）  
**关键词：** 执行反馈 · 视频到仿真  
**核心贡献：** 对视频合成出的可执行世界运行示范及探测任务，汇集视觉一致性、物理有效性和任务约束反馈，定位并修正模型与策略。报告 Video2World 分数 68.14；需分清基准分数提升与真实环境保真保证。  
**值得关注程度：** 80 / 82，平均 **81/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31059)

#### 【世界模型】Designing JEPAs for Control

**来源：** [arXiv:2612.31136v1](https://arxiv.org/abs/2612.31136)  
**实际提交：** 12 月 19 日 00:48:36（北京时间）  
**关键词：** 谱几何 · 潜在可控性  
**核心贡献：** 用关系 Dirichlet 目标约束潜在表示几何，并研究坐标条件数、曲率和仿射近似误差。特定 Brunovský 参数化保证 Kalman 可控；保证受模型形式和局部假设限制，不等于任意学习表示都可控制。  
**值得关注程度：** 80 / 78，平均 **79/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31136)

#### 【模仿学习与策略】GFC

**来源：** [arXiv:2612.31145v1](https://arxiv.org/abs/2612.31145)  
**实际提交：** 12 月 19 日 00:52:53（北京时间）  
**关键词：** 轨迹几何 · 结构化扰动  
**核心贡献：** 以轨迹级黎曼度量描述时间耦合，用随机自伴场及矩阵指数改变度量，再以度量梯度流产生扰动。方法改变生成策略的前向破坏过程；需进一步核对终端源分布要求及计算开销，未做独立复现。  
**值得关注程度：** 80 / 77，平均 **78.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31145)

#### 【操作与抓取】From Episodic to Continual Robot-Use Agents

**来源：** [arXiv:2612.31068v1](https://arxiv.org/abs/2612.31068)  
**实际提交：** 12 月 19 日 00:13:48（北京时间）  
**关键词：** 持久世界状态 · 异步执行  
**核心贡献：** 以共享空间访问、主动协调和有证据的记忆连接连续感知与执行，减少逐任务重启造成的旅行及推理浪费。三场景各八项在线任务完成率由 91.7% 到 99.2%；场景规模和记忆复用协议限制外推。  
**值得关注程度：** 77 / 76，平均 **76.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31068)

#### 【感知与多模态】Contact CO.

**来源：** [arXiv:2612.31204v1](https://arxiv.org/abs/2612.31204)  
**实际提交：** 12 月 19 日 01:36:07（北京时间）  
**关键词：** 接触约束 · 遮挡追踪  
**核心贡献：** 把三维接触点对齐为 RGB-D 裁剪的输入通道，并用接触损失约束预测表面。重遮挡段 ADD 阈值召回 34.3%，同数据视觉微调为 17.5%；是物体状态追踪收益，尚不能直接换算成操作成功提升。  
**值得关注程度：** 75 / 74，平均 **74.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.31204)

### 🛠 工程与开源

- [Isaac Lab 3.1](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.1.0) 与 [Genesis v1.7.0](https://github.com/Genesis-Embodied-AI/genesis-world/releases/tag/v1.7.0) 已在 [上一期](news/2026-12-20.md) 报告，本期检查官方 release API 后没有将同一版本重复算新事件。MuJoCo、LeRobot 最近 release 不在本次新发布窗口。
- [NVIDIA SceneFields](https://huggingface.co/nvidia/scenefields) 的更新时间落在 21 日，但仓库实际创建于北京时间 12 月 13 日，模型卡对应此前工作；没有核实到本窗口重大方法或权重变化，因此不把更新时间当首发。
- [Cosmos3-H-Dreams](https://huggingface.co/nvidia/Cosmos3-H-Dreams) 的模型卡声明 12 月 18 日更新量化检查点，最后修改时间为北京时间 19 日；同卡后文仍称其他精度未验证。量化文件差异、发布日期时区与资格说明尚未核清，保留 UNKNOWN，不据此报告可复现的性能提升。

### 💬 社区信号

HN 本次三日时间过滤结果包含“Third Thumb”人类适应实验、数据索引及站点访问策略讨论。后两类没有提供新的已核验机器人学习方法；Third Thumb 线索已回溯 Cambridge 原文，但不能仅凭人体适应新闻推导机器人控制创新。没有据此虚构技术热点或独立复现结论。Reddit 两个社区返回 403，其他研究者社区尚未完成日期级检查，覆盖不完整。

### 🔎 补充窗口筛选记录

直接获取 arXiv cs.RO、cs.AI、cs.LG、cs.CV 官方 recent 列表，最新公告日为 **12 月 21 日**。按 UTC 18 日 16:00 至 21 日 15:59（对应北京时间三日窗口）查询官方 API，返回 75 条；保留全部 cs.RO，并对交叉分类标题及摘要关键词预筛，召回 15 条。15 条 abs 的标题、摘要、全部版本提交时间均核对成功：11 条相关性 PASS 均完成双评分，4 条 BLOCK。1 条 PASS 为 2012 年已发表论文的补上载，未作为新成果；其余 10 条通过 T1 门槛。主窗口独立 submittedDate 查询返回 0，但公告与索引有滞后，不能据此断言 21 日无新研究。

| 论文 | v1 北京时间（12 月 19 日） | 取舍与双评分 |
| --- | --- | --- |
| [arXiv:2612.31362v1](https://arxiv.org/abs/2612.31362) | 02:59:52 | 68/69 → 68.5；主题优先级后置；空间智能综述含具身应用，但覆盖很广，缺少单个新控制机制的实验 |
| [arXiv:2612.31359v1](https://arxiv.org/abs/2612.31359) | 02:58:48 | 87/86 → 86.5；已入选；完整控制器状态重置与平衡先验结合；单种子和真机小样本限制证据 |
| [arXiv:2612.31345v1](https://arxiv.org/abs/2612.31345) | 02:53:37 | 89/88 → 88.5；已入选；失败定位、反思重放、工具与跨本体实验，明确每次响应及审计成本边界 |
| [arXiv:2612.31328v1](https://arxiv.org/abs/2612.31328) | 02:47:47 | BLOCK：纯软件代理的离线交互自训练，没有物理机器人或决策世界模型落点 |
| [arXiv:2612.31303v1](https://arxiv.org/abs/2612.31303) | 02:36:47 | BLOCK：CT生理属性估计，非具身智能研究 |
| [arXiv:2612.31283v1](https://arxiv.org/abs/2612.31283) | 02:24:23 | 73/72 → 72.5；主题优先级后置；软体形状学习与连续时间间隙界；约2秒离线或准静态规划 |
| [arXiv:2612.31228v1](https://arxiv.org/abs/2612.31228) | 01:55:22 | 84/82 → 83；已入选；机器人执行中的拒绝与感知质量可靠性评测，提供防御审查动机 |
| [arXiv:2612.31204v1](https://arxiv.org/abs/2612.31204) | 01:36:07 | 75/74 → 74.5；已入选；接触点加入跟踪器输入及损失，重遮挡物体追踪与真实触觉数据验证 |
| [arXiv:2612.31180v1](https://arxiv.org/abs/2612.31180) | 01:18:08 | 48/46 → 47；旧作补上载，排除；API journal_ref为RSS2012，DOI明确；2026 arXiv上载不是首次公开，不作新研究推荐 |
| [arXiv:2612.31145v1](https://arxiv.org/abs/2612.31145) | 00:52:53 | 80/77 → 78.5；已入选；轨迹黎曼度量引导随机扰动过程，需核查复杂度与终端源条件 |
| [arXiv:2612.31136v1](https://arxiv.org/abs/2612.31136) | 00:48:36 | 80/78 → 79；已入选；学习坐标谱几何与可控仿射动态，理论保证具有局部与参数化条件 |
| [arXiv:2612.31123v1](https://arxiv.org/abs/2612.31123) | 00:42:17 | BLOCK：经济系统建模，非物理具身世界模型 |
| [arXiv:2612.31082v1](https://arxiv.org/abs/2612.31082) | 00:21:39 | BLOCK：生理健康建模，非机器人控制世界模型 |
| [arXiv:2612.31068v1](https://arxiv.org/abs/2612.31068) | 00:13:48 | 77/76 → 76.5；已入选；持久状态与执行连续性交互减少移动操作跨任务开销 |
| [arXiv:2612.31059v1](https://arxiv.org/abs/2612.31059) | 00:07:50 | 80/82 → 81；已入选；执行示范和探测任务产生分层反馈，迭代修正视频到仿真世界 |

旧作核对：[Walking and Running on Yielding and Fluidizing Ground 的原始 DOI](https://doi.org/10.15607/RSS.2012.VIII.044) 与官方 API 的 RSS 2012 journal_ref 一致。arXiv 的新编号、首次上载时间不等于论文首次公开时间。BAIR 12 月 21 日的 [Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) 也已跟进正文：主要为语言模型服务与验证器，不因来源知名或“continual”关键词而纳入具身资讯。

评分五维依次为技术份量、信息增量、证据、相关性、社区，论文权重 4/3/2/1/0；两次按同一标准独立给分，表列其平均。没有可确认社区信号时不虚增热度。论文与项目按同一事件处理，已报告版本不重复计数。

### 📊 今日技术趋势

已核验论文呈现两类初始化问题：AuroRUA 需要恢复造成错误的决策时刻，ResetBot 需要恢复能持续受力的控制状态。前者减少无效探索，后者避免几何可行却动力学不可续的初态。二者都提醒我们，训练数据覆盖不能只看场景数量，还要看策略能否从被采样的状态继续采取有效动作。

### 来源覆盖与精读状态

arXiv 四份列表与两个日期 API 均 HTTP 200，15 条候选全部完成摘要页核对与取舍，11 条 PASS 均双评分。这里完成的是该召回池筛选，不能等同完整互联网覆盖。

机构与会议入口：GEAR、Skild、1X、Figure、TRI、Stanford、Berkeley、CMU、MIT 及所列会议页面可访问；PI 返回 429，DeepMind 请求超时。BAIR 的当日文章已跟进，其他部分动态页面与国内机构、会议逐论文检查仍有缺口。GitHub 四类时间搜索均 403，未尝试交互登录或更换权限；四个官方 release API 和两个 HF 列表可访问，重点权重时间问题已如实记录。Reddit 403，X / Bluesky 等尚未完整核查。上述失败和未完成部分都不计为无资讯。

全文精读范围为必读 AuroRUA 和雷达最高分 ResetBot：身份验证、PDF 提取覆盖、证据计划、Grounding Lint、八项 Final Note Lint、最终质量与可读性审查、正式保存全部通过；各 1 张物化代表图、0 占位，最终 SHA 与 lint 一致。其他雷达条目未声称全文精读。[当日精读索引](paper-reading/news/2026-12-21/README.md) · [历史归档](news/)。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
| 2026-12-21 | [日报](news/2026-12-21.md) | [2 篇](paper-reading/news/2026-12-21/README.md) |
| 2026-12-20 | [日报](news/2026-12-20.md) | [2 篇](paper-reading/news/2026-12-20/README.md) |
| 2026-12-08 | [日报](news/2026-12-08.md) | [2 篇](paper-reading/news/2026-12-08/README.md) |
| 2026-12-07 | [日报](news/2026-12-07.md) | [1 篇](paper-reading/news/2026-12-07/README.md) |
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

更早的 1 期见 [news/](news/)。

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
