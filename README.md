# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-12-25** ｜ [日报原文](news/2026-12-25.md) · [精读索引](paper-reading/news/2026-12-25/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-12-25.md 自动镜像，请勿手工编辑 -->

## 2026-12-25 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师的研究与工程资讯。主窗口为北京时间 2026-12-25 00:00–23:59，补充窗口为 12 月 23–24 日。论文日期按 arXiv 官方 v1 提交时间换算，不把列表公告日或 v2 小修订当首发日期。
>
> 本期完成两篇全文精读、两张原论文图的完整源页与裁剪审查。arXiv API 本轮返回全量结果；机构、会议和社区覆盖仍有缺口，详见文末，不能据此断言相关来源没有新成果。

### 🔥 今日必读

#### 1. 【WAM / VLA】同设计动作专家比较：视频监督比“换成视频骨干”更关键

**来源：** [arXiv:2612.41454v1](https://arxiv.org/abs/2612.41454)（cs.RO / cs.AI / cs.CV；北京大学、南方科技大学、新加坡国立大学）  
**类型：** Paper  
**发布时间：** 2026-12-25 02:59（北京时间）  
**评分：** 93/100  
**关键词：** World Action Model · Flow Matching · Video Supervision · Robustness

**一句话：** Qwen3-VL 与 Wan 各接同设计、独立训练的 638M 动作专家，共用下游示范和训练安排。视频预测主要作为训练监督；标准 WAM 推理时直接出动作，消融显示去掉视频损失后，六组设置均落后于 Q-VLA M30。

![Q-VLA与W-WAM的条件路径及评测](paper-reading/news/2026-12-25/wam-vla/images/page_001_fig_figure_1_review.png)
*原文图 1：标准 WAM 仅训练时预测未来视频；汇总柱图不代表每个任务或扰动类别都领先。*

**技术要点：**

- 在 LIBERO、RoboTwin、RoboCasa 共 114 个标准任务上，W-WAM 为 62 胜、20 平、32 负；三基准成功率分别 97.30%、91.91%、60.25%，Q-VLA M30 为 96.25%、89.06%、57.25%。这里控制了专家设计和下游数据，未匹配预训练语料或总参数；Wan 另有冻结的约 5.7B 文本编码器。
- 恢复训练期视频监督增加 10.65–16.00 个百分点。让动作在推理时也读取生成未来的 Joint 再增 0.50–4.67 点，但在统一 RTX 5090 离线计时中，32 步动作块从 83.25 ms 增到 399.91 ms，约 4.8 倍。
- Plus 总分 71.05% 对 64.62%，语言改写优势很大，背景扰动却为 39.41% 对 79.37%。RoboCasa 最少人类数据下还输给 L30；四项真机总体 78/100 对 72/100，但堆块和插入两项落后。全文笔记保留这些反例、实际数据条数与预算口径。

**为什么值得关注：** 比较范式比单个总分更可复用：分离骨干、视频监督、未来条件和专家初始化，并拆开单任务、数据覆盖与推理成本。实现 WAM 时，应先验证训练目标的价值，再决定部署是否值得联合生成视频。

**资源：** [Paper](https://arxiv.org/abs/2612.41454) · [GitHub](https://github.com/iPPLab/WAM-vs-VLA) · [Hugging Face](https://huggingface.co/ipplab/WAM-vs-VLA) · [全文精读](paper-reading/news/2026-12-25/wam-vla/wam-vla.md)。代码与权重目录已核查可访问，未运行训练或复现实验。

### 📄 论文雷达

#### 【Robot-Use / 异构 RL】RUA-R1：几何工具与过滤后域配额一起扩展在线强化学习

**来源：** [arXiv:2612.41437v1](https://arxiv.org/abs/2612.41437)；2026-12-25 02:58  
**关键词：** RGB-D Grounding · Asynchronous RL · Action Chunking  
**核心贡献：** 从 Qwen3.8-27B 出发，以规范基座/TCP、深度反投影、动作块和反馈统一七个训练模拟器。DAGPO 联合优化测量与行动，用三策略校正处理异步滞后；调度按过滤后的有效组维持域配额，防止快环境淹没慢域。  
**值得关注程度：** 93/100

![RUA-R1统一工具、训练与调度](paper-reading/news/2026-12-25/rua-r1/images/page_004_fig_figure_3_review.png)
*原文图 3：几何工具、两阶段课程和异构缓冲调度共同构成系统。*

四个共享基准平均 80.0%，PRO 88.3%；严格未见 RoboUniverse 为 34.0%。最终七域也增加训练步数和课程，不能把全部增益归因于模拟器数量。真机重复统计为抽屉 8/10、套杯 10/10；约 3.1 倍端到端速度来自另一任务每模型三次对比，十二任务展示不等于十二项可靠性统计。  
**Paper / 资源：** [arXiv](https://arxiv.org/abs/2612.41437) · [项目](https://rua-r1.github.io/) · [GitHub](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) · [Hugging Face](https://huggingface.co/RLinf/RUA-R1) · [全文精读](paper-reading/news/2026-12-25/rua-r1/rua-r1.md)

#### 【Agentic Dexterity】ProDigi：把代理控制推进到高维灵巧手

**来源：** [arXiv:2612.41434v1](https://arxiv.org/abs/2612.41434)；2026-12-25 02:57（北京时间）  
**关键词：** Dexterous Manipulation · Agentic Policy  
**核心贡献：** 使用任务无关准备与代理策略控制高自由度 Proception 手，不以并行夹爪成绩直接宣称高维灵巧操作全面领先。摘要报告仿真及真机结果；不同本体、评分规程与代码准备预算需分开读。  
**值得关注程度：** 87/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41434)

#### 【World Model / Control】Motion World Models：联合预测未来像素运动与相对深度

**来源：** [arXiv:2612.41448v1](https://arxiv.org/abs/2612.41448)；2026-12-25 02:59（北京时间）  
**关键词：** Motion Prediction · Depth · Action Expert  
**核心贡献：** 将 RGB、稠密像素运动和相对深度纳入统一预测，再让动作专家读取视频内部特征产生控制。关注点是几何运动信息怎样进入策略，而非只提高生成视频观感。当前仅按官方摘要评估，未全文精读。  
**值得关注程度：** 84/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41448)

#### 【Closed-Loop Grounding】GroundedRUA：将执行可行性与进度反馈接入长时序代理

**来源：** [arXiv:2612.41331v1](https://arxiv.org/abs/2612.41331)；2026-12-25 01:53（北京时间）  
**关键词：** Physical Feedback · Long Horizon  
**核心贡献：** 在冻结模型外加入本地物理可行性检查、执行偏差与进度反馈，使工具使用围绕真实执行结果修正。BEHAVIOR 等长任务结果与小集合消融不应混成一个成功率；本条为摘要级摘要。  
**值得关注程度：** 84/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41331)

#### 【Humanoid / Contact】YanLing：以接触为中心连接语言、人类演示和全身技能

**来源：** [arXiv:2612.41243v1](https://arxiv.org/abs/2612.41243)；2026-12-25 00:47（北京时间）  
**关键词：** Human Demonstrations · Contact · Whole Body  
**核心贡献：** 面向动态表面和物体接触，将语言目标、人类演示与闭环控制结合。摘要报告 GRAB 物体交互及真机展示；自由基座、固定基座与具体接触任务的分母不同，暂不外推为通用全身成功率。  
**值得关注程度：** 84/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41243)

#### 【Benchmark】AWKN-Mark：全身操作的阶段级诊断与真实到仿真核验

**来源：** [arXiv:2612.41209v1](https://arxiv.org/abs/2612.41209)；2026-12-25 00:24（北京时间）  
**关键词：** Loco-Manipulation · Stage Evaluation · Real2Sim  
**核心贡献：** 以 EngineAI T800 Pro 的 18 项任务、62 个阶段组织遥操作与多方法评测。阶段评分用于识别整任务同分背后的能力差异，并检验真实到仿真的排序保真；不能把局部验证等同所有任务完全一致。  
**值得关注程度：** 84/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41209)

#### 【Context / Recovery】When Should RUA Forget?：清理历史也可能删除失败证据

**来源：** [arXiv:2612.41181v1](https://arxiv.org/abs/2612.41181)；2026-12-25 00:02（北京时间）  
**关键词：** Working Memory · Failure Recovery  
**核心贡献：** 用抓取成功保持与滑落的反事实配对，研究历史上下文对恢复的相反影响。清理历史可减少旧状态锚定，却也会让正常保持场景退化；应依据可验证事件触发，而非统一周期清空。  
**值得关注程度：** 84/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41181)

#### 【Spatial Benchmark】Seasoned Place：评测跨长期经历的物体状态理解

**来源：** [arXiv:2612.41439v1](https://arxiv.org/abs/2612.41439)；2026-12-25 02:58（北京时间）  
**关键词：** Persistent State · Event Memory  
**核心贡献：** 在两个房间采集 180 个按时间排列的会话与 362 个物体实例，以新增、移除等事件检验持续空间理解。它关注时间与事件关系怎样改变状态推断，区别于静态图像问答。  
**值得关注程度：** 81/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41439)

#### 【Interactive World Model】WorldShop：不重训模型的交互世界编辑

**来源：** [arXiv:2612.41455v1](https://arxiv.org/abs/2612.41455)；2026-12-25 02:59（北京时间）  
**关键词：** Training-Free Editing · Spatial Consistency  
**核心贡献：** 通过全景与重叠区域记忆执行局部或全局编辑，再同步相关潜变量，减少编辑与持续交互之间的断裂。摘要中的编辑表现是特定协议结果，不代表真实物理仿真或机器人闭环控制已解决。  
**值得关注程度：** 77.5/100  
**Paper：** [arXiv 摘要页](https://arxiv.org/abs/2612.41455)

除 RUA-R1 外，上述雷达条目未全文精读，不放未经审查的图，不将摘要表现写成独立复现。RUA-Forget 的论文所列代码地址本轮返回 404，未认定为已公开可用代码。

### 🛠 工程与开源

- **WAM-vs-VLA 配套实现与检查点**：[GitHub](https://github.com/iPPLab/WAM-vs-VLA) 的 README 提供 JAX/Flax NNX 实现、46 项训练配方及十个模拟策略的索引；[Hugging Face](https://huggingface.co/ipplab/WAM-vs-VLA) 已能看到检查点、归一化和数据配置目录。它与必读论文合为同一事件，不再作为另一项科研突破计数。资源访问成功不等于已复现或权重完整性审计。
- **RUA-R1 的训练分支与模型权重**：[GitHub](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) 分支树可访问，[Hugging Face](https://huggingface.co/RLinf/RUA-R1) 含模型卡、配置和 18 个 safetensors 分片。适合检查几何工具、域配额与压缩链训练实现；与雷达论文聚为一个事件，未实际下载全部大权重或部署机器人。
- 已查询 MuJoCo、Genesis、IsaacLab、LeRobot 的官方 release API；最近 release 日期分别早于本轮三日窗口，因此不将旧版本再包装成当日发布。GitHub 四组新仓检索只作线索：新建仓时间、星数和代码更新不等于论文或技术首发日期。

### 💬 社区信号

本轮按三日时间过滤查询 Hacker News，并检查 GitHub、Hugging Face 相关入口，尚未确认达到社区条目门槛的新增独立技术讨论，不用作者仓库星数代替独立讨论证据。Reddit 返回 403、部分仓库 README 返回 503，社区覆盖不完整；这不表示研究社区当天没有讨论。

### 🔎 补充窗口筛选记录

以下为向前回溯中保留观察的代表候选；“未列前排”不是“不达标”。它们的实际提交日为 12 月 24 日，不混入 25 日首发。已报道的 MimicNow、Belief 等事件只做去重复核。

| 论文 | 实际 v1 提交时间（北京时间） | 本期处理 |
|---|---|---|
| [arXiv:2612.40588v1](https://arxiv.org/abs/2612.40588) | 2026-12-24 16:42 | JASPER：端到端潜空间未来预测与表示塌缩处理，达标保留；本期前排集中主窗比较与闭环训练，不追加未经精读的必读。 |
| [arXiv:2612.40532v1](https://arxiv.org/abs/2612.40532) | 2026-12-24 15:56 | WEDex：真实双灵巧手统一评测，达标保留；不能把代理推理设置提高直接等同真机成功提高。 |
| [arXiv:2612.40092v1](https://arxiv.org/abs/2612.40092) | 2026-12-24 07:59 | Blink：人类第一视角数据的位姿标注加速，保留工程复核；并非 25 日新论文。 |
| [arXiv:2612.40013v1](https://arxiv.org/abs/2612.40013) | 2026-12-24 05:39 | Virtual Hand：测试时抓持规范化用于精密插入，保留候选；与重新训练策略的收益区分。 |
| [arXiv:2612.39884v1](https://arxiv.org/abs/2612.39884) | 2026-12-24 03:36 | SwiftRTC：既有 WAM 上的实时动作分块加速，保留候选；确定性数值等价和真实闭环成功属于不同证据。 |
| [arXiv:2612.39768v1](https://arxiv.org/abs/2612.39768) | 2026-12-24 02:59 | MimicNow：已在 24 日日报与精读发布，本期不重复列头条。 |
| [arXiv:2612.39765v1](https://arxiv.org/abs/2612.39765) | 2026-12-24 02:59 | Belief：已在 24 日日报与精读发布，本期不重复计数。 |

主窗另保留 Strongly Language-Centric Causal World Models、PPATO、单次关键点重定向及 Scene Graph 综述；本期按技术价值与事件覆盖取舍，未将所有达标项逐一展开。金融交易世界模型、纯驾驶/社交模拟，以及没有明显学习控制创新的末端机械结构稿件被相关性预筛排除。

### 📊 今日技术趋势

“预测未来”应拆成训练监督、推理期生成和可被策略利用的状态表示，三者的收益与延迟并不相同。机器人使用代理的进步也越来越依赖可验证几何、明确动作反馈，以及过滤后有效训练分布，而不只是增加推理长度。基准开始转向阶段、长期记忆与恢复条件，汇总成功率需要附带任务分母和协议边界。

### 来源覆盖与筛选说明

- **arXiv**：先读取 cs.RO / cs.AI / cs.LG / cs.CV 官方 recent，再以类别与机器人、世界模型、VLA 等关键词结合检索。三日 submittedDate API 返回 1,154/1,154 条；相关性召回 266 条，均进一步读取官方摘要页核对 v1 日期，主窗 18 条、补充窗 248 条。预筛 203 PASS、63 BLOCK；PASS 完成两次五维评分，按 research_paper 的 4/3/2/1/0 权重及 T1 平均 62 分门槛，195 条达标。131 条沿用前轮评分前，已重新确认官方摘要文本和 v1 时间一致。达标是候选资格，不等于全部进入日报或完成全文审读。
- **事件去重**：同论文的摘要、项目、代码和权重合并；对 23–24 日已发布日报交叉检查，避免用新仓或公告日制造重复首发。完整运行记录、逐项评分、来源响应和保存哈希保留在本轮临时目录。
- **机构与会议**：已访问 NVIDIA GEAR、DeepMind、Skild、1X、Figure、RAI、TRI、Stanford、Berkeley、CMU、MIT、上海 AI 实验室、Unitree 等入口，及 CoRL、RSS、ICRA、IROS、NeurIPS、ICLR 页面。Physical Intelligence 两次均 429，CVPR 开放论文入口 403；部分机构页面缺少可可靠解析的发布日期、动态或文章级追踪，未完成全部机构/会议的逐篇覆盖。入口 HTTP 200 不等于该来源当日成果已查全。
- **工程与社区**：已查四组 GitHub 日期检索、四个官方 release API、NVIDIA/LeRobot 模型列表及选定论文代码、模型文件清单；大权重未下载。Reddit 403、Harmonic-Reasoning README 503；其他候选的发布时点与独立讨论尚未全面核实。来源检查不完整，不能描述为“当天没有资讯”。

### 精读与归档

两篇精读均完成 PDF 身份确认、全文提取覆盖核对、核心方法与附录证据审读、300 dpi 图裁剪与完整源页视觉审查、grounding、八项笔记 lint、质量/可读性审查及正式保存 SHA 校验。共两张图，无占位图。其余论文条目标记为摘要级，未伪报精读。

入口：[当期精读索引](paper-reading/news/2026-12-25/README.md) · [日报原文](news/2026-12-25.md) · [历史日报](news/)

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
| 2026-12-25 | [日报](news/2026-12-25.md) | [2 篇](paper-reading/news/2026-12-25/README.md) |
| 2026-12-24 | [日报](news/2026-12-24.md) | [2 篇](paper-reading/news/2026-12-24/README.md) |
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

更早的 5 期见 [news/](news/)。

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
