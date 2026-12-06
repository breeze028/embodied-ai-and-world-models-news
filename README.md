# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-12-05** ｜ [日报原文](news/2026-12-05.md) · [精读索引](paper-reading/news/2026-12-05/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-12-05.md 自动镜像，请勿手工编辑 -->

## 2026-12-05 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师的研究与工程资讯。
>
> 主窗口：12 月 5 日 00:00—23:59，北京时间；补充窗口：12 月 3—4 日。**本期来源与全候选筛选不完整**：四个官方 recent 列表已读取，API 三日窗口返回 791 条、关键词/分类召回 218 条，218 条 abs 的标题、摘要及 v1 时间均抓取核验。主窗口单独 API 查询返回 0，列表最新公告为 12 月 4 日；这不能证明周末没有投稿。入选的八篇均实际提交于补充窗口，逐项标注。剩余候选未全部完成相关性裁决与双评分，不能将本期视为全量筛选结果。PI 限流、部分 HF/GitHub 超时及 Reddit 连接失败另有记录。

### 🔥 今日必读

以下为补充窗口选读，不冒充 12 月 5 日首发。

#### 1. 【VLA与基础模型】SageVLA-A2：把历史、推理与物理预测放进同一动作模型

**来源：** [arXiv:2612.06090v1](https://arxiv.org/abs/2612.06090)（cs.RO 等；Sage-PhysicalAI / InternRobotics 作者团队）  
**类型：** Paper  
**发布时间：** 2026-12-04 01:15:28，北京时间；补充窗口  
**评分：** 85.5/100（A=86，B=85；T1，research_paper）  
**关键词：** VLA · Visual History · World Modeling

**一句话：** 用统一自回归序列学习已完成子任务、当前场景、未来图像与离散动作，再由连续动作专家读取合法上下文。部署可跳过图像生成，也可选择不生成文字。

![方法总览](paper-reading/news/2026-12-05/sagevla-a2/images/page_003_fig_figure_2_review.png)

**技术要点：**

- 正动力学顺序先动作后未来，逆动力学顺序先未来后动作；两者混合训练。动作专家遮住教师强制的动作目标，避免训练时偷看标签。
- 约 210 万轨迹、1.8 万机器人小时与 300 万问答；4B 骨干配 825M 动作专家。RoboTwin 的 2B 无专家消融中，混合训练直接动作 Clean 为 84.12%，动作基线 76.44%。这不是完整 4B 系统的隔离消融。
- 实机三明治的**步骤完成比例**带文字为 70.0%、不带为 10.0%；倒水却由 82.2% 升至不带文字的 91.1%。5090 上动作块延迟分别为 764.5 / 128.6 ms。

**为什么值得关注：** 训练期未来监督与部署期快速动作可以分离。须注意“零样本”是预训练见过平台上的未见任务；未见配方跟随只有 5/15，且成功集中在一种简单配方，不能外推为任意长任务泛化。

**资源：** [arXiv:2612.06090v1](https://arxiv.org/abs/2612.06090) · [PDF](https://arxiv.org/pdf/2612.06090) · [项目页](https://sage-physicalai.github.io/sagevla-a2/) · [作者代码链接](https://github.com/Sage-PhysicalAI/SageVLA-A-series) · [作者权重链接](https://huggingface.co/collections/InternRobotics/sagevla-a2) · [全文精读](paper-reading/news/2026-12-05/sagevla-a2/sagevla-a2.md)。项目页可访问，代码及权重地址来自作者，但本次直接访问超时，未验证下载和运行。

#### 2. 【感知与多模态】SeeingTouch：让相机直接看到接触信号

**来源：** [arXiv:2612.06044v1](https://arxiv.org/abs/2612.06044)（cs.RO；Purdue、Texas A&M、University of Georgia 作者团队）  
**类型：** Paper  
**发布时间：** 2026-12-04 00:43:45，北京时间；补充窗口  
**评分：** 83.5/100（A=85，B=82；T1，research_paper）  
**关键词：** Tactile · Physical Interface · Imitation Learning

**一句话：** 将不同触觉传感器映射为夹爪上的固定 RGB LED 图案，让视觉策略直接读取接触；训练期再加入动作条件未来预测与触觉教师，部署不保留辅助网络。

![方法总览](paper-reading/news/2026-12-05/seeing-touch/images/page_003_fig_fig_2_review.png)

**技术要点：**

- 规范接触图缩放成 13×9 LED，物理显示随透视和遮挡进入相机，不需要数字投影所用的相机—触觉注册；目标传感器仍需固定的基线、尺度及方向适配。
- 六任务主比较每方法 120 回合；总研究 1400 真机回合包含主比较、迁移及控制实验。SeeingTouch-WAM 平均 68.3%（95% 区间 60.8—75.0），AnyTouch2 为 49.2%，部署参数为 14.9M / 102.6M。
- 两种未见传感器在 Gear/Peg 上平均 65.0%；物理显示相对数字叠图的 75% / 55% 对照为非配对、示教也不同，作者明确未隔离因果贡献。

**为什么值得关注：** 这提供了“统一硬件输入接口 + 训练期教师”的轻量触觉接入方案。单种子、小任务集及分项损失消融未通过多重比较显著性检验，应与较强的六任务总效果分开理解。

**资源：** [arXiv:2612.06044v1](https://arxiv.org/abs/2612.06044) · [PDF](https://arxiv.org/pdf/2612.06044) · [项目页](https://seeingtouch.github.io/) · [GitHub](https://github.com/ZhangZhiyuanZhang/SeeingTouch) · [数据](https://huggingface.co/datasets/ZhiyuanZhangZhiyuan/SeeingTouch) · [作者模型链接](https://huggingface.co/ZhiyuanZhangZhiyuan/SeeingTouch-Models) · [全文精读](paper-reading/news/2026-12-05/seeing-touch/seeing-touch.md)。代码仓库 API 可访问；模型端点超时，未验证权重下载或代码运行。

### 📄 论文雷达

#### 【世界模型】WDDQ：用高压缩潜码降低从头训练成本

**来源：** [arXiv:2612.06312v1](https://arxiv.org/abs/2612.06312)  
**发布时间：** 2026-12-04 02:59:23，北京时间；补充窗口  
**关键词：** Minecraft · Latent Compression · Masked Prediction  
**核心贡献：** 四帧压成一个潜帧，时序预测器先估计下一潜码，独立扩散器补不确定性；同块共享噪声重采样减少等待未来动作。两阶段合计低于 40 GH200 小时，FVD 63.4，640×360 端到端 8.81 FPS。回传扩散梯度的变体 FVD 更好、动作 F1 略差，主配置是取舍。  
**值得关注程度：** 81/100（A=81，B=81；T1，research_paper）

![方法总览](paper-reading/news/2026-12-05/wddq/images/page_005_fig_figure_2_review.png)

**Paper：** [arXiv:2612.06312v1](https://arxiv.org/abs/2612.06312) · [PDF](https://arxiv.org/pdf/2612.06312) · [项目页](https://plan-lab.github.io/projects/wddq/) · [作者代码链接](https://github.com/PLAN-Lab/WDDQ) · [作者权重链接](https://huggingface.co/PLAN-Lab/WDDQ) · [全文精读](paper-reading/news/2026-12-05/wddq/wddq.md)。代码/权重由项目页指向，未在本次下载运行。结果仅限 Minecraft，FVD 分片和 IDM 动作代理不能替代下游规划成功率。

#### 【模仿学习与策略】SuGA：把多任务干扰拆到噪声层级与网络模块

**来源：** [arXiv:2612.06289v1](https://arxiv.org/abs/2612.06289)  
**发布时间：** 2026-12-04 02:55:48，北京时间；补充窗口  
**关键词：** Gradient Alignment · Post-training  
**核心贡献：** 按动作去噪噪声级别及模块分析跨任务梯度，联动任务/噪声采样、模块梯度门控和任务路由 LoRA。摘要报告实机 π0.5 从 20% 到 55%，XR-1 从 55% 到 66.7%；尚未核对逐任务试验协议。  
**值得关注程度：** 78.5/100（A=79，B=78；T1，research_paper）  
**Paper：** [arXiv:2612.06289v1](https://arxiv.org/abs/2612.06289)

#### 【VLA与基础模型】S²Mem：让短暂历史线索继续影响动作

**来源：** [arXiv:2612.06133v1](https://arxiv.org/abs/2612.06133)  
**发布时间：** 2026-12-04 01:35:14，北京时间；补充窗口  
**关键词：** Memory · Counterfactual History  
**核心贡献：** 联合近期窗口、DCT 状态历史与关键帧银行，配合表示保留适配和遮蔽历史重建。摘要报告 RoboTwin-MeM 96.3%、RMBench 85.3%，反事实历史干预的目标切换准确率 92%；干预比仅看成功率更接近检验记忆使用，全文尚未精读。  
**值得关注程度：** 77.5/100（A=79，B=76；T1，research_paper）  
**Paper：** [arXiv:2612.06133v1](https://arxiv.org/abs/2612.06133)

#### 【模仿学习与策略】Exploration through Splicing：重组已有路径而非只增加采样

**来源：** [arXiv:2612.06076v1](https://arxiv.org/abs/2612.06076)  
**发布时间：** 2026-12-04 01:02:40，北京时间；补充窗口  
**关键词：** Training-free · Path Search  
**核心贡献：** 在姿态、速度和夹爪状态兼容处拼接多个样本，再用图搜索与平滑选择可执行路径。摘要报告 π0.5 RoboCasa 成功率提高 5.6 点（95% 区间 ±3.7）、成功回合缩短 31%；世界模型规划精英相近时收益最高仅 2.3 点，不能假定所有规划器都同幅受益。  
**值得关注程度：** 77.5/100（A=77，B=78；T1，research_paper）  
**Paper：** [arXiv:2612.06076v1](https://arxiv.org/abs/2612.06076)

#### 【数据与Benchmark】WET-OP Bench：操作完成不等于湿实验结果正确

**来源：** [arXiv:2612.05836v1](https://arxiv.org/abs/2612.05836)  
**发布时间：** 2026-12-03 22:47:05，北京时间；补充窗口  
**关键词：** Wet Lab · Dual-arm · Evaluation  
**核心贡献：** 20 项双臂仿真任务把液体转移、仪器读数和程序相关外观状态绑定到同一实验状态，用包含性、定量目标和反应结果判断成功。14 项有示教、6 项留出，强调阶段分数与视觉反馈消融；不能把仿真成绩当成真实实验室可靠性。  
**值得关注程度：** 76.5/100（A=77，B=76；T1，research_paper）  
**Paper：** [arXiv:2612.05836v1](https://arxiv.org/abs/2612.05836)

#### 【VLA与基础模型】WAIT：从内部信号预测策略失败

**来源：** [arXiv:2612.06308v1](https://arxiv.org/abs/2612.06308)  
**发布时间：** 2026-12-04 02:59:09，北京时间；补充窗口  
**关键词：** Failure Prediction · Introspection  
**核心贡献：** 以世界敏感性、注意力归因一致性、内部协调和时间一致性构造特征，再用回合结果训练时间模型。摘要在三类策略与两组 LIBERO 设置报告更早且更准的失败预警；尚需核对阈值、误报率及实机分布变化。  
**值得关注程度：** 72/100（A=73，B=71；T1，research_paper）  
**Paper：** [arXiv:2612.06308v1](https://arxiv.org/abs/2612.06308)

### 🛠 工程与开源

- **[Helpful, Honest, and Harmless Robots](https://alignment.anthropic.com/2026/hhh-robots/)**：官方研究博客页面仅署期 2026 年 12 月，**原始具体发布时间未能可靠确认**；12 月 5 日 HN 讨论使其进入本次线索池，不能认定为窗口内首发。五个模型、六类日常情境、每模型情境重复 100 次，将文字回答与高层工具控制的机器人仿真对照。研究提示文字安全表现不能替代具身执行评估；场景刻意诱发失败，频率不能外推真实部署发生率。建议的多层防护并非本次实验已验证的补救效果。类型 engineering_tech，T1；独立评分 A=75、B=73，平均 74（权重 3/1/2/3/1，维度 A=8/6/7/10/1，B=7/7/7/10/1）。
- **论文资源并入对应事件**：SageVLA-A2、SeeingTouch、WDDQ 的代码、数据或权重入口见上文，不重复当作三个新发布。网页可访问、仓库存在与成功下载/运行是不同状态。
- GitHub 当日创建检索返回 VLA 46、world-model 56、robotics 501 项（只取各查询按 stars 排序的前十项，不是全量审查）。[Pi-RUA](https://github.com/hku-sail/Pi-RUA) README 提供可交换运行时的统一评测 harness，是待核线索；当前 README 不能证明每个功能都在目标日期已存在，暂不另列为已确认新成果。

### 💬 社区信号

[HN 上的机器人对齐研究讨论](https://news.ycombinator.com/item?id=50772160) 已回溯官方博客，合并到同一事件；此次抓取仅 2 分、0 评论，不描述为研究社区集中关注。[Howsure 线索](https://news.ycombinator.com/item?id=50774701) 指向统计工具，README 已读取，但仅 1 分、0 评论，也未核对目标日期版本及方法有效性，不作为重大技术发布。Reddit 请求连接失败，其他平台未完成系统核查；社区热度不能据此判零。

### 🔎 补充窗口筛选记录

窗口归属使用 abs 中 v1 实际提交时间转北京时间，而非公告日期。八篇入选均在补充窗口，不是旧版本修订。下面列出已核查的代表性排除项；不是剩余候选的完整裁决表。

| 论文 | 实际提交时间（北京时间） | 处理 |
|---|---|---|
| [arXiv:2612.06316v1](https://arxiv.org/abs/2612.06316) | 2026-12-04 02:59:47 | BLOCK：自动驾驶压缩，未建立跨机器人方法验证，默认排除。 |
| [arXiv:2612.06274v1](https://arxiv.org/abs/2612.06274) | 2026-12-04 02:51:26 | BLOCK：人手与粘土重建数据集；摘要未呈现机器人决策或控制验证，本期不收录。 |
| [arXiv:2612.06157v1](https://arxiv.org/abs/2612.06157) | 2026-12-04 01:44:48 | BLOCK：临床规则验证，与物理具身机器人无关。 |
| [arXiv:2612.06105v1](https://arxiv.org/abs/2612.06105) | 2026-12-04 01:22:03 | BLOCK：纯三维资产生成，无具身策略或交互评测落点。 |
| [arXiv:2612.05359v1](https://arxiv.org/abs/2612.05359) | 2026-12-03 17:46:18 | BLOCK：金融营销策略，无物理具身落点。 |

#### 评分与覆盖边界

论文使用 significance / novelty / evidence / relevance / community 五维，权重 4/3/2/1/0，独立两轮分别计算后取平均；新稿无可证热度不因此压低研究分。评分是编辑判断，不是复现认证。除三篇精读外，雷达摘要明确以作者摘要声明为边界。

| 入选论文 | A | B | 平均 |
|---|---:|---:|---:|
| [arXiv:2612.06090v1](https://arxiv.org/abs/2612.06090) | 86 | 85 | 85.5 |
| [arXiv:2612.06044v1](https://arxiv.org/abs/2612.06044) | 85 | 82 | 83.5 |
| [arXiv:2612.06312v1](https://arxiv.org/abs/2612.06312) | 81 | 81 | 81 |
| [arXiv:2612.06289v1](https://arxiv.org/abs/2612.06289) | 79 | 78 | 78.5 |
| [arXiv:2612.06133v1](https://arxiv.org/abs/2612.06133) | 79 | 76 | 77.5 |
| [arXiv:2612.06076v1](https://arxiv.org/abs/2612.06076) | 77 | 78 | 77.5 |
| [arXiv:2612.05836v1](https://arxiv.org/abs/2612.05836) | 77 | 76 | 76.5 |
| [arXiv:2612.06308v1](https://arxiv.org/abs/2612.06308) | 73 | 71 | 72 |

官方 [cs.RO recent](https://arxiv.org/list/cs.RO/recent)、[cs.AI recent](https://arxiv.org/list/cs.AI/recent)、[cs.LG recent](https://arxiv.org/list/cs.LG/recent)、[cs.CV recent](https://arxiv.org/list/cs.CV/recent) 已直接访问与解析；各页本次分别含 840、1892、1743、1901 个条目，存在交叉重复，不能相加为独立论文数。API 三日查询未达 2000 上限；周末未公告内容仍可能未被检索到。机构、会议与仿真生态源已做访问检查，但尚未逐条完成所有页面的日期级更新核对。Physical Intelligence 返回 429，NVIDIA/LeRobot 的 HF 端点及部分作者仓库超时，Reddit TLS 失败。**访问成功不等于所有动态内容都已检查；候选检索和筛选仍不完整，不得据此宣称“当天没有资讯”。**

本期必读两篇及雷达最高分 WDDQ 共三篇，已完成全文、代表图视觉审查、grounding、全部八项 lint、最终质量与可读性审查、正式保存及 SHA-256 一致性校验；三图物化、零占位。其他雷达条目未精读，不虚配代表图。[精读索引](paper-reading/news/2026-12-05/README.md)。没有独立执行论文代码或模型训练。

### 📊 今日技术趋势

补充窗口中，未来预测出现了两种用途：SageVLA 用正逆生成顺序塑造可供快速动作读取的共享表示，SeeingTouch 将预测器留在训练期以增强接触特征。WDDQ 则把历史预测与逐帧扩散分开，降低重复去噪成本，但更高保真重建并不自动带来更容易学习的动力学。三条路线都需要区分训练监督、部署依赖和评测代理；本期覆盖有缺口，不能把这组选择视为全领域趋势统计。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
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
