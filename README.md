# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-19** ｜ [日报原文](news/2026-11-19.md) · [精读索引](paper-reading/news/2026-11-19/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-19.md 自动镜像，请勿手工编辑 -->

## 2026-11-19 Embodied AI & World Models Daily

> 面向具身智能 / Robotics 研究员与工程师的研究与工程资讯。
> 主窗口：北京时间 2026-11-19 00:00–23:59；补充窗口：11 月 17–18 日。以首次提交或官方发布的实际时间归属，不以 arXiv 公告日代替。
> **来源检查不完整：** 官方 recent 已覆盖至 20 日公告，本期取得 113 项实际属于 19 日的相关候选；Physical Intelligence 返回 429，Hugging Face 机构模型接口超时，Phoenix 作者代码入口连接中断。已核实论文内容可阅读，但不能据此保证所有机构、权重与社区动态穷尽。

### 🔥 今日必读

#### 1. 【World-Action Model · 表征学习】Phoenix：让世界动作模型保留场景结构

**来源：** [arXiv:2611.24938v1](https://arxiv.org/abs/2611.24938v1)（cs.RO；中科院自动化所、Anyverse Dynamics 等）  
**类型：** Paper  
**发布时间：** 2026-11-19 02:59:04（北京时间，首次提交）  
**评分：** 90/100（91、89 两次评分均值）  
**关键词：** Scene Structure · Dual-Teacher Distillation · Causal Compression

**一句话：** 用几何与时序语义双教师训练场景编码器，再以 CS-VAE 将结构特征压为可生成潜变量，与外观潜变量和动作共同去噪，改善操作泛化。

![Phoenix 双教师、因果压缩与联合动作预测](paper-reading/news/2026-11-19/phoenix/images/page_003_fig_figure_2_review.png)

**技术要点：**

- VGGT-Ω 和 V-JEPA 2.1-L 向 DINOv3 图像主干蒸馏；部署只保留 EMA 主干。CS-VAE 保持空间 patch 网格，将九帧因果压成三帧，48 通道结构与 48 通道外观拼接。
- 视频/动作专家采用非对称注意力，当前视觉不看未来，视觉不看动作，动作可看两者；十步 Euler 联合预测未来潜变量与 32 步动作。80 维统一控制接口仍需本体映射和专门后训练。
- 无 WAM 预训练消融中，Phoenix 特征固定 PCA 压缩为 84.4%，换 CS-VAE 达 88.2%；完整预训练后 LIBERO-Plus 为 94.8%，RoboTwin C2R 为 72.4%。后者比表中最强对照高 0.5 个百分点，并非所有任务压倒性领先。
- **边界：** 真实 RoboDojo 18 任务、180 次试验平均成功率 30.0%，对比 OpenWAM-α 为 24.4%；Piper 单平台反而落后。约 39306 小时是表征数据池，仅机器人子集用于 WAM；224 GPU、一 epoch 的规模实验同时改变数据与更新数。

**为什么值得关注：** 它把“什么表征”和“怎样压缩”拆开验证，适合研究操作相关信息如何进入生成模型。不要把各基准适配后的高分写成冻结模型零样本跨本体能力，或把视频质量改善直接等同闭环可靠。

**资源：** [论文](https://arxiv.org/abs/2611.24938v1) · [项目页](https://openphoenix-team.github.io/Phoenix-pages/) · [作者链接的 Phoenix-MWA](https://github.com/Anyverse-Dynamics/Phoenix-MWA)（本次连接失败，未验证可运行性） · [全文精读](paper-reading/news/2026-11-19/phoenix/phoenix.md)。模型与预训练数据的开放声明来自作者，未验证下载。

#### 2. 【Humanoid · 动力学适应】ECHO：从交互历史推断物理条件，再修正冻结动作先验

**来源：** [arXiv:2611.25778v1](https://arxiv.org/abs/2611.25778v1)（cs.RO；浙江大学、中国电信 TeleAI 等）  
**类型：** Paper  
**发布时间：** 2026-11-19 17:11:24（北京时间，首次提交；PDF 内部日期为 20 日）  
**评分：** 88.5/100（89、88）  
**关键词：** Whole-Body Control · In-Context Adaptation · Residual Policy

**一句话：** 先用混合退火采样训练广泛动作能力，再以多步动力学预测与跨动作物理邻域对齐学习上下文，用冻结编码器引导残差控制，无需部署时更新参数。

![ECHO 动作先验、动力学上下文与残差适应](paper-reading/news/2026-11-19/echo/images/page_004_fig_figure_2_review.png)

**技术要点：**

- MIAS 在失败回退、均匀与困难片段采样间平衡；CRA 使用已完成的状态转移，默认最多 350 步约七秒历史，输出 64 维动力学上下文。
- 同一物理会话内跨参考动作保留长期块，换会话清历史。物理参数和特权状态仅训练监督，部署从本体交互推断；最终命令为冻结先验加上下文残差。
- 重随机化条件下 ECHO-H 成功率 89.22%，RMA 学生 87.00%、特权教师 88.27%。去掉预测器后，摩擦线性读出 R² 从 0.9208 降到 −0.0132，即聚类可分不等于物理可辨识。
- **边界：** 10 kg 四肢负载属于能力演示；定量真机为每腿 2 kg、四动作各十次，主要比较跟踪误差。会话内假设物理参数固定，突然变化与记忆过时未充分验证；仍限 G1 参考动作执行和遥操作。

**为什么值得关注：** 与仅堆历史输入相比，这项工作区分环境辨识、物理属性读出和闭环控制，提供较清晰的消融。三次动作噪声评估不是三次独立训练，不能把窄误差条当作完整训练稳定性证明。

**资源：** [论文](https://arxiv.org/abs/2611.25778v1) · [项目页](https://mwondering.github.io/echo-bfm/) · [项目页链接的代码](https://github.com/mwondering/echo-bfm)（未本地执行） · [全文精读](paper-reading/news/2026-11-19/echo/echo.md)。未独立验证权重可下载性。

#### 3. 【世界模型 · 动作敏感性】AFFECT：匹配动作扰动带来的视觉响应

**来源：** [arXiv:2611.25980v1](https://arxiv.org/abs/2611.25980v1)（cs.RO；KAIST / RLWRLD）  
**类型：** Paper  
**发布时间：** 2026-11-19 20:03:05（北京时间，首次提交）  
**评分：** 87.5/100（89、86）  
**关键词：** Action Effect · Perturbation Play · World Model Evaluation

**一句话：** 给自由交互策略加入已知时间相关噪声，用中心化扰动与固定视频特征的乘积统计，监督生成未来是否以正确方向和强度响应动作变化，不要求同状态配对反事实。

![AFFECT 扰动交互与动作影响匹配](paper-reading/news/2026-11-19/affect/images/page_004_fig_figure_2_review.png)

**技术要点：**

- 辅助目标是有限特征 MMD；按独立 episode 去对角估计，避免直接平方 batch 均值额外惩罚生成方差。使用新噪声可微两步生成，每八次训练更新追加一次，部署结构不变。
- 两骨干、三平台的真实/想象策略成功率相关性均改善，DROID DreamDojo 从 0.468 到 0.790；相关性不等于单回合判定准确率或概率校准。
- 固定五个策略检查点候选与成功估计器，UR5e 规划成功由 60.0% 到 68.3%，增加 **8.3 个百分点**。ALOHA-2 三子任务平均由 72.2% 到 80.6%，不是完整任务链成功率。
- **负结果与假设：** ALOHA-2 的 DreamDojo FVD 从 183 到 188，略变差；有限特征可能漏掉物体变化，跨上下文误差可抵消。play 策略观测比世界模型丰富，理论目标兼容的条件独立假设仅近似成立。

**为什么值得关注：** 它要求模型对动作变化负责，而非只生成可信画面。更可迁移的是已知干预采集和正确统计估计；这仍不构成完整因果动力学识别或任意动作分布保证。

**资源：** [论文与 PDF](https://arxiv.org/abs/2611.25980v1) · [全文精读](paper-reading/news/2026-11-19/affect/affect.md)。未找到可确认的独立作者项目、公开代码或权重入口，不猜测地址。

### 📄 论文雷达

所有时间为 2026-11-19 北京时间。WEVO 已完成全文精读；其他雷达以官方摘要核实，未冒充全文审查或独立复现。

#### 【人形世界模型RL】WEVO：仿真初始化，视频环境后训练

**来源：** [arXiv:2611.25251v1](https://arxiv.org/abs/2611.25251v1) · 06:36:08  
**关键词：** Whole-Body VLA · Video World Model · RL  
**核心贡献：** LEGS 提供合成示范与 11 小时 play，真实成功/失败 rollout 对齐 DreamDojo；VLA、SONIC–MuJoCo 和视频模型闭环生成新策略经验，密集进度奖励用于更新动作侧。

![WEVO 模拟、真实对齐与视频RL](paper-reading/news/2026-11-19/wevo/images/page_004_fig_fig_3_review.png)

**值得关注程度：** 86/100（86、86）。三任务每项二十次，平均 BC 23.3%→视频 RL 75.0%；Real RL 48.3% 使用固定二十条真实数据，并非持续在线探索。二十条为保留的十成功十失败，总尝试可更多；优化每任务八 H100 约十二小时，单训练 run。  
**资源：** [论文](https://arxiv.org/abs/2611.25251v1) · [项目页](https://qianzhong-chen.github.io/wevo.github.io/) · [全文精读](paper-reading/news/2026-11-19/wevo/wevo.md)。未确认可运行官方代码或权重。

#### 【潜在世界模型】Z-sight：直接生成VLM自己的未来视觉标记

**来源：** [arXiv:2611.24940v1](https://arxiv.org/abs/2611.24940v1) · 02:59:38  
**关键词：** Latent Foresight · VLA · MoT  
**核心贡献：** 在 VLM 原生视觉标记空间联合去噪未来与连续动作，避免像素重建或外部目标编码器。摘要报告 SIMPLE 81.9%、G1 六任务 73.3%、110 ms/片段；时延硬件、预训练与对照协议尚待全文核查。  
**值得关注程度：** 85.5/100（86、85） · [Paper](https://arxiv.org/abs/2611.24940v1)

#### 【多机器人】MAWAM：联合预测团队动作及各机器人未来视图

**来源：** [arXiv:2611.25105v1](https://arxiv.org/abs/2611.25105v1) · 03:39:30  
**关键词：** Multi-Agent · World-Action Model · Coordination  
**核心贡献：** 单机器人骨干通过跨智能体注意力联合去噪各臂动作与未来视图，保留独立控制接口。摘要称三项真机任务均值 67.8%，同示范 MA-VLA 低 18.9 个百分点；四臂 relay 去注意力由 95% 降到 39%。  
**值得关注程度：** 84.5/100（85、84） · [Paper](https://arxiv.org/abs/2611.25105v1)

#### 【评测审计】SimAudit：成功检查器也会产生假成功和静默失败

**来源：** [arXiv:2611.25179v1](https://arxiv.org/abs/2611.25179v1) · 05:02:31  
**关键词：** Benchmark Audit · Success Checker · Manipulation  
**核心贡献：** 从指令与检查器代码提出不一致案例，在模拟中重建，再做多视角视觉验证。摘要报告三基准 49 项任务中的 61 个去重缺陷，其中 40 假成功、21 静默失败；不是全基准缺陷率，更不是全部模型分数失效。  
**值得关注程度：** 83/100（84、82） · [Paper](https://arxiv.org/abs/2611.25179v1)

#### 【反事实】Counterfactual World Models：事实结果加预测差分

**来源：** [arXiv:2611.24778v1](https://arxiv.org/abs/2611.24778v1) · 01:24:00  
**关键词：** JEPA · Counterfactual · Hidden Disturbance  
**核心贡献：** 在动作与扰动力分离、平滑短时动力学假设下，以已观测结果加模型的动作预测差分近似同扰动反事实。摘要给出二阶时间误差界和模拟验证，并明确不连续、坐标折叠与命令缩放扰动的失败边界；不能当无条件因果识别。  
**值得关注程度：** 81.5/100（82、81） · [Paper](https://arxiv.org/abs/2611.24778v1)

#### 【动作生成效率】UniVEP：高噪声恢复终点，低噪声细化速度

**来源：** [arXiv:2611.26103v1](https://arxiv.org/abs/2611.26103v1) · 21:36:23  
**关键词：** Flow Matching · Endpoint/Velocity · Few-Step Policy  
**核心贡献：** 联合训练速度和终点预测并施加一致性，随噪声降低切换目标，每步仍一次网络运行。摘要称 StarVLA 一次调用成功 61.36%，超过最强单目标十六次的 59.96%；架构和预算范围须保持原比较。  
**值得关注程度：** 81/100（82、80） · [Paper](https://arxiv.org/abs/2611.26103v1)

#### 【紧凑WAM】LoopedWAM：共享深度，单检查点提供多档推理预算

**来源：** [arXiv:2611.25595v1](https://arxiv.org/abs/2611.25595v1) · 14:42:13  
**关键词：** Weight Sharing · Elastic Inference · Distillation  
**核心贡献：** 共享六块核心构成较深执行，区分一次视觉计算与反复动作计算，再蒸馏弹性预算。摘要报告 0.58B 策略、H100 上 27.6 ms 时 LIBERO 96.0%，以及 PiPER 四任务八十次 71.3%；参数口径不自动包含所有冻结模块。  
**值得关注程度：** 81/100（82、80） · [Paper](https://arxiv.org/abs/2611.25595v1)

#### 【触觉执行反馈】TipDex-VTLA：决定何时让触觉修正未执行动作

**来源：** [arXiv:2611.25683v1](https://arxiv.org/abs/2611.25683v1) · 16:01:59  
**关键词：** Tactile Forecast · Reliability · Dexterous Control  
**核心贡献：** 根据视觉策略对光照扰动的动作敏感度估计可靠性，将预测/实测触觉偏差用于门控有限特征修正。摘要报告四真机任务正常光照 87.5%、未见困难光照 73.8%；代码数据为计划开放，不写成已下载可用。  
**值得关注程度：** 80.5/100（82、79） · [Paper](https://arxiv.org/abs/2611.25683v1)

#### 【动态操作】PhysVAM：预测未来任务价值，而非重建未来画面

**来源：** [arXiv:2611.26105v1](https://arxiv.org/abs/2611.26105v1) · 21:36:29  
**关键词：** Future Value · Dynamic Manipulation · Gated Attention  
**核心贡献：** 从成功和失败轨迹学习多时域未来价值潜变量，结合物体/机器人运动历史，经门控跨注意力辅助动作。摘要报告模拟、真机相对最强基线提升 27.0、27.5 个百分点；具体任务数与奖励监督边界尚待全文审查。  
**值得关注程度：** 80.5/100（82、79） · [Paper](https://arxiv.org/abs/2611.26105v1)

### 🛠 工程与开源

- **LocoMuJoCo 新论文介绍既有开源控制基准。** [arXiv:2611.26293v1](https://arxiv.org/abs/2611.26293v1) 首次提交北京时间 19 日 23:48:40，双评分 79.5（79、80）。[robfiras/loco-mujoco](https://github.com/robfiras/loco-mujoco) 将 CPU MuJoCo 与 GPU MJX/MjWarp 接到同一 API，覆盖九人形、三肌骨和四四足本体、动作重定向和模块化训练接口。仓库身份已核实；未安装运行，也不声称仓库或全部功能在当天首次发布。
- **LoongForge-Embodied 统一异构模型训练栈。** [arXiv:2611.25460v1](https://arxiv.org/abs/2611.25460v1) 首次提交北京时间 19 日 11:45:44，双评分 78（77、79）。原生 PyTorch 抽象共享数据、执行、内存和通信优化，包含 FP8 通信；摘要报告各自基线上的训练吞吐 1.47–4.38 倍、评估 4.1–23.2 倍。不是同一模型的统一加速倍数，未全文核验和本地复现，未确认可运行公开仓库。
- 已检查 MuJoCo、Genesis、Isaac Lab、LeRobot 官方 Release；所取最新发布分别为 11 日、18 日北京时间、10 月 20 日、11 月 6 日北京时间，均不作为 19 日新版本。Genesis 1.4.7 已列入 18 日日报，去重。

### 💬 社区信号

本次 GitHub 技术关键词与 Hacker News 扩展检索没有取得足以确认本期论文已形成集中独立技术讨论的证据；同名、教程和窗口外命中不计热度，也不以 star 数取代方法判断。值得后续观察的问题是，SimAudit 的检查器缺陷能否被基准维护者修复，以及 AFFECT 的动作响应改进能否在独立策略评估中复现；当前均不是已经发生的社区结论。

### 🔎 补充窗口筛选记录

| 事件 | 实际首次提交（北京时间） | 本期处理 |
| --- | --- | --- |
| [ScaleVLA，arXiv:2611.21607v1](https://arxiv.org/abs/2611.21607v1) | 11-17 02:59:37 | 17 日已发布，未确认重要新版本，不重复 |
| [DreamFAR，arXiv:2611.22001v1](https://arxiv.org/abs/2611.22001v1) | 11-17 07:31:41 | 同上 |
| [Magflow，arXiv:2611.23050v1](https://arxiv.org/abs/2611.23050v1) | 11-18 00:46:26 | 18 日已发布及精读，不重复 |
| [TCP4D，arXiv:2611.23143v1](https://arxiv.org/abs/2611.23143v1) | 11-18 01:59:42 | 同上 |
| [RelayWAM，arXiv:2611.22994v1](https://arxiv.org/abs/2611.22994v1) | 11-18 00:10:09 | 同上 |

其他补充窗口候选按相关性、既有刊物覆盖和本期相对价值筛选；未把后续公告或代码仓库创建日当作论文首次提交日。

### 📊 今日技术趋势

已核实工作正从“预测更像”走向“预测什么才有助执行”：Phoenix 改造结构表征，AFFECT 约束动作响应，WEVO 检验生成经验能否改善真实全身策略。ECHO 提醒另一条边界：历史只有在反映当前物理条件时才有用，而记忆过时与不可辨识属性需要单独诊断。高分模型与成功检查器都应审计，不能仅凭汇总成功率或视频观感决定部署价值。

### 检索覆盖与精读状态

直接读取 arXiv 官方 [cs.RO recent](https://arxiv.org/list/cs.RO/recent)、[cs.AI recent](https://arxiv.org/list/cs.AI/recent)、[cs.LG recent](https://arxiv.org/list/cs.LG/recent)、[cs.CV recent](https://arxiv.org/list/cs.CV/recent)，覆盖至 20 日公告及 17–18 日补充窗口，并回溯当月列表；RO 月列表 1219 条，其他大分类月列表仅前 2000 条，不声称全月穷尽。标题关键词宽召回后逐条核实摘要、作者、首次提交：去重候选 1396，主窗口 113、补充窗口 210、窗口外 1073。窗口数量不是全文阅读量；已知条目沿用保存的官方首次提交证据，新条目直接取官方摘要。

主窗口 88 项 PASS 执行相同五维权重的独立两次编辑评分，25 项 BLOCK；PASS 不等于全部刊载，正文优先技术份量与证据清晰度。排除项主要是纯感知/重建、驾驶专用、纯硬件、非具身应用与伦理治理，未因标题含 world model 或 VLA 自动入选。论文、主页、代码与权重合为同一事件。

已检查 GEAR、DeepMind、Skild、1X、Figure、RAI、TRI、Stanford、Berkeley、CMU、MIT、上海 AI 实验室、宇树、云深处及 CoRL/RSS/ICRA/IROS 官方入口，另做 GitHub 新建仓库和开源 Release 检索。入口可达不等于所有研究披露完整覆盖；PI 429、HF 超时及作者代码访问失败仍未解决，来源检查不完整不能表述为“当天没有其他资讯”。

[本日精读索引](paper-reading/news/2026-11-19/README.md)：Phoenix、ECHO、AFFECT 及雷达最高分 WEVO 四篇笔记已完成；各一张方法图已视觉审查，无占位图，Grounding、八项 lint、质量/可读性审查和正式保存 SHA 校验均通过。其他雷达为摘要核实。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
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
