# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-25** ｜ [日报原文](news/2026-11-25.md) · [精读索引](paper-reading/news/2026-11-25/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-25.md 自动镜像，请勿手工编辑 -->

## 2026-11-25 Embodied AI & World Models Daily

> 面向具身智能与世界模型研究员、工程师。主窗口为北京时间 11 月 25 日 00:00–23:59，补充窗口为 23–24 日。按 v1 首次提交时间划分窗口，不把公告日、仓库创建或后续修订当成首次发布。
>
> **覆盖限制：** PI 返回 429，Skild 及 HF 机构接口超时；其余入口可访问也不代表已穷尽全部站内页面。正文是已核实候选中的重点精选，不能把来源缺口描述成当天没有资讯。两篇精读已完成全文、代表图视觉审查、lint、两类审查和正式保存；其余条目仅按已验证摘要整理，未声称独立复现。

### 🔥 今日必读

#### 【世界模型 / 长程规划】Graph Anchors：把远目标改成记录路线上的近目标

**来源：** [arXiv:2611.34509v1](https://arxiv.org/abs/2611.34509v1)（达卡大学、牛津大学、Adelaide University）  
**类型：** Paper  
**首次提交：** 2026-11-25 22:58:31 北京时间  
**评分：** 88.75/100（独立两评 89、88.5）  
**关键词：** Latent Planning · Experience Graph · Contact Continuity

**一句话：** 冻结世界模型和 CEM，用训练帧稀疏图负责全局路线，让局部预测只追踪近锚点；接触任务提高跨回合切换代价，保留真实推过物体的连续转移。

![Long-Horizon Planning with Latent World Models via Graph Anchors 代表图](paper-reading/news/2026-11-25/graph-anchors/images/page_007_fig_figure_3_review.png)

[全文精读](paper-reading/news/2026-11-25/graph-anchors/graph-anchors.md)

**技术要点：**

- 诊断区分两个失效：远处整图潜距离逐渐没有方向信息，接触时整图代价又可能重手臂姿态、轻物体进展。后者不是简单延长规划时域就能解决。
- 每五个环境步建立一个训练帧节点，有向时间边记录真实转移；10 近邻连接局部相似帧，阈值取单动作块距离中位数。反向 Dijkstra 缓存到目标的路线，测试回合排除在图外。
- 导航配置 K=6、跨回合代价 1；接触配置 K=2、代价 3。CEM 评价整条预测中最接近锚点的时刻，避免要求机器人在中间目标停住。
- PointMaze-Medium 的 200 步目标约 13→85%，Large 的 400 步目标 8→87%；Push-T 150 步目标 5→71%，但普通导航锚点仅约 30%。Reacher 存在其他方法更好的反例。

**为什么值得关注：** 这项工作把全局可达性与局部视觉评分分工，并给出可检查的排序、图连边和接触连续性诊断。全部为仿真，仍依赖离线覆盖和可靠短期模型；图上条件性进度论证不是实际机器人安全保证，基线的训练预算及真实位置辅助也必须对齐。

**资源：** Paper：[arXiv:2611.34509v1](https://arxiv.org/abs/2611.34509v1)。[作者项目页](https://syed-nazmus-sakib.github.io/graph-anchors/) 已访问；论文所链接 GitHub 代码地址本次连接失败，未确认代码可下载，不将论文链接等同权重发布。

### 📄 论文雷达

#### 【力感知 / 表征评测】Can Visual World Models See Force?

**来源：** [arXiv:2611.34422v1](https://arxiv.org/abs/2611.34422v1)  
**首次提交：** 2026-11-25 22:12:10 北京时间  
**关键词：** 力感知 / 表征评测  
**值得关注程度：** 87.75/100（独立两评 88.5、87）  
**核心贡献：** 统一轻量探针读取 13 种冻结模型，区分接触检测、回合力变化和力幅值。Hoi! 夹爪视角最佳 V-JEPA 的接触 R² 为 0.166，RH20T 为 0.133；多数模型接触检测尚可，却压缩力范围。力监督 LoRA 跨域相关改善，但幅值 R² 反而下降，不能写成准确估力已迁移。

![Can Visual World Models See Force? 代表图](paper-reading/news/2026-11-25/see-force/images/page_004_fig_figure_2_review.png)

[全文精读](paper-reading/news/2026-11-25/see-force/see-force.md)

#### 【人类数据 / 物理修正】DexEngine: Scaling Human Demonstrations into Physically Executable Whole-Robot Data

**来源：** [arXiv:2611.33579v1](https://arxiv.org/abs/2611.33579v1)  
**首次提交：** 2026-11-25 08:46:23 北京时间  
**关键词：** 人类数据 / 物理修正  
**值得关注程度：** 83.75/100（独立两评 84、83.5）  
**核心贡献：** DexEngine 先把人类手物运动放到机械臂可达范围，求解臂手跟随，再用残差 RL 在物理仿真中修正。从九个人类数据集生成四类灵巧手数据，摘要报告 65,000 轨迹与 325,000 回合、共 578 小时回合数据；轨迹、回合和增强量不可混计成独立人类示范。

#### 【跨本体 VLA】HoloBrain-0.5 Technical Report

**来源：** [arXiv:2611.34449v1](https://arxiv.org/abs/2611.34449v1)  
**首次提交：** 2026-11-25 22:28:05 北京时间  
**关键词：** 跨本体 VLA  
**值得关注程度：** 83.5/100（独立两评 84、83）  
**核心贡献：** HoloBrain-0.5 将 URDF 关节轴、坐标系和 TCP 标准化，在共享三维运动学表示中生成连续或离散动作，预训练覆盖 15 类本体、超过一万小时数据。摘要报告离散模型六项仿真均值 56.77%、连续版 49.71%；七项真机 87.76% 是进度分，不能改成整任务成功率。

#### 【快速 MPC / 编译控制】$\mu$MPC: Microsecond-Scale Nonlinear and World Model Control from Edge to GPU via Koopman-Linearized Precompilation

**来源：** [arXiv:2611.34597v1](https://arxiv.org/abs/2611.34597v1)  
**首次提交：** 2026-11-25 23:56:47 北京时间  
**关键词：** 快速 MPC / 编译控制  
**值得关注程度：** 83.25/100（独立两评 84、82.5）  
**核心贡献：** µMPC 预计算有限时域输入输出映射，把 Koopman 提升状态消去为仅含动作的 QP，固定原始算子支持矩阵向量迭代。摘要分别报告桌面 CPU 最低 23µs、168MHz 微控制器 24ms、2048维视觉模型规划 0.4ms；这些是不同任务硬件的口径，不能拼成同一个端到端系统。

#### 【弹性地形 / Sim-to-Real】Riding the Wave: Sim-to-Real Humanoid Control on Elastic Terrain

**来源：** [arXiv:2611.34569v1](https://arxiv.org/abs/2611.34569v1)  
**首次提交：** 2026-11-25 23:36:13 北京时间  
**关键词：** 弹性地形 / Sim-to-Real  
**值得关注程度：** 82.75/100（独立两评 83.5、82）  
**核心贡献：** RIPPLE 将预张力质点弹簧网格及变形接触集成进 MJLab，分阶段训练仅本体感知的人形平衡与跳跃，部署 MagicBot Z1 蹦床。摘要中的至少 98.7% 站立成功率是三种子仿真，不是实机统计；代码表述为计划发布，项目视频不等同完整代码。

#### 【视频监督 / 动作学习】CamAct: Learning Robotic Manipulation from In-the-Wild Videos via Camera Motion

**来源：** [arXiv:2611.34257v1](https://arxiv.org/abs/2611.34257v1)  
**首次提交：** 2026-11-25 20:19:59 北京时间  
**关键词：** 视频监督 / 动作学习  
**值得关注程度：** 80.5/100（独立两评 81、80）  
**核心贡献：** CamAct 利用野外视频恢复的相机运动补充 VLA 训练，视频不必包含人类物体操作。摘要报告 LIBERO 96.40→98.10%、RoboCasa365 22.96→29.32%；应继续核查相机运动提取、机器人动作对齐及新增数据量，不能把摄影机运动天然视为可执行动作。

#### 【触觉 / WAM】CoTacWAM: Joint Modeling of Vision and Touch for Robotic Manipulation

**来源：** [arXiv:2611.34117v1](https://arxiv.org/abs/2611.34117v1)  
**首次提交：** 2026-11-25 18:18:08 北京时间  
**关键词：** 触觉 / WAM  
**值得关注程度：** 79.25/100（独立两评 79.5、79）  
**核心贡献：** CoTacWAM 对齐腕部视觉与触觉的共同接触语义，同时保留各模态特有证据，与头部场景上下文共同预测动作；独立失败检测器确认失败后再触发修正。摘要描述四项真机及缺失输入实验，但未给出足以量化总体收益的数字，本期不补猜成功率，也不把自主重试等同一次成功。

### 🛠 工程与开源

本次检查了 MuJoCo、Genesis、Isaac Lab、LeRobot 的官方发布接口。版本、代码链接和权重须分别确认，不把旧发布改标新日期，也不把计划开源写成已开源。新论文的工程主张以论文原文／摘要为依据，本期没有实际部署复现；HF 接口访问失败，权重检索覆盖不完整。

### 💬 社区信号

已检查 HN 和 GitHub 机器人相关入口。未确认到足够独立且在目标窗口内的技术讨论来支撑“社区集中关注”的结论；Star、产品宣传与融资不作为技术质量证据。该描述仅限本次核实范围。

### 🔎 补充窗口筛选记录

| 事件 | 实际北京时间 | 处理 |
| --- | --- | --- |
| MotionPort | 23 日 04:47:53 | 23 日已有日报与精读，去重 |
| G0.7 | 24 日 10:17:04 | 24 日已有日报与精读，去重 |
| LeanWAM | 24 日 08:50:08 | 24 日已有日报与精读，去重 |

### 📊 今日技术趋势

长程规划的瓶颈不仅是预测模型能否还原未来，还包括目标代价是否有方向、经验图是否保留物体接触。另一条线是把难以从视频自动获得的信息显式纳入系统：力监督、触觉、运动学结构和物理修正数据。它们各自提供了可检验的先验，比较时应固定传感输入、训练预算和成功率／进度口径，而不是只看参数规模或摘要中的最大加速比。

### 检索与精读状态

官方 submittedDate API 的主窗口加补充窗口返回 1,856 条，与接口总数一致；对技术关键词与 cs.RO 召回的主窗口 146 条候选逐条打开 abs，核实首次提交、版本、标题、作者与摘要。cs.RO、cs.AI、cs.LG、cs.CV recent 列表均直接获取；分类交叉重复不累加为独立论文。精选八事件使用研究权重 4/3/2/1/0 两次评分，均为 T1，门槛 62；候选池不等同全部通过预筛或全文评审。

两篇精读均完成 PDF 全文抽取覆盖核对、方法图视觉审查、Grounding Lint、八项 Final Note Lint、内容与可读性审查、正式保存及 SHA-256 校验。每篇 1 图 materialized、0 placeholder。见[精读索引](paper-reading/news/2026-11-25/README.md)。PI 429、Skild 与 HF 超时仍是来源缺口，不能据此断言当天没有研究动态。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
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
