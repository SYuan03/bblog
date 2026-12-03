---
title: "[2026-09-23] ProCredit: From Outcome Rewards to Progress Credit in Agentic Reinforcement Learning"
permalink: "/posts/论文解读/procredit.html"
date: "2026-12-03T15:15:00+08:00"
updated: "2026-12-03T15:15:00+08:00"
cover: "/generated-covers/105-procredit.webp"
description: "同样没做完，一次只读了闹钟列表，另一次改对了两项。ProCredit 每轮检查工具执行后的状态，再用这些分数更新生成工具动作的模型。"
categories:
  - "论文解读"
tags:
  - "Agent RL"
  - "Reinforcement Learning"
  - "Credit Assignment"
  - "AppWorld"
wide_content: true
wide_toc: true
toc_depth: 2
paper_style: editorial
---

闹钟任务有三项要求：把起床闹钟从 07:00 改到 06:00，关闭 Gym，关闭 Work。一次尝试只读列表就回复完成，另一次做对了前两项，忘关 Work。两次的终局奖励都是 0。ProCredit 在模型每轮执行后重跑验收检查，再把分数用到强化学习里。附录特意算了一遍：**读闹钟列表这轮得 0 分，却和紧接着改对时间的那轮拿到同样的训练权重。** [arXiv v4](https://arxiv.org/abs/2609.27532v4) · [Appendix B](https://arxiv.org/pdf/2609.27532v4#page=17) · [作者的交互演示](https://mbjinx.github.io/procredit_web/#replay)

## 1. Motivation　同样失败，差在哪一步

**终局的 0 分抹掉了两件事：做到哪里，以及在哪一轮做到。** 从同一个初始状态采样一次完整尝试，叫一条 **rollout**。GRPO 把同一道题的多条 rollout 放在一组，用相对分数计算 **advantage（优势）**，即训练时用来调整采样输出概率的系数。若整组的成败分都是 0，组内没有分差。若组里有成功尝试，两条 0 分轨迹也仍然同分。 [§1、§3.1](https://arxiv.org/pdf/2609.27532v4#page=2)

<figure class="figure" id="procredit-figure-1">
<img src="/lib/papers/procredit/figure-1.webp" alt="作者用同一个闹钟初态画出两次失败。右下角三列是每条验收检查的状态。封面也取自该图。" width="2104" height="1149" loading="lazy" decoding="async">
<figcaption>作者用同一个闹钟初态画出两次失败。右下角三列是每条验收检查的状态。封面也取自该图。 <a href="https://arxiv.org/pdf/2609.27532v4#page=2">Ma et al.，Figure 1</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

## 2. Related Work　过程分从哪里来，算给谁

**ProCredit 沿用分组 RL 的裁剪目标，改了两件事：从执行状态取分，以及给不同回合分配不同的优势。** 最接近的对照是论文里的 GRPO-Φ，整条轨迹用同一个「完成奖励加最终净进展」分数。它把优势发给整条轨迹，而 ProCredit 再为每轮加一个修正。论文中的 GiGPO 对照也使用相同的进度奖励，但按已通过的检查集合给回合分组，使用各自的小组均值。ProCredit 的参考值来自同题所有回合，因此可以比较有不同执行历史的回合。 [§2、Table 3、Appendix H](https://arxiv.org/pdf/2609.27532v4#page=24) · [GiGPO](https://arxiv.org/abs/2505.10978)

过程分还可以由另一套模型预测，或由验证器逐个检查动作。ProCredit 每轮查看验收条件是否在当前环境里成立。比如 API 返回成功只表示调用执行了，真正给分的是闹钟时间变成用户指定的值。这让作者能复用 AppWorld 已有的程序化验收检查。 [§2、§3.2](https://arxiv.org/pdf/2609.27532v4#page=5)

## 3. Method　从闹钟状态到模型参数

**后台先给环境变化打分，训练器再从每一轮往后累计，最后把优势用在这一轮生成的 token 上。** AppWorld 将任务、工具和前几次工具输出交给模型。模型生成一轮 Python 动作，runner 执行它，把普通工具结果接回对话。后台在执行前的初态和每轮执行后的状态跑验收，记录通过比例 `Φ`。这组分数只供训练使用。 [§3.1–3.2](https://arxiv.org/pdf/2609.27532v4#page=4) · [公开 runner](https://github.com/MBJinX/ProCredit/blob/3278ef45098b75a217abae4e500c610ae39bf44e/verl/recipe/appworld_tool/aw_agent_loop.py#L142-L204)

### 3.1 每轮重跑检查，进度可以倒退

在论文的教学示例里，三个闹钟一开始都开着，起床闹钟是 07:00。B 先读列表，再改时间、关闭 Gym，最后宣告完成，Work 仍开着。后台用三个等权检查核对「时间是 06:00」「Gym 已关闭」「Work 已关闭」。论文选入进度分母的是初态未通过的检查，所以这里 `Φ₀ = 0`。代码在 AppWorld 中用验收结果的 `no_op_fail` 标签取出这批检查。 [Figure 1、§3.2、Appendix B](https://arxiv.org/pdf/2609.27532v4#page=17) · [公开评分代码](https://github.com/MBJinX/ProCredit/blob/3278ef45098b75a217abae4e500c610ae39bf44e/verl/recipe/appworld_tool/aw_reward.py#L15-L54)

B 的进度是 `0 → 0 → 1/3 → 2/3 → 2/3`。前后通过比例之差乘以 `0.5`，就是每轮即时的 **progress reward**。于是读列表和宣告完成各得 `0`，两个成功的写操作各得 `1/6`。假如中途又打开 Gym，那一轮扣回 `1/6`。最终完成奖励 `R` 另算，全部验收通过为 `1`，B 没关 Work，所以为 `0`。 [Eq. 3–5](https://arxiv.org/pdf/2609.27532v4#page=5)

### 3.2 B 的读列表为什么和改时间拿到同样的优势

先把每条轨迹的进度奖励和终局奖励相加，得到 `S = R + 0.5 × (最终 Φ − 初始 Φ)`。进度增加后又丢掉，会在这里抵消。论文把 A、B、C 三条示例轨迹放进一组：A 没有实质改动，B 完成两项，C 全部完成。它们的 `S` 依次为 `0`、`1/3`、`1.5`。用组内均值和标准差计算轨迹优势，B 的每一轮先分到 **−0.353**。 [Eq. 5–6、Table B1](https://arxiv.org/pdf/2609.27532v4#page=18)

接着从当前轮开始，把这轮及以后所有即时奖励与终局奖励加起来。这个和叫 **return-to-go**，公式写作 `Gₜ = R + 0.5 × (最终 Φ − 第 t 轮动作前的 Φ)`。论文取 `γ = 1`，所以往后加时无需折扣。把**同一道题三条轨迹的 11 个回合**放在一起，对 `Gₜ` 求一个平均值 `2/3`。逐轮项只减均值。每轮送进 loss 的总优势是 `轨迹优势 + (Gₜ − 同题所有回合的平均 G)`。 [Eq. 7–11、Appendix B](https://arxiv.org/pdf/2609.27532v4#page=6)

| B 的回合 | 即时奖励 | 从本轮起累计 | 总优势 |
| --- | ---: | ---: | ---: |
| 读闹钟列表 | 0 | 1/3 | −0.686 |
| 把起床闹钟改到 06:00 | +1/6 | 1/3 | −0.686 |
| 关闭 Gym | +1/6 | 1/6 | −0.853 |
| 回复完成 | 0 | 0 | −1.019 |

读列表当下没改状态，后面两次修改仍都在它的累计回报里。轮到改时间时，这两次修改也都还在。前两轮因而得到同一个 `Gₜ = 1/3`，总优势都是 `−0.353 + (1/3 − 2/3) ≈ −0.686`。在这组样本里，改对时间的即时奖励为正，B 这轮的最终优势仍是负的。它比 B 最后直接报完成压得轻。相邻两轮的总优势相减正好等于前一轮的即时奖励。 [Eq. 11、Table B1](https://arxiv.org/pdf/2609.27532v4#page=18)

<figure class="figure" id="procredit-figure-2">
<img src="/lib/papers/procredit/figure-2.webp" alt="左侧重跑检查记录状态变化。中上方比较整条尝试，中下方从当前回合累计，两个优势在右侧相加。" width="2100" height="1061" loading="lazy" decoding="async">
<figcaption>左侧重跑检查记录状态变化。中上方比较整条尝试，中下方从当前回合累计，两个优势在右侧相加。 <a href="https://arxiv.org/pdf/2609.27532v4#page=4">Ma et al.，Figure 2</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

<details><summary>查看 A、B、C 全部 11 轮的原始计算表（Table B1）</summary>

<figure class="figure" id="procredit-table-b1">
<img src="/lib/papers/procredit/table-b1.webp" alt="三次示例共 11 轮。C 的末轮即时进度奖励为零，累计回报仍含终局成功的 1 分。" width="2249" height="925" loading="lazy" decoding="async">
<figcaption>三次示例共 11 轮。C 的末轮即时进度奖励为零，累计回报仍含终局成功的 1 分。 <a href="https://arxiv.org/pdf/2609.27532v4#page=18">Ma et al.，Table B1</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

</details>

### 3.3 奖励如何和 token 对齐，模型怎么更新

公开实现为每轮记下最后一个模型 token 的位置，把该轮奖励写到这个位置。终局奖励加在末轮。估计器按轮次从后往前累加，再把算好的总优势铺到这轮所有模型生成的 token。模型生成的动作代码参与损失，插入聊天历史的工具输出只作为后续上下文。PPO/GRPO 会对每个生成 token 计算「当前模型给的概率 ÷ 采样时的旧概率」，用这个比值和裁剪后的比值分别乘优势，最大化两者中较小的值。裁剪范围是 `1 ± 0.2`，配置里没有 KL 和熵项。最后按有效生成 token 取平均，所以较长的回合会进更多项。 [Eq. 2、Table I1](https://arxiv.org/pdf/2609.27532v4#page=24) · [轮次回报与 token 对齐](https://github.com/MBJinX/ProCredit/blob/3278ef45098b75a217abae4e500c610ae39bf44e/verl/recipe/appworld_tool/aw_gigpo.py#L377-L488)

训练入口显式设 `keep`、`task`、`mean_norm`、`γ=1`，保留末轮进度，按同题分组，对逐轮回报只减均值。本文用公开奖励函数和优势估计器重算了附录三条示例轨迹。开源入口是小规模的训练示例，默认每步一道任务、两次尝试、五步更新、8192 token 上下文。公开版沿用 verl 的 `vanilla` 实现，其中对负优势还设有 `clip_ratio_c = 3.0` 的额外裁剪，论文的 Eq. 2 写的是标准裁剪公式。 [训练入口](https://github.com/MBJinX/ProCredit/blob/3278ef45098b75a217abae4e500c610ae39bf44e/scripts/train.py#L61-L109) · [verl 损失实现](https://github.com/MBJinX/ProCredit/blob/3278ef45098b75a217abae4e500c610ae39bf44e/verl/verl/trainer/ppo/core_algos.py#L1313-L1362) · [Eq. 2、Table I1](https://arxiv.org/pdf/2609.27532v4#page=24)

## 4. Experiments　同样的进度分，逐轮分配有用吗

**同一条轨迹保持同一个 `S`，加上逐轮项，4B 的 Test-Normal 整题通过率从 65.40% 到 71.53%。** AppWorld 上从 Qwen3.5-4B、9B、35B-A3B 基座直接做在线 RL。训练 90 道题，开发集 57 道。每步 25 题、每题 8 条 rollout，共 50 步。每条最多 50 轮，每轮最多 2048 token，每次运行用 4–8 张 GPU。主表的 RL 数字为三个训练 run 的均值和标准差。SFT 是另列的一条基线。 [§4.1、Table 1、Table I1](https://arxiv.org/pdf/2609.27532v4#page=7)

Test-Normal 有 168 题，Test-Challenge 有 417 题，后者包含训练没见过的应用。**TGC** 是最终通过全部必需检查的任务占比，**SGC** 是一个场景下所属任务全过才算成功的场景占比。闹钟 B 完成 `2/3` 只影响训练，做最终评测时整题仍算失败。4B 的 Normal TGC，普通 GRPO 是 66.32%，终局奖励基线中最高的是 DAPO 的 67.46%。35B 的 Normal TGC 上，逐轮版 78.65% 与 token 版 78.47% 接近。该列的 SGC 则是逐轮版 59.60%、DAPO 61.23%、token 版 61.61%，要一起看各自的波动。 [Table 1](https://arxiv.org/pdf/2609.27532v4#page=7) · [Table 3](https://arxiv.org/pdf/2609.27532v4#page=9)

<figure class="figure" id="procredit-table-3">
<img src="/lib/papers/procredit/table-3.webp" alt="上半表比较优势发给整条轨迹、状态组、token 或回合。下半表给 GiGPO 和 ProCredit (turn) 的累计回报加了折扣。" width="2263" height="881" loading="lazy" decoding="async">
<figcaption>上半表比较优势发给整条轨迹、状态组、token 或回合。下半表给 GiGPO 和 ProCredit (turn) 的累计回报加了折扣。 <a href="https://arxiv.org/pdf/2609.27532v4#page=9">Ma et al.，Table 3</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

把同一轮的奖励按 token 位置线性摊开，4B 的 TGC 降到 **63.19%**。这个变体只按位置重新分配已有回报，环境仍然只在轮末检查。另一项对照把逐轮回报改成 `γ = 0.95`，35B 的 TGC 从 **78.65% 降到 65.13%**。因为终局成功也会折扣，离成功还有十轮时，终局的 1 分对当前轮只值 `0.95¹⁰ ≈ 0.60`。作者测到折扣版交互更短，损失更多落在中难题上。 [§4.3、Table 3、Appendix C–D](https://arxiv.org/pdf/2609.27532v4#page=19)

<details><summary>查看完整 AppWorld 主表与 ToolSandbox 复验</summary>

<figure class="figure" id="procredit-table-1">
<img src="/lib/papers/procredit/table-1.webp" alt="AppWorld 两个测试集的完整结果。加减号后是三次训练的标准差。" width="2253" height="2192" loading="lazy" decoding="async">
<figcaption>AppWorld 两个测试集的完整结果。加减号后是三次训练的标准差。 <a href="https://arxiv.org/pdf/2609.27532v4#page=7">Ma et al.，Table 1</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

ToolSandbox 用里程碑检查工具行为。作者从 101 题取 52 道训练、21 道评测，排除基座都做对的题和里程碑少于两个的题。每步 16 题、每题 8 条 rollout，35 步，每条最多 30 轮。三个模型的提升方向一致，35B 从 GRPO 的 89.9% 到 92.3%。只测了筛选后的 21 道题。 [§4.1–4.2、Table I1](https://arxiv.org/pdf/2609.27532v4#page=8)

<figure class="figure" id="procredit-table-2">
<img src="/lib/papers/procredit/table-2.webp" alt="ToolSandbox 的三个模型规格，保留原表的平均值与标准差。" width="1022" height="317" loading="lazy" decoding="async">
<figcaption>ToolSandbox 的三个模型规格，保留原表的平均值与标准差。 <a href="https://arxiv.org/pdf/2609.27532v4#page=8">Ma et al.，Table 2</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

</details>

## 5. Discussion　什么时候能给全败组提供信号

**同组都失败时，只有验收能读出差异，训练才有分差。** 论文里 4B 有 **54.9%** 的全败组出现可区分的最终进展，9B 是 **38.6%**。Figure 3 右图里，全败组到了后半程，GRPO-Φ 和 ProCredit 都好于普通 GRPO，两个进度方法彼此很接近。左图看混合组里的失败尝试，ProCredit 中后程继续维持较高的完成度。即使组内最终进度一样，只要中途通过比例发生过变化，逐轮项仍可能有差异。如果所有尝试每一轮的进度都为零，最终也都失败，两项优势就都没有信号。 [§4.4、Figure 3](https://arxiv.org/pdf/2609.27532v4#page=10)

<figure class="figure" id="procredit-figure-3">
<img src="/lib/papers/procredit/figure-3.webp" alt="两图只看 4B 的失败轨迹。左边的组里还有成功尝试，右边整组都失败。" width="2157" height="819" loading="lazy" decoding="async">
<figcaption>两图只看 4B 的失败轨迹。左边的组里还有成功尝试，右边整组都失败。 <a href="https://arxiv.org/pdf/2609.27532v4#page=10">Ma et al.，Figure 3</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></figcaption>
</figure>

每轮跑检查会占执行时间。Appendix E 按累计训练时间比较 4B 的开发集分数。每次用四张 GPU，时长扣除初始化、停机和开发集评估。六小时取各 run 最近一个已评估检查点，ProCredit 的开发集成功率是 **70.39%**，GRPO-Φ 是 **64.55%**，GRPO 是 **61.99%**。 [Appendix E、Figure E2](https://arxiv.org/pdf/2609.27532v4#page=22)

套到 PPTX agent 上，可以在每次重渲染后查同一组可复跑的条件，例如指定页有没有超出画布，目标对象还在不在，文字是否保持可编辑。修好溢出而删掉必要对象，会有一项加分、一项扣分。连续两次渲染检查都没有修改文件时，二者会共享后续修复的回报，即使其中一次只是重复检查。要在 PPTX 上验证它，可以固定判分器和轨迹分，比较是否额外给每轮加优势。这个 PPTX 例子是应用设想。 [Eq. 11、§5](https://arxiv.org/pdf/2609.27532v4#page=11)

## 6. Conclusion　同一种进度，可以有不同的训练目标

**ProCredit 能学到的过程差异，取决于验收检查在哪一轮变了。** 如果三个检查都在最后一轮同时通过，无折扣的回报在此前各轮相同，逐轮项无法区分这些动作。等权检查还可能掩盖相互抵消的变化。终点进度保留在 `S` 里，成功轨迹依然比失败轨迹分高。论文对最优策略集合保持不变的证明要求允许必然成功的策略存在。遇到成功概率与部分完成程度需要权衡的环境，`S` 会将两者一起优化。 [§5、Appendix G–H](https://arxiv.org/pdf/2609.27532v4#page=23)

前一篇 Neso 沿用了逐轮测执行状态的思路，机械臂进度来自接触、抬升和放置条件。Neso 的逐轮修正还会除以带下限的标准差，损失按轨迹等权汇总。第三阶段撤掉逐轮项，并把整条轨迹的最终进度换成峰值进度。ProCredit 的主方案在整个训练期间都用最终净进展和逐轮去均值。 [ProCredit Eq. 5–10](https://arxiv.org/pdf/2609.27532v4#page=6) · [Neso §2.1–2.3、Appendix C](https://arxiv.org/pdf/2612.02557v1#page=5)
