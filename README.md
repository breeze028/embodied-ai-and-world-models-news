# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-22** ｜ [日报原文](news/2026-11-22.md) · [精读索引](paper-reading/news/2026-11-22/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-22.md 自动镜像，请勿手工编辑 -->

## 2026-11-22 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师的研究与工程资讯。
>
> **本期为周末补充窗口研究精选，主窗口检查不完整。** 目标窗口为北京时间 11 月 22 日 00:00–23:59；论文按实际首次提交时间归入 11 月 20–21 日补充窗口，不以 23 日公告时间冒充新投稿。官方已返回列表中未检出 22 日首次提交，周日稿件可能尚待公告；精确日期 API 超时，因此不能据此判定 22 日没有资讯。另收录 22 日新建、此前已披露模型的一个工程仓库。

### 🔥 今日必读

以下两篇均来自补充窗口，均已完成全文精读和代表图视觉审查。

#### 1. 【触觉 / VLA】TacInno：只学习视觉与动作尚未解释的接触变化

**来源：** [arXiv:2611.26405v1](https://arxiv.org/abs/2611.26405v1)（上海科技大学、中科院 IAII、北京大学等）  
**类型：** Paper  
**首次提交：** 2026-11-20 00:53:19 北京时间，补充窗口  
**评分：** 88.5/100（独立两评 89、88）  
**关键词：** Tactile · VLA · Contact Dynamics

**一句话：** 用视觉和执行动作作条件，把未来触觉中额外的信息压成 16-bit 创新码，再以码预测辅助训练当前触觉表示；部署时移除标签生成器和辅助头。

![TacInno: Teaching Vision-Language-Action Models the Contact Dynamics Beyond Vision and Action 方法总览](paper-reading/news/2026-11-22/tacinno/images/page_005_fig_figure_3_review.png)

**技术要点：**

- 条件 tokenizer 读取四个时刻的触觉，四个 16 类码本重构未来变化。策略只看过去三帧触觉，动作不能读取码查询，辅助梯度需通过共同表示起作用；创新码是有限容量代理，非精确因果分解。
- 六项 UniVTAC 仿真任务平均成功率 87.5%，比 SimpleTouch 高 10.7 个百分点；四项 FR3 真机任务 70.5%，比 SimpleTouch 高 9 个百分点。真机每任务 50 次测试，完整策略去码损失后均值 47.5%，低于无触觉模型的 51.5%。
- 仿真策略每任务用 50 条示范，tokenizer 用 90 条；不能说整套方法总数据预算与基线完全相同。统一执行时域后的 91.3% 是另一组评估，不能与主表基线拼接比较。

**为什么值得关注：** 把触觉接上模型不等于模型在使用触觉。这项工作同时检查闭环成功率、触觉关闭测试和表示探针，提供了可迁移的辅助监督设计。触觉关闭会改变输入分布，仍不能单独证明接触推理正确。

**资源：** [项目页](https://tacinno.github.io) · [官方 GitHub](https://github.com/LisavilaLee/TacInno) · [Hugging Face，官方仓库提供的权重入口](https://huggingface.co/Lisavila/TacInno-VLA) · [全文精读](paper-reading/news/2026-11-22/tacinno/tacinno.md)。代码 README 含 tokenizer、码导出、训练与 UniVTAC 评测流程；本次未安装运行，未确认权重下载。

#### 2. 【人形 / 人体数据】Awaken-HI：原始人体动作和重定向动作训练同一个专家

**来源：** [arXiv:2611.26420v1](https://arxiv.org/abs/2611.26420v1)（EngineAI）  
**类型：** Paper  
**首次提交：** 2026-11-20 01:03:03 北京时间，补充窗口  
**评分：** 85.5/100（独立两评 86、85）  
**关键词：** Humanoid · Egocentric Data · Whole-Body Control

**一句话：** 以约 50,000 小时同步全身人体示范同时监督原始运动、腕部位姿和重定向 T800 动作，再以约 150 小时真机遥操作后训练，降低只学重定向姿态带来的失真。

![Awaken-HI: Scaling Humanoid Intelligence with Whole-Body Human Experience 方法总览](paper-reading/news/2026-11-22/awaken-hi/images/page_006_fig_figure_4_review.png)

**技术要点：**

- Qwen3-VL 配合共享 DiT 动作专家；三个独立流匹配分支共同更新专家，辅以当前/未来深度和子任务监督。部署只保留机器人动作分支，输出 40 维目标并滚动交给低层控制器。
- 同一八任务多任务策略，80 次真机测试中成功 75 次，均值 93.75%；π0.5 为 57.5%、GR00T N1.7 为 58.75%。工业四段链和家务三段链无中途复位，成功率分别 90%、80%，各十次。
- 5k→50k 人体数据的三家务规模实验均值 56.7%→90%；独立训练配置下的辅助监督消融为 13.3%→53.3%。两组配置不同，不能拼成同一曲线。新物体按纸巾/药瓶分别完成 50%/30%，未见范围仅限机器人后训练。

**为什么值得关注：** 这里的人体监督保留了走动、姿态变化与手部操作的协调，而不只扩充视频量。值得复用的是对齐前后目标共享专家；现有实验仍限单个平台、小样本任务和给定后训练数据。

**资源：** [项目页](https://engineai-robotics.github.io/Awaken-HI) · [官方 GitHub](https://github.com/engineai-robotics/Awaken-HI) · [Awaken-Human 数据入口](https://huggingface.co/datasets/EngineAI-Embodied/Awaken-Human) · [全文精读](paper-reading/news/2026-11-22/awaken-hi/awaken-hi.md)。官方 README 将数据标为已发布，推理代码、权重、仿真平台仍列在 TODO；本次未验证 HF 数据规模与下载，不将展示仓库写成完整可运行策略。

### 📄 论文雷达

以下均为 20–21 日补充窗口首次提交；除 NoPeWorld 外为官方摘要核对，未标为完成全文精读。

#### 【世界模型 / 物理一致性】NoPeWorld：在去噪前筛选不穿墙的动作

**来源：** [arXiv:2611.27963v1](https://arxiv.org/abs/2611.27963v1)  
**首次提交：** 2026-11-21 02:44:57 北京时间  
**关键词：** Interactive World Models · Collision · DiT  
**值得关注程度：** 84/100（85、83）

**核心贡献：** 冻结视频 DiT，以不足 2M 参数的头从中间状态评估 34 个候选运动，再选尽量保持原意的安全命令。六模型碰撞模式的平均违规率 74%→16%；WorldPlay2 的意图得分却下降，不能理解为无代价安全保证。

![Non-penetrating World Models 方法总览](paper-reading/news/2026-11-22/nopeworld/images/page_003_fig_figure_2_review.png)

预测模式利用上一块 commit 缓存，碰撞模式仅在改动作后重跑第零步。LingBot 路线原耗时 53.7 秒，前者加 0.7 秒、后者加 9.9 秒；这不是实时机器人控制证明。各骨干分别训练头，开放动态测试首图含合成数据，VLM 判据有误差。 [项目页](https://nopeworld.github.io) · [GitHub](https://github.com/yuhangdai427/NoPeWorld) · [权重入口](https://huggingface.co/PeterDAI/NoPeWorld) · [数据入口](https://huggingface.co/datasets/PeterDAI/NoPeBench) · [全文精读](paper-reading/news/2026-11-22/nopeworld/nopeworld.md)；HF 本次连接超时。

#### 【高效策略】GenPA：将图像生成骨干用于单次前向机器人动作

**来源：** [arXiv:2611.27446v1](https://arxiv.org/abs/2611.27446v1)  
**首次提交：** 2026-11-20 18:41:53 北京时间  
**关键词：** VLA · Image Generators · Latency  
**核心贡献：** 给图像生成骨干接约 19M 参数回归适配器，以当前深度辅助训练，直接输出动作，无推理去噪。摘要报告 LIBERO 99.1%、Plus 83.79%，编译 H100 推理 20.9ms；需核对编译、硬件与任务协议后比较部署收益。  
**值得关注程度：** 81/100（82、80）

#### 【手术机器人 / 预训练】FlowScope：从临床立体视频学习三维运动

**来源：** [arXiv:2611.26865v1](https://arxiv.org/abs/2611.26865v1)  
**首次提交：** 2026-11-20 06:31:27 北京时间  
**关键词：** Scene Flow · Surgical Robotics · ACT  
**核心贡献：** 用 1149 台手术的 135 万片段预训练 ACT 主干预测度量场景流，部署丢弃预测头。真机各 50 次，取针成功 54%→90%，针重抓完整任务仅 2%→14%；不能用首次交接 4%→52% 代替完整任务。  
**值得关注程度：** 81/100（82、80）

#### 【人体数据】HumanCOIN：分层记录视觉、肌电和脑电意图

**来源：** [arXiv:2611.26434v1](https://arxiv.org/abs/2611.26434v1)  
**首次提交：** 2026-11-20 01:09:25 北京时间  
**关键词：** Egocentric Data · Intent · EMG/EEG  
**核心贡献：** 12,500 小时覆盖 38 场景，分为 10k 小时 L1、2k 小时 L2、500 小时 L3。高层增加 EMG、EEG 与直接测量信号，低层含相机推断的凝视代理；不可将全部时长称为直接 EEG 或眼动记录。  
**值得关注程度：** 80.5/100（82、79）

#### 【动力学评测】RoboDyna：把物理能力和家务任务分开诊断

**来源：** [arXiv:2611.26969v1](https://arxiv.org/abs/2611.26969v1)  
**首次提交：** 2026-11-20 09:44:10 北京时间  
**关键词：** Benchmark · Dynamics · Latency  
**核心贡献：** 通过 20 个概念任务与 10 个家务任务、3500 条示范，结合配对同步/异步执行分析策略的动力学短板。摘要报告各模型成功率均低于 20%；时延改变部分单次结果，但均值变化较小，不宜把所有失败归因通信。  
**值得关注程度：** 80.5/100（82、79）

#### 【度量人体数据】RoboCap-10k：关注自我中心数据的几何标定

**来源：** [arXiv:2611.26916v1](https://arxiv.org/abs/2611.26916v1)  
**首次提交：** 2026-11-20 08:04:54 北京时间  
**关键词：** Data · Calibration · Robot Learning  
**核心贡献：** 收集 11 国真实劳动中的 10k 小时、18 类活动与 2000 任务，以约 250g 头戴多传感器系统提供同步与标定。其价值在度量数据质量；摘要尚未给出相应机器人下游闭环收益，不能仅凭小时数认定策略提升。  
**值得关注程度：** 79.5/100（80、79）

#### 【人形控制】S-BFM：从稀疏时空目标调用全身行为

**来源：** [arXiv:2611.27552v1](https://arxiv.org/abs/2611.27552v1)  
**首次提交：** 2026-11-20 20:47:59 北京时间  
**关键词：** Humanoid · Behavioral Foundation Model  
**核心贡献：** 先以闭环教师提取稀疏目标条件的行为，再蒸馏与生成式微调，连接姿态、时间和空间落点。摘要报告仿真目标成功率 43.5%→74.6%、位置误差 1.67→0.26m；实机展示不等同同协议大规模定量验证。  
**值得关注程度：** 79.5/100（80、79）

#### 【潜空间规划】Skill-JEPA：让世界模型使用规划器能搜索的技能

**来源：** [arXiv:2611.26825v1](https://arxiv.org/abs/2611.26825v1)  
**首次提交：** 2026-11-20 05:21:13 北京时间  
**关键词：** World Models · Skills · Planning  
**核心贡献：** 用状态条件动作序列 VAE 形成带高斯先验的技能空间，让 JEPA 预测技能效果，规划搜索与训练表示对齐。摘要报告 80 步目标平均成功率 42%→62%；需区分技能表示、规划预算及模型本身各自贡献。  
**值得关注程度：** 76/100（77、75）

### 🛠 工程与开源

#### Bagel-Robotics-1：新公开仓库中的数据选择、结构剪枝和恢复训练

**类型：** Open Source；独立两评 74、72，均值 73/100。  
**时间：** GitHub API 创建时间换算为北京时间 2026-11-22 05:45:41。README 同时声明 11 月 19 日参考实现、11 月 20 日榜单快照；仓库创建不等于模型在 22 日首次公开。

[官方 GitHub](https://github.com/bageldotcom/Bagel-Robotics-1) 的 DEAP 方案组合示范窗口选择、可学习结构掩码和剪枝后恢复，保持动作专家冻结，通过动作损失训练视频专家。README 与方法文档报告视频专家从约 16.39B 压至 12.47B 参数，减少 23.95%；不能据此宣称整套策略显存或时延也下降 23.95%。策略预测 32 动作、执行 16，再以三相机和状态重新规划。

工程价值是公开了窗口划分、物理权重切片、恢复状态与 RoboDojo 接口，而不只给一个演示视频。仓库自报 11 月 20 日 RoboDojo-Sim 综合部分得分 38.65、成功率 31.91%，本次未独立复核榜单或运行模型；Open 项成功率仅 3.33%。[推理文档](https://github.com/bageldotcom/Bagel-Robotics-1/blob/main/docs/EVALUATION.md) 的参考环境为 96GB RTX PRO 6000，资产约 45.7GB，不能当作轻量端侧模型。

[权重入口](https://huggingface.co/bageldotcom/Bagel-Robotics-1) 由仓库提供，本次未验证下载；权重使用为受限研究许可，营利机构内部研究与商业用途需另行协议，不能笼统称无限制开源。上述论文的代码链接已与论文事件合并，不再重复计分。

### 💬 社区信号

本次 Hacker News 机器人关键词返回结果中，补充窗口出现 [Training Reasoning Models in Simulation to Natively Use Real Robots](https://mit-han-lab.github.io/pear-blog/) 讨论线索；它只用于后续追踪，尚未据此确认论文首次公开时间、独立复现或社区热度，因此未列为新增研究事件。其他命中多为政策、产品或无技术细节话题，不收录。GitHub 星数未作为技术质量的替代证据；本期没有确认可称为“集中讨论”的社区信号。

### 🔎 补充窗口筛选记录

**范围与流程：** 直接读取 arXiv 的 cs.RO / cs.AI / cs.LG / cs.CV recent 与月列表，交叉去重后核对 abs 原始提交历史。返回的 1496 条已核实记录中，补充窗口为 126 条、目标日为 0 条，其余 1370 条在窗口外。126 条逐条摘要预筛：98 PASS、28 BLOCK；PASS 按研究论文权重 4/3/2/1/0 分别两次评分取均值。未证实热度统一不加社区分，研究论文该项权重为零。Paper、Project、Code、Weights 合并为同一事件；选择两个必读和八个雷达，其他通过预筛者因篇幅与主题覆盖取舍，不代表全部低于阈值。

**公告与覆盖：** cs.RO recent 返回最近公告为 23 日 89 条、20 日 92 条、19 日 104 条、18 日 89 条、17 日 134 条；公告日与提交日分开。cs.RO 月列表返回 1308 条；AI/LG/CV 月列表各取前 2000 条，不宣称全月穷尽。22 日精确 submittedDate API 请求超时，没有获得可用结果；周末待公告的主窗口覆盖仍不完整。

| 条目 | 实际时间，北京时间 | 处理与原因 |
|---|---|---|
| [Genesis v1.5.0](https://github.com/Genesis-Embodied-AI/Genesis/releases/tag/v1.5.0) | 2026-11-23 10:15:29 | 晚于目标日，排除，不能回填成 22 日发布。 |
| [Genesis v1.4.7](https://github.com/Genesis-Embodied-AI/Genesis/releases/tag/v1.4.7) | 2026-11-18 01:18:16 | 早于 20–22 日窗口，不作为新更新。 |
| [MuJoCo 4.0.1](https://github.com/google-deepmind/mujoco/releases/tag/4.0.1) | 2026-11-11 23:47:30 | 窗口外旧版本。 |
| [Isaac Lab v3.0.0](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0) | 2026-10-20 10:05:51 | 窗口外，不把检索到旧 release 写成新发布。 |
| [LeRobot v0.7.0](https://github.com/huggingface/lerobot/releases/tag/v0.7.0) | 2026-11-06 01:13:20 | 窗口外。 |
| [arXiv:2611.26842v1](https://arxiv.org/abs/2611.26842v1) | 2026-11-20 05:53:41 | 纯 3D 开放词汇检测，未建立机器人决策落点。 |
| [arXiv:2611.27817v1](https://arxiv.org/abs/2611.27817v1) | 2026-11-21 00:43:43 | 声呐惯性 SLAM，无学习或决策新方法。 |
| [arXiv:2611.26419v1](https://arxiv.org/abs/2611.26419v1) | 2026-11-20 01:02:29 | 复合材料 FE 代理，虽名含 World Model，非本任务决策世界模型。 |
| [arXiv:2611.27782v1](https://arxiv.org/abs/2611.27782v1) | 2026-11-21 00:10:16 | 通过相关性筛选，但量化验证仍列未来工作，证据不足，不进入精选。 |


**其他一手源检查与失败：** 已请求 NVIDIA GEAR 及 publications、DeepMind、1X、Figure、RAI、TRI、Stanford REAL、BAIR、CMU、MIT、上海 AI 实验室、宇树、云深处及 CoRL/RSS/ICRA/IROS 页面，并检查四个仿真/开源 release 源与 GitHub 新仓库。返回 HTTP 200 只证明页面可取得，不证明每站动态条目均已穷尽。Physical Intelligence 返回 429；Skild、CoRL 虽返回 200，但传输超时，按不完整处理；HF NVIDIA/LeRobot 及 NoPeWorld 权重/数据 API 连接超时。未绕过登录或请求人工授权；这些失败不能被表述为当天没有新成果。

### 📊 今日技术趋势

本期补充窗口的两条主线是：用人体原始运动或临床三维场景流增加可迁移监督，以及让触觉、世界模型中已存在的信息真正影响动作。TacInno 用受限辅助目标塑造触觉表示，NoPeWorld 则显式修改候选动作；两者都说明预测准确或表征可读出，还不足以保证执行正确。数据规模、总标注预算、闭环成功率与推理开销需分别核对。

### 📚 精读状态

本期两篇必读与雷达最高分 NoPeWorld 共三篇均为**笔记已完成**：全文、相关附录、数学索引与抽取覆盖已核对；每篇一张方法总览图通过源页与 300dpi 裁剪审查，0 placeholder；Grounding、八项 Final Note Lint、内容与可读性审查、正式保存及 SHA 一致性检查通过。上述验证不等于模型复现或实机验证。

详见 [精读索引](paper-reading/news/2026-11-22/README.md)。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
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
