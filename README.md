# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-24** ｜ [日报原文](news/2026-11-24.md) · [精读索引](paper-reading/news/2026-11-24/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-24.md 自动镜像，请勿手工编辑 -->

## 2026-11-24 Embodied AI & World Models Daily

> 面向具身智能与世界模型研究员、工程师。主窗口：北京时间 11 月 24 日 00:00–23:59；补充窗口：22–23 日。
>
> **来源覆盖仍不完整：** 已直接获取 cs.RO / cs.AI / cs.LG / cs.CV recent 列表，并用官方 submittedDate API 交叉核实首次提交时间；PI 返回 429，Hugging Face 两个机构接口超时。CriticJEPA 论文标注的代码地址返回 404。本文不把访问失败写成“当天没有资讯”，也不把候选检索等同于逐篇全文审查。三篇标注精读的论文已完成全文、图像、lint、审查与正式保存；其余雷达基于已核实摘要，文中明确标注。

### 🔥 今日必读

#### 1. 【WAM / 长历史】G0.7：把视频预测留在训练，把五分钟真实历史带进控制

**来源：** [arXiv:2611.31822v1](https://arxiv.org/abs/2611.31822v1)（Galaxea）  
**类型：** Paper  
**首次提交：** 2026-11-24 10:17:04 北京时间  
**评分：** 89.75/100（两评 91、88.5）  
**关键词：** World Action Model · Long Context · Fast Inference · Human Ego Video

**一句话：** 同一检查点通过随机注意力掩码支持先想象后行动和直接动作解码，滑动 KV 缓存保存真实观测与可选人类示范，在线无需生成未来视频。

![G0.7: Scaling Up a Fast World Action Model with Long Context 代表图](paper-reading/news/2026-11-24/g07/images/page_002_fig_figure_1_review.png)

[全文精读](paper-reading/news/2026-11-24/g07/g07.md)

**技术要点：**

- 原生长序列预训练使用可变块数和随机位置偏移；每动作块一帧的真实历史进入干净视频潜变量缓存，动作五步去噪输出 16 步块，RTC 将下一块计算与当前执行重叠。
- 人类第一视角视频经三维手部跟踪映射成腕部 TCP 与指尖表示；视频监督在两种推理路径中始终参与训练，跟踪不佳片段仍可贡献视频学习。
- 五套仿真后训练均分 70.8；真机 R1 Pro 零样本抓放 12/25，R1 Lite 27/50。ICL 中间训练后的 ID/OOD 为 96.7/93.3%，每任务每设置仅 15 次，且并非未经任务适配。
- RTX 5090 的同精度 BF16 比较是 Fast 156ms、IDM 457ms；60ms 是部署 FP8。宣传口径 7.6 倍混合了路径和精度／实现差异。七任务 86.9% 是平均进度，装袋的成功率 63% 与进度 84% 必须分开。

**为什么值得关注：** 视频先验、长记忆与实时控制可以通过训练／部署接口拆分，而非每次控制都先渲染未来。报告尚未披露足以重建训练预算的绝对语料规模，五分钟上下文的最坏时延和内存也未系统量化。

**资源：** Paper：[arXiv:2611.31822v1](https://arxiv.org/abs/2611.31822v1)；本次未找到可确认且可访问的官方代码与权重，不将其他版本或同名模型当成本期发布。

#### 2. 【轻量 WAM / 蒸馏】LeanWAM：冻结视频教师，把未来压缩后留给小策略

**来源：** [arXiv:2611.31740v1](https://arxiv.org/abs/2611.31740v1)（密歇根大学）  
**类型：** Paper  
**首次提交：** 2026-11-24 08:50:08 北京时间  
**评分：** 85.75/100（两评 86.5、85）  
**关键词：** Predictive Codes · Frozen Video Model · Distillation · Efficient Control

**一句话：** 训练阶段用 32×32 预测码条件化冻结 Cosmos，并提取互补世界词元，再蒸馏给 1.431B 策略；部署不保留大型视频生成器。

![LeanWAM: Learning Latent World Action Models from Frozen Video Models 代表图](paper-reading/news/2026-11-24/leanwam/images/page_002_fig_figure_2_review.png)

[全文精读](paper-reading/news/2026-11-24/leanwam/leanwam.md)

**技术要点：**

- 未来片段的 VAE 与 DINOv3 特征经 Q-Former 汇聚；冻结视频模型的语义、几何、RGB 与动作监督共同塑造码，梯度可以穿过冻结教师。
- 第二阶段只看当前图像和语言；世界专家通过当前表示影响动作专家，动作专家不能直接读未来查询。当前表示算一次、缓存 KV，动作十步 Euler 去噪。
- LIBERO 98.4%，LIBERO-Plus 总计 84.6%，π0.5 为 84.4%；相机扰动收益较大，但机器人初态扰动 61.8% 低于 π0.5 的 73.6%。RoboTwin 93.1% 仅为固定十任务子集，非全 50 任务。
- A100 上 JAX 25.1±0.7ms／块，PyTorch 63.1±3.4ms，排除传输、预处理、通信与执行。解冻视频教师降至 79.6%，移除双蒸馏降至 75.8%；部分第一阶段消融同时移除世界词元，不能单组件归因。

**为什么值得关注：** 它具体展示如何在冻结教师中学习可控条件，再把预测监督与部署计算分开。没有大规模动作预训练仍使用强视觉、语言和视频预训练，且论文全部控制实验为仿真；总分仅高 0.2 点也不是统计显著优势的证明。

**资源：** Paper：[arXiv:2611.31740v1](https://arxiv.org/abs/2611.31740v1)；[作者项目页](https://shaolonl-16.github.io/leanwam/) 已访问，当前页面未提供可确认公开代码／权重链接。

### 📄 论文雷达

#### 【潜模型规划】CriticJEPA: World Models Are Better Critics Than Optimizers

**来源：** [arXiv:2611.32357v1](https://arxiv.org/abs/2611.32357v1)  
**首次提交：** 2026-11-24 18:30:16 北京时间  
**关键词：** 潜模型规划  
**值得关注程度：** 86/100（两评 87、85）  
**核心贡献：** CriticJEPA 把目标相关流提案交给冻结层级模型评价，并只做短锚定修正。AntMaze 三模型均值由 67.6% 到 89.1%，规划运算量 131→5.11 TFLOPs／回合；三层 Push-T 仍只有 22.7%，运算量不等于实机时延。

![CriticJEPA: World Models Are Better Critics Than Optimizers 代表图](paper-reading/news/2026-11-24/criticjepa/images/page_005_fig_figure_3_review.png)

[全文精读](paper-reading/news/2026-11-24/criticjepa/criticjepa.md)

**资源状态：** [作者项目页](https://daybraeklaxry.github.io/criticjepa/) 可访问；论文链接的代码地址本次返回 404，不能写成代码已可用。

#### 【异构示范 / ICL】Any2Act: Scaling In-Context Robot Learning from Heterogeneous Demonstrations

**来源：** [arXiv:2611.32353v1](https://arxiv.org/abs/2611.32353v1)  
**首次提交：** 2026-11-24 18:28:46 北京时间  
**关键词：** 异构示范 / ICL  
**值得关注程度：** 85.25/100（两评 85.5、85）  
**核心贡献：** Any2Act 把示范转换到执行机器人的相机布局与动作空间，以 120 万真实轨迹学习跟随，再用少量配对适配人类、仿真及其他机器人来源。摘要报告未见任务 57.5% 成功；57.5% 仍说明大量失败，且新来源适配并非完全无需配对。

#### 【触觉仿真】ViTacLab: Physically Consistent Visuo-Tactile Simulation, Benchmarking, and Representation Learning for Robotic Manipulation

**来源：** [arXiv:2611.32476v1](https://arxiv.org/abs/2611.32476v1)  
**首次提交：** 2026-11-24 20:06:34 北京时间  
**关键词：** 触觉仿真  
**值得关注程度：** 83.5/100（两评 84、83）  
**核心贡献：** ViTacLab 将 PhysX 接触输出组织为稀疏接触力、局部密集力阵列和触觉图像，配套多本体基准与策略。摘要报告法向／切向力 RMSE 从 2.31/1.85N 到 0.42/0.53N；2,482.9 FPS 是 256 并行环境触觉管线吞吐，不能当单机器人控制频率。

#### 【动作表示诊断】What Does a Skill Vocabulary Cost? A Closed-Loop Decomposition over Demonstrated Motions

**来源：** [arXiv:2611.32858v1](https://arxiv.org/abs/2611.32858v1)  
**首次提交：** 2026-11-24 23:58:53 北京时间  
**关键词：** 动作表示诊断  
**值得关注程度：** 83.25/100（两评 83.5、83）  
**核心贡献：** MPQ 把示范动作词表放在已训练策略之后，量化再做有界修正，用组件替换归因词表、选择和执行差距。摘要报告 LIBERO-90 下选择本身最多损失约 2 点，放置／修正可解释更大差距；结论依赖同一执行接口，离线重构误差不能替代闭环诊断。

#### 【代理模拟 / 因果检查】Simulator-as-Proxy World Model for Robot Manipulation

**来源：** [arXiv:2611.32786v1](https://arxiv.org/abs/2611.32786v1)  
**首次提交：** 2026-11-24 23:14:07 北京时间  
**关键词：** 代理模拟 / 因果检查  
**值得关注程度：** 83.25/100（两评 83.5、83）  
**核心贡献：** SimPWM 从首帧构建显式机器人与物体点代理，规则模拟驱动视频渲染。冻结物体状态的干预显示不同视频骨干是否真正服从代理：刚体提升率 MiniMax-H3 42→10%，LTX-2.3 57→49%。看起来正确的机器人运动不能证明物体动力学可控。

#### 【VLA 视觉落地】Seeing Is Not Reaching: Instruction Shortcuts Override Visual Grounding in Vision-Language-Action Models

**来源：** [arXiv:2611.32206v1](https://arxiv.org/abs/2611.32206v1)  
**首次提交：** 2026-11-24 16:52:00 北京时间  
**关键词：** VLA 视觉落地  
**值得关注程度：** 82.75/100（两评 83.5、82）  
**核心贡献：** Seeing Is Not Reaching 区分场景捷径与指令直达动作的捷径，提出不训练的 Pathway-Separated Guidance。摘要报告 LIBERO-PRO 位置扰动下到达率 22.0→52.6%，任务成功 16.6→40.8%；注意力跟着目标不等于动作使用了目标位置，结果也不是全扰动鲁棒性证明。

#### 【物理评测】RoboProbe: Benchmarking Physical Plausibility of Robot World Models

**来源：** [arXiv:2611.32152v1](https://arxiv.org/abs/2611.32152v1)  
**首次提交：** 2026-11-24 16:06:52 北京时间  
**关键词：** 物理评测  
**值得关注程度：** 81.75/100（两评 82、81.5）  
**核心贡献：** RoboProbe 针对接触、物体持续性、实体性及机器人／物体变形组织五类证据指标，结合跟踪、几何和定向 VLM 推理。RP-Bench 含 761 个人标生成视频与 130 个真实示范；摘要报告 AUROC 均高于 0.85，尚不意味着在线安全验证器。

#### 【几何先验 / 跨本体】Supply Geometry, Learn Execution: Screw Attention for Zero-Shot Policy Transfer in Robot Manipulation

**来源：** [arXiv:2611.32797v1](https://arxiv.org/abs/2611.32797v1)  
**首次提交：** 2026-11-24 23:21:57 北京时间  
**关键词：** 几何先验 / 跨本体  
**值得关注程度：** 81.25/100（两评 82、80.5）  
**核心贡献：** Screw Attention Policy 显式输入物体位姿、相对 SE(3) 变换和关节螺旋轴，只学习执行，策略约 3 万参数。摘要报告 LIBERO 96%、五种未见机械臂 80.2%、真机 21/24；强几何输入及其估计成本不应被隐藏在小参数量之后。

#### 【灵巧操作 / 想象强化学习】DexWAC: A Unified World-Actor-Critic Model for Dexterous Robot Manipulation

**来源：** [arXiv:2611.32654v1](https://arxiv.org/abs/2611.32654v1)  
**首次提交：** 2026-11-24 22:09:49 北京时间  
**关键词：** 灵巧操作 / 想象强化学习  
**值得关注程度：** 81.25/100（两评 82、80.5）  
**核心贡献：** DexWAC 在同一模型中预训练动作、端点世界转移及自举价值，适配真实回放后做想象 PPO 或 critic 引导 best-of-N。摘要报告两项真机平均 75%，π0.5 为 45%；仅两任务，想象改进仍依赖模型和价值校准。

#### 【人形全身 / 可微训练】DiffGR00T: Execution-Aware Differentiable Training for Humanoid Whole-Body Vision-Language-Action Models

**来源：** [arXiv:2611.32665v1](https://arxiv.org/abs/2611.32665v1)  
**首次提交：** 2026-11-24 22:15:38 北京时间  
**关键词：** 人形全身 / 可微训练  
**值得关注程度：** 80.5/100（两评 81、80）  
**核心贡献：** DiffGR00T 将 GR00T N1.7 动作头、冻结 SONIC 全身控制器与学习到的可微动力学串联，让执行损失反传到高层。摘要报告四项 HumanoidArena 仿真任务 59.2→71.7%；不是直接通过真实物理引擎求导，也未给出该结果的真机验证。

### 🛠 工程与开源

- 本期三篇精读的方法和部署细节均以论文为证据，未确认新增可下载权重；LeanWAM 的 JAX／PyTorch 计时不是我们实际部署复现的结果。
- [Genesis v1.5.0](https://github.com/Genesis-Embodied-AI/genesis-world/releases/tag/v1.5.0) 于北京时间 23 日 10:15:29 发布，已在 23 日日报介绍，本期去重；MuJoCo 4.0.1、Isaac Lab v3.0.0 和 LeRobot v0.7.0 也不能伪装成 24 日发布。
- GitHub 新建仓库检索发现 WeaveVLA、WorldLeague 等线索，但本期未完成对应技术报告、作者身份与首次技术公开时间的交叉确认，不把仓库创建时间等同于完整研究或权重发布时间。融资、支付推广和泛语音模型仓库已排除。HF 接口未成功，开源覆盖有缺口。

### 💬 社区信号

本次 HN 机器人关键词结果中，若干显眼帖子换算北京时间已是 25 日，另有产品、融资或纯观点内容；没有将这些写成 24 日的技术热度。未验证到足够独立技术讨论支撑“社区集中关注”的判断。以上是本次检索状态，并非断言其他社区当天没有讨论。

### 🔎 补充窗口筛选记录

| 事件 | 已核实的北京时间 | 处理 |
| --- | --- | --- |
| MotionPort | 11 月 23 日 04:47:53 | 已在 23 日主栏和精读完成，按同一事件去重 |
| Genesis v1.5.0 | 11 月 23 日 10:15:29 | 已在 23 日工程栏收录，不重复算新版本 |
| VVLA 仓库创建 | 11 月 23 日 23:55:30 | 已在 23 日介绍，仓库创建也不代表 README 全部实验首次公开时间 |

### 📊 今日技术趋势

今天两项 WAM 工作把在线“生成未来视频”改为训练期的信息通路：G0.7 保留长真实历史并直接解码动作，LeanWAM 进一步把大型教师蒸馏出部署。CriticJEPA 则提醒，省下来的计算如何用于候选生成和验证，比无限优化预测分数更关键；它的反例也表明更多梯度并不稳定改善执行。接下来值得比较的是一致数据与精度下的端到端控制时延、训练成本和闭环失效，而非只排一张跨硬件毫秒榜。

### 检索与精读状态

直接获取的 recent 列表含 cs.RO 587、cs.AI 1,481、cs.LG 1,266、cs.CV 1,403 项（各分类有交叉重复），覆盖 25、24、23 日公告及此前公告；公告日不等于提交日。官方 API 的 22–24 日窗口返回 1,459 条／总数 1,459 条，其中主窗口 711 条；技术关键词与 cs.RO 召回的主窗口 180 项均已打开 abs 页核实 v1 时间、作者、标题、摘要，候选不自动等同于 PASS 或收录。主栏与雷达精选 12 个事件逐项双评分，T1 门槛 62；其余候选保留为后续核查线索，不声称已全部全文评审。

已检查 GEAR、DeepMind、Skild、1X、Figure、RAI、TRI、Stanford、Berkeley、CMU、MIT、上海 AI 实验室等公开入口，以及 CoRL、RSS、ICRA、IROS 和仿真器发布接口。入口可访问不代表已穷尽站内每个新页面；PI 429、HF 超时及代码 404 均按访问失败登记。没有仅凭标题、机构名或 Star 宣称重大成果。

三篇精读均完成全文抽取覆盖核对、代表图视觉审查、Grounding Lint、八项 Final Note Lint、内容及可读性审查、正式保存与 SHA-256 复核；每篇 1 图 materialized、0 placeholder。详情见[精读索引](paper-reading/news/2026-11-24/README.md)。所有结果为原文证据整理，未声称运行过论文代码或完成独立复现。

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
