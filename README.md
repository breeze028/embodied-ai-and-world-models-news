# Embodied AI & World Models News

> 具身智能与世界模型每日研究动态与论文精读。

**最新一期：2026-11-30** ｜ [日报原文](news/2026-11-30.md) · [精读索引](paper-reading/news/2026-11-30/README.md) · [历史归档](#历史归档)

---

<!-- 本段由 codex-deployment/update_readme.py 从 news/2026-11-30.md 自动镜像，请勿手工编辑 -->

## 2026-11-30 Embodied AI & World Models Daily

> 北京时间11月30日00:00–23:59为主窗口，28–29日为补充窗口。本次在12月补执行，条目按原始v1提交时间归档，不把检索时间、公告日或仓库创建当首发。
>
> **本期为筛选覆盖不完整的研究核查版。** PI返回429，HF机构接口超时。官方API和列表已取得，但其余候选仍有终审与双评分待完成；不能把精选少量条目描述为当天没有其他重要资讯。以下五个事件已核对官方摘要；只有首项完成全文精读，其余明确按摘要报告，未独立复现。

### 🔥 今日必读

优先阅读下方最高评分的规划器评估及其完整精读：同一个世界模型的失败，可能通过改变动作采样而消失。其余精选集中在执行反馈、模型／真实数据混合与全身跟踪，详列在论文雷达，避免把仅摘要核实写成全文结论。

### 📄 论文雷达

#### 【评估 / 规划器】Measuring the Planner in Latent World Model Evaluation

**来源：** [arXiv:2611.41001v1](https://arxiv.org/abs/2611.41001v1)  
**首次提交：** 2026-11-30 20:08:51 北京时间  
**关键词：** 评估 / 规划器  
**值得关注程度：** 88.75/100（两评89.5、88；研究权重4/3/2/1/0，T1门槛62）  
**核心贡献：** 固定世界模型、代价与模型查询预算，将 CEM 从逐原始动作独立采样改为每预测步一次决策。标准三模型九设置合计失败从 135/1188 到 61/1188，给出原失败中至少约 55% 可归于搜索的下界，95% 置信下至少 38%。界包含代价与预算，不是对预测器本身的精确误差分解。

![Rate-matched CEM 方法图](paper-reading/news/2026-11-30/planner-eval/images/page_004_fig_figure_2_review.png)

[完整精读](paper-reading/news/2026-11-30/planner-eval/planner-eval.md) · [作者代码仓库](https://github.com/HCPLab-SYSU/RM-CEM)（已访问，未运行）。

**全文核查补充：** 每模型步读取五动作时，独立采样只有1/5探索能量落在块均值方向；匹配速率采样同时改变维数、方向份额和初始均值尺度。把尺度缩回0.45会使收益消失，不能仅归因降维。NG输出单个最优候选时，Push-T成功从52/96降到34/96，保持动作位移更易越出训练范围；CEM精英均值和单样本执行器不等价。22设置19提升不代表每格显著，也不包含忽略该NG反例的普适保证。全部仿真，未证明实机控制或安全收益。

#### 【VLA执行 / 本体反馈】SPINDLE: Real-Time Proprioceptive Correction for Execution-Robust Action-Chunked VLAs

**来源：** [arXiv:2611.41225v1](https://arxiv.org/abs/2611.41225v1)  
**首次提交：** 2026-11-30 22:00:52 北京时间  
**关键词：** VLA执行 / 本体反馈  
**值得关注程度：** 84.25/100（两评85、83.5；研究权重4/3/2/1/0，T1门槛62）  
**核心贡献：** SPINDLE 以离线校准局部线性命令模型和 0.18M 残差动力学，逐控制步比较预测与实测本体状态，对下一动作加有界修正，不重新查询冻结 VLA。摘要报告 myCobot 320 共 240 次实体试验，放置成功提高 6.7–13.3 点，CPU每步约0.4ms；finetuning-free 指 VLA 不微调，不代表无需校准和训练修正模型。

#### 【世界模型 / 强化学习】ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing

**来源：** [arXiv:2611.41252v1](https://arxiv.org/abs/2611.41252v1)  
**首次提交：** 2026-11-30 22:14:37 北京时间  
**关键词：** 世界模型 / 强化学习  
**值得关注程度：** 83.25/100（两评83.5、83；研究权重4/3/2/1/0，T1门槛62）  
**核心贡献：** ReCal-VLA 分别归一化环境与世界模型组优势，通过重放已记录环境动作校准模型优势权重，并调整下一阶段真实交互比例。摘要报告四套LIBERO较模型独训提高7.6点，在近似成功率下少43%模拟轨迹；实机折布较固定混合少45%回合。交互节约和模型计算成本不是同一指标。

#### 【人形 / 全身跟踪】Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking

**来源：** [arXiv:2611.40248v1](https://arxiv.org/abs/2611.40248v1)  
**首次提交：** 2026-11-30 09:23:19 北京时间  
**关键词：** 人形 / 全身跟踪  
**值得关注程度：** 82.25/100（两评83、81.5；研究权重4/3/2/1/0，T1门槛62）  
**核心贡献：** Holosoma-Tracker 使用五个公开数据集约850小时动作，提供 G1 全身跟踪及统一协议对照。摘要报告 Global 版本用真实世界位姿减小根部漂移：动捕约十倍、激光惯导约五倍；这是带额外全局定位输入的结果，不能归因纯本体策略本身。

#### 【具身预训练 / WAM】Gravis: Embodied-Native Pretraining for Generalizable World Action Models

**来源：** [arXiv:2611.40617v1](https://arxiv.org/abs/2611.40617v1)  
**首次提交：** 2026-11-30 15:46:06 北京时间  
**关键词：** 具身预训练 / WAM  
**值得关注程度：** 80.25/100（两评81、79.5；研究权重4/3/2/1/0，T1门槛62）  
**核心贡献：** Gravis 先从强调物理连续性的真实视频从头训练视频先验，再通过原生多视角、统一动作表示和显式本体条件对齐人类与机器人数据。摘要描述仿真、直接实机部署和多任务适配，但未给出足够具体对照数字，本期不补猜成功率或宣称普适领先。

### 🛠 工程与开源

RM-CEM提供可直接核对的规划器改动，完整复现仍需官方检查点、执行接口和评估预算。Holosoma-Tracker摘要宣称发布代码、检查点和协议，本期尚未完成其独立下载验证，不写成已经部署成功。检查了MuJoCo、Genesis、Isaac Lab、LeRobot发布接口；晚于目标日期的版本不能回填成11月30日发布。HF访问失败，权重覆盖存在缺口。

### 💬 社区信号

已取得HN和GitHub公开入口及按11月30日新建日期的仓库检索，但未逐项完成全部讨论和作者身份验证，不据此声称集中热议或不存在讨论。不以Star替代技术证据，也不把融资、产品宣传或普通教学仓库当研究成果。

### 🔎 补充窗口筛选记录

BeliefAct首次提交为北京时间28日02:59:52，已在29日核查版收录并精读，本期去重。API返回1374条／总数1374条，覆盖28–30日主补窗口；348条关键词／cs.RO候选均已核对摘要页身份和时间，但候选不自动等于PASS。正文五事件已完成两评分，剩余候选终审仍不完整，不声称全量筛选完成。

### 📊 今日技术趋势

已验证条目提示，世界模型的收益要沿接口分别测量：规划器能否搜索到可执行计划、强化学习是否利用模型偏差、动作块执行能否获得廉价反馈。人形跟踪还需区分本体控制和额外全局定位的贡献。相同成功率不代表相同交互预算或算力，仿真改进也不能直接外推实机安全性；这些观察仅覆盖本期已审条目。

### 来源检查与精读状态

直接取得cs.RO recent 840项、cs.AI 1892项、cs.LG 1743项、cs.CV 1901项，分类重叠不累加为独立论文。已访问GEAR、DeepMind、Skild、1X、Figure、RAI、TRI、Stanford、Berkeley、CMU、MIT等公开入口及CoRL/RSS/ICRA/IROS。入口可访问不等于穷尽站内内容；PI429和HF超时均记录为失败，不描述成无资讯。

《Measuring the Planner》已完成15页全文及补充材料覆盖核对、代表图源页与裁剪视觉审查、Grounding Lint、八项笔记lint、内容／可读性审查、正式保存与SHA复核；1图materialized、0 placeholder。其他雷达未作全文精读。详见[精读索引](paper-reading/news/2026-11-30/README.md)。本期待补的是其余候选终审与来源缺口，不能把发布成功等同内容筛选全部完成。

---

## 历史归档

| 日期 | 日报 | 精读 |
| --- | --- | --- |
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
