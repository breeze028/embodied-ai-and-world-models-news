# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-23** ｜ [日报原文](news/2026-11-23.md) · [精读索引](paper-reading/news/2026-11-23/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-23.md 自动镜像，请勿手工编辑 -->

## 2026-11-23 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师的研究与工程资讯。
>
> 目标窗口：北京时间 11 月 23 日 00:00–23:59；补充窗口为 21–22 日。本期论文均按首次提交时间核实，不把公告日期当提交日期。**来源检查仍有缺口：** recent 列表停在 23 日公告，已用官方 submittedDate API 补查并取得目标窗口 72 条记录，筛出并核实 14 条技术候选；PI 返回 429、HF 部分接口超时，Into My Arms 项目页返回 404。以下是已核实成果，不代表已穷尽当日所有披露。

### 🔥 今日必读

#### 1. 【世界模型 / 规划】MotionPort：规划身体如何运动，而非只优化动作编码

**来源：** [arXiv:2611.29759v1](https://arxiv.org/abs/2611.29759v1)（马萨诸塞大学）  
**类型：** Paper  
**首次提交：** 2026-11-23 04:47:53 北京时间，主窗口  
**评分：** 88.5/100（独立两评 89、88）  
**关键词：** World Models · Motion Representation · Planning

**一句话：** 把身体短轨迹编码为几何对齐的低维运动码，让规划坐标的邻域具有物理含义，再共同连接动作解码与效果预测，减少优化利用世界模型误差的机会。

![What Should World Models Plan Over? Learning Geometry-Aligned Representations of Body Motion 方法总览](paper-reading/news/2026-11-23/motionport/images/page_003_fig_figure_2_review.png)

**技术要点：**

- 冻结视觉状态编码器，另训四维运动表示、流动作解码、多前缀动力学、提议先验与时间可达距离；双模型分歧限制不可靠候选，原生动作预测器在执行前重排首段。
- 三个骨干、七设置的 21 个匹配比较中，平均“曾到达目标”成功率 37.9%→87.8%。Cube 原生模型验证误差反而更小，但规划误差 5.69cm，完整方法为 1.07cm，说明留出 MSE 不能替代规划分布诊断。
- AntMaze-hard 的不加几何版本 63%，完整模型 58%，不是每个组件都单调改善。Ant-OGBench 曾成功 72%、最终成功 56%；五目标聚簇统计的误差条不能视为大量独立目标或训练种子稳定性。

**为什么值得关注：** 这项工作把“预测准确却控制失败”落到可执行搜索空间上，并区分运动几何、先验、目标打分与最后检查。现有结果全部在仿真，依赖离线身体状态与运动覆盖。

**资源：** [全文精读](paper-reading/news/2026-11-23/motionport/motionport.md) · [完整 PDF](https://arxiv.org/pdf/2611.29759v1)。本次未找到可确认的官方代码或权重仓库；GitHub 同名作品集未当作论文代码。

#### 2. 【VLA / 高效训练】SparQ4D：用 96 个稀疏查询教策略三维几何与未来运动

**来源：** [arXiv:2611.29682v1](https://arxiv.org/abs/2611.29682v1)（上海科技大学、COCOMatrix）  
**类型：** Paper  
**首次提交：** 2026-11-23 02:41:16 北京时间，主窗口  
**评分：** 87/100（88、86）  
**关键词：** VLA · Sparse 4D Supervision · Geometry

**一句话：** 用“当前哪个像素、未来哪个时刻、哪个坐标系”的统一查询监督 VLA 中间表示，训练后删除约 53.7M 参数的解码器，保持原策略推理接口。

![SparQ4D: Learning to Act through Sparse 4D Queries 方法总览](paper-reading/news/2026-11-23/sparq4d/images/page_004_fig_figure_2_review.png)

**技术要点：**

- 每帧 96 查询，深度、运动、多视图、手眼各 24；偏向深度边界采样，同时保留均匀覆盖。未来标签来自离线点跟踪，真机深度为 MoGe-3，仍需标定和标签处理。
- 七任务 RoboTwin 的 π0.5 Clean 77.57%→92.57%、Random 75%→90.14%；真机五任务各 25 次，成功率 60.8%→71.2%。全 50 任务是另一单次训练协议，不能直接套用七任务分数。
- LIBERO-Plus 总分仅 84.4%→85.0%；相机与布局扰动分别下降 4.6、7.8 个百分点。相同 π0.5 推理约 145ms，未增加明显额外成本；相对不同 WAM 的训练/推理加速还混有骨干规模差异。

**为什么值得关注：** 不必密集重建未来才能得到有效几何监督，统一查询接口可直接控制训练预算。当前证据更支持几何敏感任务的辅助训练收益，并未证明所有扰动下更强。

**资源：** [全文精读](paper-reading/news/2026-11-23/sparq4d/sparq4d.md) · [完整 PDF](https://arxiv.org/pdf/2611.29682v1)。本次未找到可确认的官方公开代码或权重。

#### 3. 【全身 RL / 搬运】Into My Arms：用交互边、运输门控与物体路径组织探索

**来源：** [arXiv:2611.29771v1](https://arxiv.org/abs/2611.29771v1)（爱丁堡大学、早稻田大学等）  
**类型：** Paper  
**首次提交：** 2026-11-23 05:03:09 北京时间，主窗口  
**评分：** 85/100（86、84）  
**关键词：** Humanoid · Whole-Body Manipulation · Reward Design

**一句话：** 将身体—物体的稀疏关系同时放入观测与奖励，并以持续接近门控运输收益、以对象路径提示绕开障碍，避免终点奖励鼓励抛掷和推物捷径。

![Into My Arms: Structured reinforcement learning for autonomous transport of objects and humans 方法总览](paper-reading/news/2026-11-23/into-my-arms/images/page_004_fig_fig_3_review.png)

**技术要点：**

- SIE 对齐观测与接近奖励，IGT 要求保持托举关系，HOP 提供人工粗物体路径。底层仍是 PPO 与 35 维位置增量，不依赖人类动作示范，但并非完全无手工任务结构。
- Isaac Lab 中闭环控制 30Hz、物理 120Hz；单 RTX 5090 的 Ball 约半小时、人体任务约一小时训练。仿真质量 11–33kg、身高 115–180cm 等实验支持不同随机化下的适应，不代表任意真人条件。
- **实体演示是仿真轨迹开环回放**，使用 155cm、15kg 医疗假人、精确复刻场景并松束腕膝，文中记录有失败；没有硬件闭环成功率统计，也未完成真人安全验证。

**为什么值得关注：** 真正可迁移的是把探索瓶颈拆成“如何接触、如何持续搬运、对象怎么绕障”，而非把模拟人形对象搬运等同现实照护部署。

**资源：** [全文精读](paper-reading/news/2026-11-23/into-my-arms/into-my-arms.md) · [PDF](https://arxiv.org/pdf/2611.29771v1) · [论文列出的项目页，本次 404](https://elle-miller.github.io/into_my_arms/)。未确认代码、日志及权重可下载。

### 📄 论文雷达

#### 【世界模型 / 安全规划】JEPA-Shield：把潜空间预测接到任务空间管束和备份控制

**来源：** [arXiv:2611.29609v1](https://arxiv.org/abs/2611.29609v1)  
**首次提交：** 2026-11-23 01:00:07 北京时间  
**关键词：** JEPA · Conformal Prediction · Shielded MPC  
**值得关注程度：** 83.5/100（85、82）

**核心贡献：** 冻结 Le-WM，以位姿预测和障碍解码恢复可检查的物理量，用共形误差管束及停止备份筛候选和最终均值。三个停车设置成功率 84.4%/82.3%/99.0%，288 次未观察违规；理论保证有严格假设。

![JEPA-Shield: Safe Diffusion Planning with Latent World Models via Conformal Shielding 方法总览](paper-reading/news/2026-11-23/jepa-shield/images/page_002_fig_fig_1_review.png)

保证限于最终查询可交换、几何保守、初始备份有效时，对不重规划计划在动作块边界的概率安全；不能外推整回合连续闭环或动态人群。[全文精读](paper-reading/news/2026-11-23/jepa-shield/jepa-shield.md) · [PDF](https://arxiv.org/pdf/2611.29609v1)。未确认官方代码。

#### 【多机器人 / 世界模型】CarlHOI：反事实想象为冻结的协同搬运策略选航点

**来源：** [arXiv:2611.29749v1](https://arxiv.org/abs/2611.29749v1)  
**首次提交：** 2026-11-23 04:23:39 北京时间  
**关键词：** Counterfactual World Model · Cooperative Transport  
**核心贡献：** 用模拟器反事实轨迹训练关系潜世界模型，评价进展、失败与接触风险，为冻结协同控制器调整航点。摘要报告四人形训练可迁移至二到十人形、不同对象与障碍组合；目前是仿真泛化证据，不是多实机验证。  
**值得关注程度：** 79.5/100（80、79）

#### 【接触建模】Grounded in Contact：用多模态技能效果避免平均出不存在的接触结果

**来源：** [arXiv:2611.29662v1](https://arxiv.org/abs/2611.29662v1)  
**首次提交：** 2026-11-23 02:05:22 北京时间  
**关键词：** Skill Effects · Multimodal Dynamics · Planning  
**核心贡献：** 给定局部点云与动作，比较混合密度、离散状态与流匹配的多模态对象位姿变化模型，保留滑动、倾倒、旋转等不同模式。摘要称流模型提升多步规划，真机 pick 概率模型约为确定模型两倍；精确协议需进一步全文核对。  
**值得关注程度：** 78.5/100（80、77）

#### 【灵巧抓取】Dr. Grasp-RL：逆时序课程与协调重置兼顾多样性和反馈控制

**来源：** [arXiv:2611.29610v1](https://arxiv.org/abs/2611.29610v1)  
**首次提交：** 2026-11-23 01:04:16 北京时间  
**关键词：** Dexterous Grasping · PPO · Curriculum  
**核心贡献：** 通过时间反向课程和协调重置，使简单 PPO MLP 既保留多种抓握模式又进行闭环修正。摘要报告约四百训练对象、超过两万未见对象评估；大规模对象数不能直接替代真实硬件和接触分布的泛化验证。  
**值得关注程度：** 78.5/100（80、77）

#### 【在线 RL】JKO-GRPO：在动作空间用 Wasserstein 邻近更新补充优势重加权

**来源：** [arXiv:2611.29646v1](https://arxiv.org/abs/2611.29646v1)  
**首次提交：** 2026-11-23 01:49:43 北京时间  
**关键词：** Flow VLA · Optimal Transport · Online RL  
**核心贡献：** 把同状态采样动作组视作经验分布，用软离散 c-transform 构建运输目标，将共享噪声回归与裁剪 Flow-GRPO 相结合；随机时刻分支扩展到连续控制。官方摘要未列完整量化收益，本期只跟踪机制，不编造成功率或成本改善。  
**值得关注程度：** 76.5/100（78、75）

#### 【人群导航】TASC：少冻结需要连同碰撞代价一起看

**来源：** [arXiv:2611.29637v1](https://arxiv.org/abs/2611.29637v1)  
**首次提交：** 2026-11-23 01:36:15 北京时间  
**关键词：** Navigation · Time-to-Collision · Non-Holonomic  
**核心贡献：** 为差速服务机器人把选择性人群注意力和接近速度碰撞时间加入连续 PPO。三万仿真回合超时低于 0.5%，但人群五到十人时碰撞从 4.5% 升至 17.4%；低时延硬件在环用虚拟行人，不代表真实人群零风险。  
**值得关注程度：** 71.5/100（73、70）

#### 【交互视频数据】HandiVid：手运动条件的二十万第一视角交互片段

**来源：** [arXiv:2611.29693v1](https://arxiv.org/abs/2611.29693v1)  
**首次提交：** 2026-11-23 02:55:46 北京时间  
**关键词：** Egocentric Data · Hand-Conditioned Video  
**核心贡献：** 汇合公开、网络及合成视频，经质量筛查、手检测和多阶段交互验证，提供手渲染、相机轨迹与交互描述。下游是手运动条件视频生成；尚不能据摘要把其视为机器人动作标签数据集或已证明的策略成功率提升。  
**值得关注程度：** 71/100（72、70）

### 🛠 工程与开源

#### Genesis v1.5.0：动态纹理、渲染互操作与状态派生量惰性刷新

**类型：** Engineering；77.5/100（79、76）。  
**官方发布时间：** 北京时间 2026-11-23 10:15:29，主窗口。

[官方 release](https://github.com/Genesis-Embodied-AI/genesis-world/releases/tag/v1.5.0) 增加运行时动态视觉纹理，适合屏幕内容变化与绘画场景；改进第三方渲染后端互操作层，并把 setter 后的派生状态刷新推迟到实际读取时，以降低仿真步之间修改状态的成本。它们分别影响感知输入、渲染接入和环境重置/干预开销，值得维护机器人仿真栈的工程师检查。

需留意 URDF 的未设置或零 effort 将解释为无上限，以及固定基座方向梯度、USD 角关节刚度/阻尼等修复。本次核对 release 技术说明，未安装运行，也未确认作者所称成本下降在具体任务上的幅度，不替官方补写性能倍数。

#### VVLA：拆分前缀与动作后缀的单 GPU 多客户端 VLA 推理

**类型：** Open Source；69/100（70、68）。  
**时间：** GitHub 新仓库创建为北京时间 2026-11-23 23:55:30；以下数字是本次读取 README 的作者自报，不以创建时间证明全部文档和实验当时已存在。

[作者仓库](https://github.com/X1Agu/VVLA) 将可变长度 VLM 前缀放到图外处理，再复用静态动作后缀 CUDA Graph；搭配按真实批宽打包、KV 缓存、独立策略工作进程和分 GPU 精度/显存配置。相比单请求优化，更值得关注的是异步客户端下批处理、图重建和截止时间之间的权衡。

README 报告 RTX PRO 6000 上 π0.5、32 客户端时本地 Prefix FP8 111.73 chunks/s、P95 286.6ms；BF16 为 92.27 chunks/s。111.73 是总吞吐量，不是单臂 111Hz；“20Hz 多臂”演示主要为 LIBERO/RoboTwin 仿真，不把它写成多台真实硬件验证。项目也给出批一的低时延数据，但硬件、精度及工作负载不同不能混比。本次未执行独立复现；源码 README 标注 Apache-2.0，基础模型及第三方部分仍应按各自条款。

### 💬 社区信号

本次 HN 检索到的 Embo 融资、武装机器狗与 RoboTrack 条目，时间换算后均已进入 24 日，其中前两项也不符合研究技术筛选；未计入 23 日新成果。GitHub 检索中的恶意游戏外挂、GTA 文件浏览器、普通列表和仅规划未实现项目均未作为技术质量信号。没有足够独立讨论证据时，不声称“社区热议”，也未用星数替代研究评分。

### 🔎 补充窗口筛选记录

**检索链路：** 先直接抓取 arXiv cs.RO/cs.AI/cs.LG/cs.CV recent 与 11 月列表；recent 顶部仍为 23 日公告，换参数复查未更新，不能把它当 23 日完整投稿清单。随后使用官方 API 查询 UTC 2026-11-22 16:00 至 2026-11-23 15:59（北京时间目标日），返回 totalResults=72、entries=72。机器人分类或技术关键词在标题/摘要中命中 14 条，逐个打开官方 abs 核对 v1 标题、作者、摘要和提交时间，10 PASS、4 BLOCK。

列表链路去重核实 1477 条记录，其中补充窗口 13 条，其余 1464 条在窗口外；主窗口候选由上述 API 补足。两条发现链路不能直接相加当成全部不同论文数，已按 arXiv 工作标识去重。主窗口与补充窗口合并后的 27 条相关候选中，19 PASS、8 BLOCK；所有 PASS 各自两次评分，研究论文权重为技术份量/新颖性/证据/相关性/社区=4/3/2/1/0，未证实热度不加社区分。Paper、Code、Project、Weights 归为同一事件。最终收录三篇必读与七篇雷达，四篇完成精读；未入选的 PASS 不等同无价值。

| 补充或排除条目 | 实际首次提交，北京时间 | 处理与原因 |
|---|---|---|
| [arXiv:2611.27963v1](https://arxiv.org/abs/2611.27963v1) | 2026-11-21 02:44:57 | 已在 22 日日报精读发布，事件去重，本期不重复作为新资讯。 |
| [arXiv:2611.27967v1](https://arxiv.org/abs/2611.27967v1) | 2026-11-21 02:48:12 | 补充窗口的灵巧手设计流程，评分76；本期优先主窗口更新，未重复占用篇幅。 |
| [arXiv:2611.27939v1](https://arxiv.org/abs/2611.27939v1) | 2026-11-21 02:12:49 | 补充窗口风险规划接口，评分76；未作为23日新投稿。 |
| [arXiv:2611.27782v1](https://arxiv.org/abs/2611.27782v1) | 2026-11-21 00:10:16 | 仍将量化验证列为未来工作，53.5分，未达T1门槛。 |
| [arXiv:2611.27953v1](https://arxiv.org/abs/2611.27953v1) | 2026-11-21 02:27:26 | 机器人感知集成概念验证，57.5分，未达T1门槛。 |
| [arXiv:2611.29715v1](https://arxiv.org/abs/2611.29715v1) | 2026-11-23 03:27:23 | 棋类模型的状态/规则探针，无本期物理具身落点。 |
| [arXiv:2611.29681v1](https://arxiv.org/abs/2611.29681v1) | 2026-11-23 02:39:40 | 通用图网络解释，虽关键词命中但无机器人决策证据。 |
| [arXiv:2611.27858v1](https://arxiv.org/abs/2611.27858v1) | 2026-11-21 01:06:53 | 海图问答，无具身执行方法验证。 |


**时间与代码去重：** Genesis v1.5.0 在 23 日发布，本期正式收录；22 日日报仅在排除记录说明其晚于当期目标，未将它作为22日成果。GenPA 仓库创建于 22 日 22:40:46，属于补充窗口，同名论文已在22日报雷达，未把新检索结果当成23日新模型。GitHub 的 UTC 日期检索还会包含北京时间24日仓库，已逐条换算并排除。

**覆盖与失败：** 检查了 NVIDIA GEAR/发布页、DeepMind、Skild、1X、Figure、RAI、TRI、Stanford REAL、BAIR、CMU、MIT、上海AI实验室、宇树、云深处、CoRL/RSS/ICRA/IROS，以及 MuJoCo、Genesis、Isaac Lab、LeRobot 的官方 release、GitHub 四组检索和 HN。HTTP 200 仅证明页面可取得，不保证动态页面每项已穷尽。PI 返回 429；HF NVIDIA/LeRobot 接口超时；Into My Arms 项目页404。未触发浏览器登录、交互凭据或权限升级。API已改善主窗口召回，但未声明公告时效和所有机构覆盖完整；失败不等同当天没有资讯。

### 📊 今日技术趋势

本期成果共同强调“表示能预测”与“行为可执行”之间的差距：MotionPort 改变可优化的运动坐标，JEPA-Shield 将预测误差接到物理约束，SparQ4D 用可删除的稀疏查询塑造策略表示。Into My Arms 则把相同问题放在全身接触探索中，通过观测与奖励结构排除抛掷等捷径。评估时必须继续区分仿真与实体、曾成功与最终成功，以及平均吞吐和单控制流时延。

### 📚 精读状态

三篇必读及雷达最高分 JEPA-Shield，合计四篇均为**笔记已完成**：全文可用，相关方法、实验和附录已核对；每篇一张方法总览图经过源页与300dpi裁剪视觉审查，0 placeholder；Grounding、八项笔记 lint、内容/可读性审查、仓库外正式保存和复制后 SHA 一致性校验均通过。没有将解析脚本成功或摘要阅读当作全文精读，也未声称训练或硬件复现。

详见 [精读索引](paper-reading/news/2026-11-23/README.md)。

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
