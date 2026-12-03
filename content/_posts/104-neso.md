---
title: "[2026-12-01] Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning"
permalink: "/posts/论文解读/neso.html"
date: "2026-12-03T14:48:00+08:00"
updated: "2026-12-03T14:48:00+08:00"
cover: "/generated-covers/104-neso.webp"
description: "Neso 用仿真里的接触、抬升和放置状态给机械臂操作打分。文章拆解 27B 的强化学习、4B 的经验蒸馏，以及拿橙子的真机轨迹。"
categories:
  - "论文解读"
tags:
  - "Robot-Use Agent"
  - "Reinforcement Learning"
  - "Agent Harness"
  - "Trajectory Distillation"
wide_content: true
wide_toc: true
toc_depth: 2
paper_style: editorial
---

机械臂试图向下靠近橙子，逆运动学求解失败。模型先合上夹爪，再稍微抬起一点，从新画面里确认橙子有没有跟着走。Neso 把这种「发动作、读反馈、决定下一步」的操作从模拟器里练出来。论文报告，27B 在训练所用任务族的测试集上达到 **70.6%**，在一台没参与机器人后训练的双臂真机上完成 **12/40** 次。 [arXiv v1](https://arxiv.org/abs/2612.02557v1) · [MolinX 项目页](https://molinx.com/research/neso/) · [公开代码](https://github.com/molinx-ai/Neso/tree/61ee08cf7e91747e2b7bdafa056cb9f5d508d373)

## 1. Motivation　夹住但放歪，训练如何区分失败

只按成败给分时，完全没夹到碗和已经夹起来、最后放歪了，都可能是 0 分。Qwen3.8-27B 在原版 LIBERO-Spatial 的操作成功率只有 **0.2%**。给同一场景跑八次，如果一组全败，终局分就无法给出组内的相对优势。作者让模拟器记录可核验的进展，并把夹取和放置拆开练习，再把它们接成整题。 [§1–2、Table 1](https://arxiv.org/pdf/2612.02557v1#page=3)

模型每次报出夹爪的目标位姿或开合指令，机器人执行后回传画面和实际读数。论文把负责这种多轮决策的模型称为 **robot-use agent（RUA）**。下文的 **harness** 指调用模型、运行工具和管理交互历史的执行框架，这篇用的是 Codex CLI。夹爪所在的机械臂末端叫 **end effector（EEF）**。模型决定末端去哪，控制器把目标位姿变成机械臂执行的动作。 [Figure 2、Appendix B](https://arxiv.org/pdf/2612.02557v1#page=25)

<figure class="figure" id="neso-figure-2">
<img src="/lib/papers/neso/figure-2.webp" alt="（d）把模型给的位姿、底层控制器和返回模型的反馈画在同一条链路上。" width="1940" height="898" loading="lazy" decoding="async">
<figcaption>（d）把模型给的位姿、底层控制器和返回模型的反馈画在同一条链路上。 <a href="https://arxiv.org/pdf/2612.02557v1#page=4">MolinX Team，Figure 2</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

## 2. Related Work　直接报位姿这件事已有先例

最接近的是 **PEAR**。它也从开源 27B 推理模型出发，在模拟器里用强化学习教模型生成下一步末端位姿，不依赖示范轨迹。PEAR 的论文明确说用了 LIBERO 和 RoboDojo 做训练，模型直接生成位姿。Neso 把训练限制在 LIBERO-Spatial，用 Codex 调度工具，并单独设计了逐轮进度、课程解锁和分阶段撤掉训练辅助信号。两篇真机用的任务和装置各自定义，成功率适合各自在论文内部比较。 [PEAR 原文](https://arxiv.org/abs/2611.18562) · [Neso §4.2](https://arxiv.org/pdf/2612.02557v1#page=16)

AgenticRoboRL 把 SFT 和多轮 RL 用在机器人规划器上，覆盖调用已经训练好的视觉-语言-动作策略（VLA）或生成控制代码的不同执行方式。Neso 更新的是逐轮决定机械臂末端动作的语言模型。它借鉴 **ProCredit** 的逐轮评分，每轮结束查看任务进展，把变化归给刚做的那一步。Neso 把这个思路落到可测的距离、接触、抬升和放置条件上。 [AgenticRoboRL 原文](https://arxiv.org/abs/2610.28589) · [ProCredit 原文](https://arxiv.org/abs/2609.27532) · [Neso §2.1](https://arxiv.org/pdf/2612.02557v1#page=5)

## 3. Method　模型、Codex 和模拟器如何接起来

### 3.1 六个工具足以跑一轮操作

以「把黑碗放到盘里」为例。Codex 将任务和机器人 MCP 接口交给模型。模型先调用 `init`，拿到坐标约定和第一组 RGB 图像。它可以从腕部相机判断夹爪有没有对齐，用 `move_by` 微调，再发 `set_gripper` 合拢。每个动作的工具结果附带最新画面和实测位姿。夹爪间距能帮助推断夹到了什么，试抬后画面里的碗是否跟着移动，才是模型可用的另一条证据。 [Appendix B.1–B.2](https://arxiv.org/pdf/2612.02557v1#page=25)

| 工具 | 模型从中得到什么，或让它做什么 |
| --- | --- |
| `init` | 每个 episode 先调用一次，返回环境约定和首帧观察 |
| `get_environment_info` | 查询坐标系、相机、长度和旋转单位 |
| `get_observation` | 读取图像和实测状态，纯观察调用不推进物理 |
| `move_to` | 给出绝对末端位姿，结束后返回新观察 |
| `move_by` | 相对于进入这次调用时的实测位姿移动，结束后返回新观察 |
| `set_gripper` | 保持末端位姿，开或合夹爪，结束后返回新观察 |

单臂与双臂分别使用无前缀字段和 `left_` / `right_` 字段。动作的坐标系、米与角度的单位和旋转约定来自机器人返回的环境信息。RGB 通过独立的图像块交给模型，数值状态走文本。后端负责插值与底层控制，模型负责选目标和中间落点。公开代码还会在动作结果里送回布尔值 `task_success`，并在观察失败时区分「动作已经执行」和「反馈没取到」。训练用的接触信息与连续进度分数由评测后端计算。 [Appendix B、C.1](https://arxiv.org/pdf/2612.02557v1#page=26) · [公开工具实现](https://github.com/molinx-ai/Neso/blob/61ee08cf7e91747e2b7bdafa056cb9f5d508d373/neso/environments/mcp/control.py#L572-L589)

<details><summary>查看原论文六工具接口（Table 6）</summary>
<figure class="figure" id="neso-table-6">
<img src="/lib/papers/neso/table-6.webp" alt="附录按单臂字段列出六个工具，双臂按 Appendix B 的约定添加前缀。" width="1945" height="970" loading="lazy" decoding="async">
<figcaption>附录按单臂字段列出六个工具，双臂按 Appendix B 的约定添加前缀。 <a href="https://arxiv.org/pdf/2612.02557v1#page=26">MolinX Team，Table 6</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
</details>

### 3.2 进度分既评整条轨迹，也追到某个回合

模型生成的一次完整尝试叫一条 **rollout**。对单物体任务，后台按接近、夹住、抬起、放好四段算进度，权重为 **0.2 / 0.2 / 0.2 / 0.4**。夹住由模拟器里的有效接触判断，通常抬离初始高度 5 cm、仍然夹着且离开原支撑才算完成抬升。抬升完成后保留里程碑。放置还看目的地的距离和接触，提前松手可能同时丢掉抓取分并拿不到放置分。整个任务通过时，进度设为 1。 [§2.1、Appendix C.2](https://arxiv.org/pdf/2612.02557v1#page=29)

前两阶段的整条轨迹奖励是「成功值 + 0.5 × 最终进度 + 成功时的效率奖励」。效率项权重是 0.05，64 个决策回合内越早做成分越高。每轮再记 `0.5 ×（本轮后进度 − 本轮前进度）`，最后一轮加成功值。按 Figure 3 的示意，夹住后进度从 0.45 跌到 0.20，掉落这一轮记 **−0.125**。若此时失败结束，前两阶段的整条轨迹得 **0.10**。第三阶段会用曾经达到的 0.45 给这次失败 **0.225**，并撤掉逐轮优势修正。反复接近再退开时，前两阶段的逐轮进度增量会互相抵消。 [Figure 3、Eq. 1–4、Table 9–10](https://arxiv.org/pdf/2612.02557v1#page=5)

**GRPO** 在同一道题、同一个初始状态里采八条轨迹，用组内相对成绩计算每条轨迹的优势。逐轮修正项先从该轮起把回报加到终点，再把八条轨迹里的所有回合放在一起标准化。推理和工具调用所生成的 token 用该轮的优势更新。提示、图像、工具结果和压缩产物不计损失。损失先在各轨迹内对 token 取平均，再按轨迹等权汇总。 [Eq. 3–6、Appendix C.3](https://arxiv.org/pdf/2612.02557v1#page=6)

<figure class="figure" id="neso-figure-3">
<img src="/lib/papers/neso/figure-3.webp" alt="上半部标出 27B 和 4B 的训练顺序。右下的 45% 降到 20% 是计算方法的示例。" width="1940" height="970" loading="lazy" decoding="async">
<figcaption>上半部标出 27B 和 4B 的训练顺序。右下的 45% 降到 20% 是计算方法的示例。 <a href="https://arxiv.org/pdf/2612.02557v1#page=5">MolinX Team，Figure 3</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

### 3.3 先练抓与放，再改训练设置

作者用规则生成初态，抓取并抬起、放置和完整任务各 **500 个**，并用逆运动学检查初态。一个初态的八次尝试要至少成功三次，才记作一个合格样本。每个直接子任务各积累两个不同的合格初态后，完整任务才进入采样。子任务会继续采到第五个合格初态，解锁的完整任务则持续采样。这样，学习移到整题时，模型仍有机会巩固此前的动作。 [§2.2、Appendix C.3](https://arxiv.org/pdf/2612.02557v1#page=31)

27B 依次训练 **30、20、82 步**。第一阶段保留逐轮监督，窗口到 57,344 token 时最多允许两次上下文压缩。第二阶段仍有逐轮监督，但关闭压缩，并在历史最高进度连续 20 个决策回合没有刷新时提前结束。第三阶段把回合修正权重降到 0，整条轨迹使用峰值进度和终局成败。论文称这个过程为 **staged annealing**。Table 10 的三阶段窗口上限都填 **65,536 token**，实际收紧的是允许保留和延长交互的方式。 [§2.3、Table 10](https://arxiv.org/pdf/2612.02557v1#page=31)

<details><summary>核对三阶段的原始配置（Table 10）</summary>
<figure class="figure" id="neso-table-10">
<img src="/lib/papers/neso/table-10.webp" alt="三个阶段的窗口上限相同。关闭压缩、提前结束和改用峰值进度分别记在不同的行。" width="1950" height="663" loading="lazy" decoding="async">
<figcaption>三个阶段的窗口上限相同。关闭压缩、提前结束和改用峰值进度分别记在不同的行。 <a href="https://arxiv.org/pdf/2612.02557v1#page=31">MolinX Team，Table 10</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
</details>

### 3.4 4B 先模仿 27B 的成功轨迹，再自己练

27B 的机器人后训练由 Qwen3.8-27B 直接起步，数据来自它自己的仿真交互。作者从逾四万条通过任务检查的 27B 轨迹里，筛掉格式或状态出错、经过压缩、长度超限或进度反复掉得太多的样本，并按相似初态去重。低覆盖场景可以放宽中途质量要求，终局成功和 64K 长度限制仍保留。公开 **Neso-18K** 数据卡列出 **18,249 条**，其中完整任务 16,954、夹取 609、放置 686。一次记录有完整对话和按对话顺序对应的相机图像。 [§2.4、Appendix C.4](https://arxiv.org/pdf/2612.02557v1#page=9) · [Neso-18K 固定版本](https://huggingface.co/datasets/molinx-ai/Neso-18K/tree/68c367810eb45a50b61722440dd9f293f9b1e8f2)

Qwen3.5-4B 先做 **两轮 SFT**，按下一 token 预测模仿成功轨迹里的助手输出。系统与用户消息、图像和工具返回留作上下文。随后用同样的仿真训练系统，让 4B 在 500 个完整 Spatial 实例里自己探索，按第三阶段的奖励再做 **30 次在线 RL 更新**。主结果给的是最终 4B，对 SFT 结束的中间检查点，论文未给同表成绩。 [Appendix C.4、Table 11](https://arxiv.org/pdf/2612.02557v1#page=31)

## 4. Experiments　熟悉任务、陌生任务和真机要分别看

### 4.1 在同类任务里，低起点和扰动都测到了

模拟评测每题从固定初态开始，由环境判定任务成功。论文附录给出 LIBERO **200 次**、RoboDojo **250 次**机器人动作的预算。公开批量代码的成功率以全部计划运行的 episode 为分母，CLI 出错也在分母里。RoboDojo 同时另记 0–100 的过程分，发布代码从官方 RewardManager 的终局证据读取这项分数。仓库 README 给 RoboDojo 的发布版上限是 **240 次计数动作**。本文用论文附录解释论文结果，并保留发布版口径。 [Appendix C.5](https://arxiv.org/pdf/2612.02557v1#page=32) · [公开评测汇总](https://github.com/molinx-ai/Neso/blob/61ee08cf7e91747e2b7bdafa056cb9f5d508d373/neso/rollout/evaluate.py#L43-L83) · [发布版 README](https://github.com/molinx-ai/Neso/blob/61ee08cf7e91747e2b7bdafa056cb9f5d508d373/README.md#robodojo-and-geometry-plugins)

Neso-27B 在原版 Spatial 从 **0.2% 到 70.6%**，加扰动的 Plus 和 PRO 分别得 **67.8% 和 68.2%**。专用策略 π0.5 从原版的 98.2% 降到 PRO 的 68.0%，两者在 PRO 上接近。Neso-4B 原版得 71.6%，在 Plus、PRO 分别降到 63.6%、59.2%。到训练未覆盖的 LIBERO-Goal，两个 Neso 在 Origin 上也只到 30.4%（27B）和 26.6%（4B）。Table 1 有部分 Astra 分数来自其他论文，原表保留了来源脚注。 [Table 1、§3.2](https://arxiv.org/pdf/2612.02557v1#page=10)

<figure class="figure" id="neso-table-1">
<img src="/lib/papers/neso/table-1.webp" alt="原版、Plus、PRO 与 Enhance 的完整成功率。表内保留了部分 Astra 分数的外部来源标记。" width="1954" height="1177" loading="lazy" decoding="async">
<figcaption>原版、Plus、PRO 与 Enhance 的完整成功率。表内保留了部分 Astra 分数的外部来源标记。 <a href="https://arxiv.org/pdf/2612.02557v1#page=10">MolinX Team，Table 1</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

### 4.2 早餐题到底怎么给通过

作者另做了 LIBERO-Enhance，把五种新物体分别放进旧场景和新布局，第三层改为从场景关系推断该拿什么、放哪里。每层 5 题、每题 5 个固定初态，共 **75 个 episode**。作者验证每个初态一开始都未完成，用参考动作重放证明 75 个初态可解。实际测试只让模型看到题目、RGB 和机器人状态，图中的指示标记与参考动作只供说明和验证。 [Appendix D、Figure 10](https://arxiv.org/pdf/2612.02557v1#page=32)

第三层有道「补齐早餐餐位」题。Figure 11 的成功轨迹先认出一边已有勺和杯，另一边缺杯。模型从主相机确认杯子在微波炉旁，重估了高度。确认夹取后，它把杯送到缺杯的一侧。评测要求杯子接触指定垫子，杯的参考点和支撑参考点同高或更高，水平距离小于 6 cm。照此规则，杯子放到另一侧，即使看着整齐也无法通过。第三层的摆放任务判据没有逐件比较左右餐位。27B 第三层的 **36.0% = 9/25**，4B 是 **20.0% = 5/25**。 [Appendix D](https://arxiv.org/pdf/2612.02557v1#page=33) · [Figure 11](https://arxiv.org/pdf/2612.02557v1#page=34)

<details><summary>查看 15 个任务的初始场景和早餐案例（Figure 10、11）</summary>
<figure class="figure" id="neso-figure-10">
<img src="/lib/papers/neso/figure-10.webp" alt="LIBERO-Enhance 的 15 道任务。每格是五个固定初态中的第一个，箭头与目标标记只供读者核对。" width="1945" height="1336" loading="lazy" decoding="async">
<figcaption>LIBERO-Enhance 的 15 道任务。每格是五个固定初态中的第一个，箭头与目标标记只供读者核对。 <a href="https://arxiv.org/pdf/2612.02557v1#page=32">MolinX Team，Figure 10</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
<figure class="figure" id="neso-figure-11-breakfast">
<img src="/lib/papers/neso/figure-11-breakfast.webp" alt="Figure 11 第三组局部，保留了补齐早餐餐位任务的八个代表回合。" width="1911" height="1095" loading="lazy" decoding="async">
<figcaption>Figure 11 第三组局部，保留了补齐早餐餐位任务的八个代表回合。 <a href="https://arxiv.org/pdf/2612.02557v1#page=34">MolinX Team，Figure 11（早餐任务局部裁切）</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
</details>

### 4.3 换双臂后，4B 与 27B 拉开差距

RoboDojo 换成 Isaac Sim 和 ARX X5 双臂。27B 在解算式、拾取、叠碗上分别是 11.3%、60.0%、4.0%，三项等权均值 **25.1%**。4B 三项是 0%、8.7%、0%，均值 **2.9%**，低于 27B，也低于 Qwen3.8-27B 基座的 8.9%。原表没有列这三项的逐项 trial 数。解算式的一条成功轨迹里，模型发现左臂够不到垫板，先把数字块放到右臂能拿到的位置，再由右臂夹起完成摆放。这个例子展示了可用的行为，解算式总体仍只有 11.3%。 [Table 2、Figure 6](https://arxiv.org/pdf/2612.02557v1#page=11)

<details><summary>查看 RoboDojo 原始结果和换手轨迹（Table 2、Figure 6）</summary>
<figure class="figure" id="neso-table-2">
<img src="/lib/papers/neso/table-2.webp" alt="RoboDojo 的三项任务及均值。每项分别列成功率与过程分。" width="1954" height="1167" loading="lazy" decoding="async">
<figcaption>RoboDojo 的三项任务及均值。每项分别列成功率与过程分。 <a href="https://arxiv.org/pdf/2612.02557v1#page=11">MolinX Team，Table 2</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
<figure class="figure" id="neso-figure-6">
<img src="/lib/papers/neso/figure-6.webp" alt="解算式的一次成功记录。左臂够不到垫板后，Neso 通过桌面把数字砖转给右臂。" width="1921" height="1268" loading="lazy" decoding="async">
<figcaption>解算式的一次成功记录。左臂够不到垫板后，Neso 通过桌面把数字砖转给右臂。 <a href="https://arxiv.org/pdf/2612.02557v1#page=14">MolinX Team，Figure 6</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
</details>

OpenArm 真机实验使用四路 RGB（主视角、第三人称和两腕）与实测机器人状态。**Figure 5 的类别匹配**要求把桌上的橙子放进已有橙子的碗。模型先用画面挑碗，试探接近橙子。下探失败后改为尝试合夹爪，通过试抬和最新画面确认夹到了，再移到碗口上方松手，最后的画面里橙子落进目标碗。图里是一次成功样例，27B 在这项任务上只有 **3/10**。四项合计 **12/40**，GPT-6 Astra 则是 **10/20**。论文给了各项次数和进度均值，未给出真机每个部分分的具体判定规则。 [§3.1、Figure 5、Table 3](https://arxiv.org/pdf/2612.02557v1#page=12)

<figure class="figure" id="neso-figure-5">
<img src="/lib/papers/neso/figure-5.webp" alt="真机类别匹配的八个代表回合。第 4 步下探失败，第 5 步试抬检查，第 8 步确认橙子落入目标碗。" width="1921" height="928" loading="lazy" decoding="async">
<figcaption>真机类别匹配的八个代表回合。第 4 步下探失败，第 5 步试抬检查，第 8 步确认橙子落入目标碗。 <a href="https://arxiv.org/pdf/2612.02557v1#page=12">MolinX Team，Figure 5</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<details><summary>查看真机各项试验次数（Table 3）</summary>
<figure class="figure" id="neso-table-3">
<img src="/lib/papers/neso/table-3.webp" alt="四项 OpenArm 任务的成功次数、各自总次数和平均进度。" width="1954" height="846" loading="lazy" decoding="async">
<figcaption>四项 OpenArm 任务的成功次数、各自总次数和平均进度。 <a href="https://arxiv.org/pdf/2612.02557v1#page=12">MolinX Team，Table 3</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
</details>

### 4.4 加定位工具有帮助，组合收益随任务变

给同一个 27B 检查点增加三维定位工具时，模型负责选画面里的点和决定下一步怎么动。一套工具用已标定的主相机与腕相机做三角定位。另一套读深度图，把选中的像素换成三维表面点。六个 RoboDojo 任务各 20 次，共 **120 次**，裸 RGB 为 **11.7%**，加标定三角定位 **19.2%**，加深度 **31.7%**，两种并用 **30.8%**。拾取在这组子集里的 55%（11/20）和前一节 Table 2 的 60% 属于不同测评集合。两种工具都加时，拾取从仅深度的 20/20 降到 16/20，叠碗则从 4/20 增到 6/20。 [Table 4、Appendix B.3](https://arxiv.org/pdf/2612.02557v1#page=13)

<figure class="figure" id="neso-table-4">
<img src="/lib/papers/neso/table-4.webp" alt="六项 RoboDojo 任务各跑 20 次。括号里是过程分，两种插件的组合效果随任务变化。" width="1950" height="653" loading="lazy" decoding="async">
<figcaption>六项 RoboDojo 任务各跑 20 次。括号里是过程分，两种插件的组合效果随任务变化。 <a href="https://arxiv.org/pdf/2612.02557v1#page=13">MolinX Team，Table 4</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

## 5. Discussion　训练快了多少，发布材料能验证到哪里

报告的训练量约 **1,000 H100 等效 GPU 小时**，实际用了 **32 张 H20**，等效时间按同数值精度下的理论峰值算力比例换算。Figure 8 用同一计算预算看积累了多少条带非零信号的轨迹。稀疏奖励的 GRPO 遇到同题全败，组内难以形成差异。DAPO 会筛掉这样的组，初期因此需要多采。Neso 给部分完成的轨迹提供差异信号，同时截停长时间卡住的尝试。这张图比较的是整套配方，单独拿掉课程或逐轮奖励各影响多少，正文未给逐项等预算结果。 [§3.6、Figure 8](https://arxiv.org/pdf/2612.02557v1#page=15) · [Appendix C.1](https://arxiv.org/pdf/2612.02557v1#page=29)

<figure class="figure" id="neso-figure-8">
<img src="/lib/papers/neso/figure-8.webp" alt="以 H100 等效 GPU 小时为横轴。左图是训练成功率，右图分开统计有非零信号和实际成功的轨迹。" width="1945" height="740" loading="lazy" decoding="async">
<figcaption>以 H100 等效 GPU 小时为横轴。左图是训练成功率，右图分开统计有非零信号和实际成功的轨迹。 <a href="https://arxiv.org/pdf/2612.02557v1#page=15">MolinX Team，Figure 8</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

Table 5 统计已完成的 LIBERO-Spatial episode。4B 平均 **25** 次交互、每条 **21,564 token**，27B 是 **42** 次、**42,001 token**。仅凭公开的平均轮数和每轮生成 token，无法重算每条的总 token，也无法换算为真机操作时间。Figure 7 里，模型把第一只碗的坐标写在当轮推理里，搬第二只碗时又从历史中用到这个位置。 [§3.5–3.7、Table 5](https://arxiv.org/pdf/2612.02557v1#page=14)

<details><summary>查看模型如何复用坐标，以及通用能力的前后对比（Figure 7、9）</summary>
<figure class="figure" id="neso-figure-7">
<img src="/lib/papers/neso/figure-7.webp" alt="图中四种行为分别是复用位置、修正识别、调整释放位置和让另一只手臂先腾空间。" width="1921" height="1244" loading="lazy" decoding="async">
<figcaption>图中四种行为分别是复用位置、修正识别、调整释放位置和让另一只手臂先腾空间。 <a href="https://arxiv.org/pdf/2612.02557v1#page=14">MolinX Team，Figure 7</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
<figure class="figure" id="neso-figure-9">
<img src="/lib/papers/neso/figure-9.webp" alt="左边是 27B，右边是 4B。灰柱是各自的 Qwen 基座。" width="1945" height="520" loading="lazy" decoding="async">
<figcaption>左边是 27B，右边是 4B。灰柱是各自的 Qwen 基座。 <a href="https://arxiv.org/pdf/2612.02557v1#page=16">MolinX Team，Figure 9</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>
<p>通用能力有升有降。按 Figure 9 的显示精度，4B 的 RealWorldQA 从 79.5% 降至 75.2%，LiveCodeBench v6 从 55.8% 升至 63.5%。</p>
</details>

截至 2026-12-03，公开权重各自的模型卡标为 Apache 2.0，Neso-18K 数据卡标为 MIT。固定 GitHub 提交能查看 Codex/MCP 执行器、模拟器后端、评测汇总和定位插件。README 说明 Plus、PRO 和 Enhance 需要另备任务资产与清单。此次检查的仓库没有完整的 Neso-RL 训练入口和论文全部测试清单，本文没有复跑训练或真机试验。 [27B 权重](https://huggingface.co/molinx-ai/Neso-27B/tree/fa610beba4dd0d6fe04bb2d45287d5a0c5ba88bb) · [4B 权重](https://huggingface.co/molinx-ai/Neso-4B/tree/7644379fcc941d311ff176a2f3464d04c3005bb1) · [Neso-18K](https://huggingface.co/datasets/molinx-ai/Neso-18K/tree/68c367810eb45a50b61722440dd9f293f9b1e8f2) · [固定代码](https://github.com/molinx-ai/Neso/tree/61ee08cf7e91747e2b7bdafa056cb9f5d508d373)

## 6. Conclusion　可转移的是一部分观察与纠错能力

27B 在单臂仿真里学会用反馈调整下一步，换平台后能在部分任务上继续做出这类动作。实验覆盖的是桌面操作和逐轮位姿指令，快速接触任务仍受推理延迟限制。作者提出扩大训练场景和机器人形态，也考虑用高频控制策略接手需要快速反应的动作。 [§5–6](https://arxiv.org/pdf/2612.02557v1#page=17)
