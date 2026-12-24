# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-12-23** ｜ [日报原文](news/2026-12-23.md) · [精读索引](paper-reading/news/2026-12-23/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-12-23.md 自动镜像，请勿手工编辑 -->

## 2026-12-23 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师。主窗口：12 月 23 日 00:00–23:59；补充窗口：12 月 21–22 日，均为北京时间。**来源检查不完整**，缺口见文末；不将访问失败解释为当天没有资讯。

本期重点是接触和动作生成的结构约束：KIT 用同一接触记录连接视频重建、重定向和策略学习，AT-RoPE 则把动作前缀按执行顺序接进联合去噪。两篇均完成全文精读和代表图视觉审查。下文论文推荐均属于 **12 月 23 日首次 arXiv 上载**；这不保证所有渠道都在当天首次公开，AT-RoPE 的较早会议版本时间尚未核清。实验数字为作者报告，未独立复现。

### 🔥 今日必读

#### 【运动与全身控制】KIT：送到终点之外，检查机器人是否真的按示范抓住物体

**来源：** [arXiv:2612.37691v1](https://arxiv.org/abs/2612.37691)（T1；Stanford University / Rovo Labs）  
**类型：** Paper  
**发布时间：** 2026-12-23 02:41:48（北京时间）  
**评分：** 95 / 91，平均 **93/100**  
**关键词：** Contact Preservation · Humanoid Loco-Manipulation · Differentiable World Model

**一句话：** 用物体坐标下的接触部位、保持区间和位姿贯穿生成视频重建、机器人参考和可微策略训练，并将物体送达与示范抓持保真分开评价。

![Fig. 2 KIT 从视频到接触保持策略](paper-reading/news/2026-12-23/kit/images/page_003_fig_fig_2_review.png)
*原文 Fig. 2：接触记录贯穿重建、重定向、布局变化及策略梯度；已对照完整源页与最终裁图审查。*

**技术要点：**

- 输入包含场景图像、指令和实测物体尺寸；接触记录校正人体拟合，再修正 G1 与 Dex3 的手部参考。行李箱接触区间手工指定，不能写成完全自动、无标注流程。
- 冻结 SONIC 跟踪器之上学习有界残差，世界模型预测机器人、多个物体和接触负载，通过 32 步想象回报求策略梯度。负载和手部落点共同奖励，避免用指尖碰到物体代替真正抓持。
- 同一学习器、奖励下，KIT 与 OmniRetarget 参考在行李箱上都送达 98.1%，但同时满足抓持条件的成功率为 92.5% 对 17.2%。三任务 KIT 严格成功率为 88.1%、92.5%、83.8%。平板车去掉接触监督仍送达 96.2%，严格成功却为零。

**为什么值得关注：** 把接触语义从数据端保留到评价端，比只追求终点成功更能暴露学习捷径。每策略约 38.5M 仿真转移、平均 2.7 GPU 小时；真机为六技能演示，使用 OptiTrack，没有重复试验成功率，不能把仿真百分比当真机可靠性。

**资源：** [Paper](https://arxiv.org/abs/2612.37691) · [项目页](https://hojjunekim.github.io/kit)（HTTP 200） · [完整精读](paper-reading/news/2026-12-23/kit/kit.md)。本次未找到可交叉确认的独立代码与权重发布入口，不把页面可访问等同开源完成。

### 📄 论文雷达

所有时间均为北京时间 12 月 23 日的 v1 实际提交。除 AT-RoPE 外，仅核对一手摘要、版本时间和可用资源，不声称全文精读；没有精读 bundle 的论文不嵌图。

#### 【模仿学习与策略】AT-RoPE：动作顺序进入特征传输，而不只进入位置编号

**来源：** [arXiv:2612.37738v1](https://arxiv.org/abs/2612.37738)  
**实际提交：** 02:58:10  
**关键词：** Ordered Composition · VLA / WAM  
**核心贡献：** 当前噪声动作产生正交特征算子，按执行顺序组成前缀，每轮去噪重新计算；WAM 再加局部 Q/K 调制。四 backbone 的平均表现改善，但 π0.5 的 LIBERO-Pro 物体扰动从 96% 降到 87%，不是所有偏移都获益。

![Fig. 2 AT-RoPE 有序动作传输](paper-reading/news/2026-12-23/oat/images/page_003_fig_figure_2_review.png)
*原文 Fig. 2，保留完整方法面板和结果概览，已通过视觉审查。*

[完整精读](paper-reading/news/2026-12-23/oat/oat.md)：原生动作仍联合修正；额外参数虽少，实测查询延迟仍增加。真机每法每任务 20 次，不能据此断言普适鲁棒性。

**值得关注程度：** 89 / 86，平均 **87.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37738)

#### 【世界模型】Roll-JEPA：未来预测与动作监督共同压缩表征

**来源：** [arXiv:2612.37438v1](https://arxiv.org/abs/2612.37438)  
**实际提交：** 00:38:50  
**关键词：** Compact Policy · Predictive Representation  
**核心贡献：** 未来预测压低不可预测外观变化，动作监督保留控制所需信息并抗塌缩，短动作块推进潜在预测。推理约 20M 参数，LIBERO 报告 96.7%；特征有效秩降低与任务表现提升不等于任意压缩都不丢控制信息。

**值得关注程度：** 86 / 85，平均 **85.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37438)

#### 【世界模型】EgoUniVerse：把视频、相机与身体运动一起建模

**来源：** [arXiv:2612.37754v1](https://arxiv.org/abs/2612.37754)  
**实际提交：** 02:59:59  
**关键词：** Egocentric Video · Camera / Body Motion  
**核心贡献：** 把相机和全身姿态编码为类视频二维图，与预训练视频变换器耦合；支持从首帧生成、从视频恢复和给定运动合成。评测在 NymeriaPlus、Ego-Exo4D，提供联合运动建模证据，尚不能推成机器人闭环技能迁移。

**值得关注程度：** 85 / 84，平均 **84.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37754)

#### 【世界模型】RAP：模型误差分辨率决定何时停止规划

**来源：** [arXiv:2612.37619v1](https://arxiv.org/abs/2612.37619)  
**实际提交：** 02:09:15  
**关键词：** Early Stopping · Model Error  
**核心贡献：** 当一轮预计收益小于估计的代价分辨率时停止搜索，避免反复利用持续的乐观误差。跨 12 个闭环预算测试平均少用 29% 世界模型评估、成功率相近；分辨率仍需执行误差与其他编码器上的标定，非完全无需数据。

**值得关注程度：** 85 / 82，平均 **83.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37619)

#### 【数据与Benchmark】RUA-Arena：把模型与执行框架的泛化分开看

**来源：** [arXiv:2612.37516v1](https://arxiv.org/abs/2612.37516)  
**实际提交：** 01:18:34  
**关键词：** Harness Evaluation · Practice-Freeze-Transfer  
**核心贡献：** 比较七种执行框架、三种基础模型、四类机器人和八场景，包含 4,410 评测回合。练习后冻结再迁移，分开场景、对象、规则、指令和本体变化；最佳 68.9% 依赖强基础模型，不能认为框架收益与模型能力无关。

**值得关注程度：** 85 / 82，平均 **83.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37516)

#### 【模型部署】PipeKV：先用历史缓存启动动作，再渐进换入当前观测

**来源：** [arXiv:2612.37657v1](https://arxiv.org/abs/2612.37657)  
**实际提交：** 02:25:03  
**关键词：** KV Refresh · Pipelined Inference  
**核心贡献：** 重叠观测编码与多步动作生成，并用成对时序观测、分阶段混合 KV 训练减轻分布偏移。π0.5 / Fast-WAM 的两套基准推理时间分别降低 27.9% / 26.6%；端到端闭环响应还取决于观测新鲜度与实际部署管线。

**值得关注程度：** 82 / 79，平均 **80.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37657)

#### 【操作与抓取】PER：让一只手为另一只手主动观察

**来源：** [arXiv:2612.37531v1](https://arxiv.org/abs/2612.37531)  
**实际提交：** 01:24:20  
**关键词：** Bimanual Roles · Active Perception  
**核心贡献：** 感知专家逐动作步预测双臂角色和相对视点，动作专家据此联合生成轨迹。空闲臂的腕部相机跟随操作端提供近景，也允许双臂同时操作；真机与仿真报告收益，是否适合接触受限场景需进一步核对。

**值得关注程度：** 82 / 79，平均 **80.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37531)

#### 【VLA与代理】Talk2Switch / SHINE：从已改变的物理状态继续接收新意图

**来源：** [arXiv:2612.37610v1](https://arxiv.org/abs/2612.37610)  
**实际提交：** 02:05:51  
**关键词：** Spoken Interaction · Non-reset Switching  
**核心贡献：** 构造无需重置的目标切换与语音交互评测，用共享时间化场景记忆组织措辞、规划、验证和恢复。分别评价新目标与执行约束、任务管理和语音响应；不能将两类指标的增量相加当成总任务成功。

**值得关注程度：** 80 / 79，平均 **79.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37610)

#### 【运动与全身控制】Body-of-Thought：编码代理到底依赖怎样的身体抽象

**来源：** [arXiv:2612.37604v1](https://arxiv.org/abs/2612.37604)  
**实际提交：** 02:00:12  
**关键词：** Whole-body Reasoning · Test-time Refinement  
**核心贡献：** BoTBench 覆盖 20 类全身任务，在固定预算下改变工具、控制抽象与仿真源码访问。BoTSys 用真实执行反馈反复修正仿真与程序；结果提示强低层控制器能支撑组合技能，但接触和物理泛化仍是难点。

**值得关注程度：** 80 / 79，平均 **79.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37604)

#### 【世界模型】Decouple to Plan, Recouple to Control：观察路径与可执行动作分工

**来源：** [arXiv:2612.37544v1](https://arxiv.org/abs/2612.37544)  
**实际提交：** 01:32:13  
**关键词：** Action-free Planning · Frozen World Model  
**核心贡献：** 无动作训练的扩散规划器提出多条观测路径，冻结世界模型用 MPC 转成动作；路径分歧调节跟踪重点，局部可控方向调节前视距离。评测含四仿真任务与 Isaac Lab 中的 DROID 三维操作，不把后者误写成新增真机闭环实验。

**值得关注程度：** 80 / 79，平均 **79.5/100**  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.37544)

### 🛠 工程与开源

**PlotJuggler 4.2.3（补充窗口，12 月 21 日 16:00:07）**：[官方 release](https://github.com/PlotJuggler/PlotJuggler/releases/tag/4.2.3) 增加流图像与点云共用内存预算，更新 hold join 对新样本与过期样本的处理，并修复暂停回放等问题。适合多模态机器人遥测与在线诊断；本次没有本机安装或性能实测。按 engineering_tech 权重双评 71 / 70，平均 **70.5/100**。HN 的 23 日讨论是发现线索，不能把它当版本首发日期。

[AsyncRUA](https://github.com/SuhZhang/AsyncRUA) 的 README 给出预测下一命令、执行时并行验证的流程、快速开始和 20,030 对试验表；它与窗口内的 [arXiv:2612.35234v1](https://arxiv.org/abs/2612.35234) 合并为同一事件，不重复制造一条新论文。本期只核对公开说明，没有运行代码，也未确认代码首次公开恰为 23 日。

新仓库也需降噪：[Harmonic-Reasoning](https://github.com/houlong-xiong/Harmonic-Reasoning) 明确声明是受 2025 年概念启发的独立实现，不是 Generalist 或 Physical Intelligence 官方代码，本次缺少已核实复现证据，低于 T2 门槛。[LitchiCore](https://github.com/Litchi-AI/LitchiCore) 的三个核心模块仍标 Coming soon，不描述为模拟器已完整开放。[LLScenes](https://github.com/lllab-org/llscenes) 提供可编辑场景，但 README 明示物理质量、碰撞和关节限制需另设，不能把视觉资产直接当物理可执行环境。

MuJoCo 4.2.0、Genesis v1.7.0、Isaac Lab v3.1.0、LeRobot v0.7.1 的最近官方 release 均不在本期三日新发布窗口；既报版本不重复当新事件。

### 💬 社区信号

HN 三日、story 限定检索出现 PlotJuggler 多模态数据可视化、家庭机器人实验室、施工与投资等讨论。只有 PlotJuggler 的版本事实已回溯官方 release；其余没有完成一手方法和日期验证，未以热度包装成研究突破。Reddit robotics 与 MachineLearning 请求均 403，其他研究者社区未完整覆盖，不计为当天无讨论。

### 🔎 补充窗口筛选记录

四份 arXiv 官方 recent 列表均获取成功，覆盖 21、22、23 日公告。列表召回保留全部 cs.RO，并按标题关键词扩展 cs.AI / cs.LG / cs.CV，先得 476 个唯一编号；逐条 abs 核对标题、作者、摘要和全部版本，失败 0。主窗口独立 submittedDate API 返回 96/96 条跨分类记录，结合摘要关键词再补出两条，最终核对池为 **478 条**：25 条主窗口、236 条补充窗口、217 条实际 v1 时间在窗口外。

窗口内 261 条中，209 条 PASS、52 条 BLOCK；209 条均有两轮五维评分。13 条低于 T1 的 62 分门槛，另两条既有正式发表、首次公开时间未核清而不推荐为新成果，剩余 194 条达到本轮候选条件。与上一期重叠的摘要和版本已重新核对，相同内容沿用已登记评估；论文、项目和代码按事件合并。正文优先选择主窗口的 11 篇，不把门槛以上候选全部堆入日报。

| 补充窗口条目 | 实际 v1 北京时间 | 处理 |
| --- | --- | --- |
| [arXiv:2612.37232v1](https://arxiv.org/abs/2612.37232) | 12 月 22 日 23:01:18 | StreamingRUA；延迟下保留未来可执行选择，技术相关，本期优先主窗口，未标为全文精读 |
| [arXiv:2612.36783v1](https://arxiv.org/abs/2612.36783) | 12 月 22 日 19:01:59 | WRP；未来表示监督与跨源预训练，保留候选，本期不重复扩展相近世界动作模型条目 |
| [arXiv:2612.35732v1](https://arxiv.org/abs/2612.35732) | 12 月 22 日 03:42:23 | 已有 IEEE Access 2026 正式记录，首次公开时间未核清，不以新上载宣称新成果 |
| [arXiv:2612.33888v1](https://arxiv.org/abs/2612.33888) | 12 月 21 日 10:55:06 | 已有 ISARC 2026 正式发表记录，同上，排除新成果推荐 |
| [arXiv:2612.35134v1](https://arxiv.org/abs/2612.35134) | 12 月 22 日 00:26:21 | 纯人体 IMU 标定且正式会议为 12 月 1–4 日，不把此次上载当首次公开 |

评分维度依次为技术份量、信息增量、证据、相关性、社区；研究论文权重 4/3/2/1/0，两轮分别登记后取平均。正文数字仍需依对应实验协议理解。BLOCK 主要为纯自动驾驶、无决策落点的重建/检测、纯医学或人体行为研究、软件/电路优化；不是因为标题缺少机器人就自动排除。新纳入的接触感知手术几何评测具有机器人接触测量落点，保留在候选池；通用点追踪没有给出独立控制收益，不仅凭 RoboTAP 名称入选。

### 📊 今日技术趋势

KIT 将接触关系贯穿数据到奖励，AT-RoPE 把候选动作顺序贯穿特征更新，二者都把以往主要靠网络隐式学习的约束显式化。RAP、PipeKV 和执行框架评测则提示，部署应同时比较模型误差、观测新鲜度和推理预算，不能只比较成功率或单次前向时间。

### 来源覆盖与精读状态

主窗口 API 完整取到 96 条，候选 abs 核验完成；三日合并 API 初次请求超时，补充窗口主要依官方列表及标题扩展，仍可能漏掉只在摘要出现关键词的跨分类工作。因此上述计数是已核对召回池，不是整个互联网或所有相关研究的穷尽证明。

机构与会议入口已实际请求；PI 返回 429，DeepMind 超时，其余多数入口可访问，但动态页面及国内机构、会议逐论文的日期级核查未全部完成。GitHub 四类时间搜索均成功，五个重点仓库 README 和四类官方 release 已跟进；搜索结果仍有大量未逐库验证条目。两个 Hugging Face 列表成功，模型卡和权重差异未全量审计。Reddit 403，X / Bluesky 等未完整核查。**来源检查不完整，不能据此描述为当天没有其他资讯。**

KIT（10 页）与雷达最高分 AT-RoPE（29 页）已获取完整 PDF 文本，核对方法、实验、重要附录、实现与边界；代表图均为各自 Fig. 2。身份验证、Grounding Lint、八项 Final Note Lint、最终质量与可读性审查及正式保存 SHA 校验通过，各 1 张物化图、0 占位；不声称所有附录视觉都逐张审过。其他雷达未标全文精读。

[当日精读索引](paper-reading/news/2026-12-23/README.md) · [历史归档](news/)。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
| 2026-12-23 | [日报](news/2026-12-23.md) | [2 篇](paper-reading/news/2026-12-23/README.md) |
| 2026-12-22 | [日报](news/2026-12-22.md) | [2 篇](paper-reading/news/2026-12-22/README.md) |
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

更早的 3 期见 [news/](news/)。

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
