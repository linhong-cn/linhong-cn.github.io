---
title: '马斯克五折推 Grok 5，长文本三倍收费在后头'
linkTitle: '马斯克五折推 Grok 5，'
date: 2027-01-01
lastmod: 2027-01-01
description: >-
  测试期直接打出 5 折牌，可优惠一结束长上下文就要按标准价三倍计费，眼下普通团队连试用门禁都进不去。 2027 年刚开年，马斯克旗下公司接连抛出两个大动作。SpaceX 正式发布 Grok 5 Beta，同一天，特斯拉也
author: '深圳砖工'
categories: ['折腾记录']
tags: ['Grok 5', 'Elon Musk', 'AI Pricing', 'Long Context', 'xAI', 'Grok5']
search_keywords: ['马斯克五折推 Grok 5，长文本三倍收费在后头', 'Musk Offers Grok 5 at Half Price, Triple Fees for Long Context Later']
image: '/images/musk-grok-5-half-price-long-context-triple-fee/6daa972563b2458f.webp'
---

![封面](/images/musk-grok-5-half-price-long-context-triple-fee/6daa972563b2458f.webp)

![深圳砖工动态签名](/images/musk-grok-5-half-price-long-context-triple-fee/688a1cb7018de9b4.gif)

# 马斯克五折推 Grok 5，长文本三倍收费在后头

测试期直接打出 5 折牌，可优惠一结束长上下文就要按标准价三倍计费，眼下普通团队连试用门禁都进不去。

## 刚停掉对手模型，开年就端出半价新底座 {#section-1}

![图注：1.8万亿参数，11天完成预训练](/images/musk-grok-5-half-price-long-context-triple-fee/ae62d8b9eee6534c.webp)

2027 年刚开年，马斯克旗下公司接连抛出两个大动作。SpaceX 正式发布 Grok 5 Beta，同一天，特斯拉也放出了第三代 Optimus 人形机器人的最新演示。

演示画面里的 Optimus 已经能自主踢足球，还能协作搬运沙发。据特斯拉介绍，这套动作全程依靠自身摄像头和 AI 算力完成，没有人工遥控介入。

![图源：爱范儿｜马斯克发文披露 3.6T 模型训练进度](/images/musk-grok-5-half-price-long-context-triple-fee/2c561ab5a81ef659.jpg)

比机器人演示更有火药味的，是发布前一天刚闹出的权限风波。当时有媒体曝出 SpaceX 工程师秘密利用 Claude 训练 Grok，直接引发了访问权限纠纷。

马斯克随后公开回应，称是自己主动暂停了 SpaceX 和特斯拉对 Claude 的使用，双方很快便解决了争议。在他看来，**Grok 通往第一的道路已经清晰可见**。

从官方披露的参数看，Grok 5 拥有 1.8 万亿参数，训练吞吐量高达 100 万亿 Token。Token 就是大模型切分文本的最小计算与计费块，喂进这么多数据，SpaceX 动用了 22 万张 NVIDIA GPU，仅用 11 天就跑完了基础模型预训练。

更值得留意的信号藏在研发排期里。马斯克透露，另一款 3.6 万亿参数的循环式模型训练进度已达 35%，预计整个预训练只需 18 天，但详细评测成绩与具体发布时间均未公布。

## 报价砍半不是做慈善，真正想抢的是代码预算 {#section-2}

![图注：编程任务成本降幅约73%](/images/musk-grok-5-half-price-long-context-triple-fee/7fd7e55009cd02df.webp)

把火箭公司、电动车企和大模型团队整合到一起后，马斯克首先挥向市场的刀是价格。Grok 5 标准 API 定价为每百万 Token 输入 2 美元、输出 6 美元、缓存 0.2 美元，Beta 测试期间直接打 5 折，并提供更高的使用额度。

单看字面单价，开发者未必有直观体感。放到真实工程任务里，各家模型的成本差距立刻拉开：智能体反复调用工具、试错重跑，每一次循环都在烧钱。

按 SpaceX 公布的成本数据，在 CodeBench 4.1 编程测试中，Claude Opus 5.6 平均完成一项任务要花 15.62 美元。Grok 5 Beta 只要**4.27 美元**，成本降幅约 73%。

换到考察专业知识工作的 AA Briefcase 评测，落差同样刺眼。Grok 5 Beta 单项任务花费 7.93 美元，GPT-6.3 Astra 需要 17.58 美元，Claude Fable 5.2 则高达 59.95 美元。

即便在得分打平的场景，价格牌依然有效。在 OfficeQA Pro V2 评测中，Grok 5 与 Gemini 4 Neon 同样拿到 78.9% 的成绩，但前者单次任务成本为 3.13 美元，后者约为 5 美元。

低价背后不是赔本硬扛，而是底层算力架构的硬改造。Grok 5 的 1.8 万亿参数，反而比上一代 Grok 4.7 的 2.1 万亿更小；它改用循环式 Transformer 架构，让部分网络层重复参与计算，用计算深度换取参数体积的精简。

SpaceX 还用 C++ 重写了训练技术栈、强化学习系统与推理引擎。据官方介绍，新推理系统让单张 GPU 服务的 Token 数量增至 5 倍，训练数据处理速度增至 10 倍，多数监督微调实验不到 30 分钟就能跑完全规模训练。

**测试期的 5 折只是敲门砖，真正的算盘打在规模化之后。**

价目表末尾藏着一条硬约束：Beta 测试结束后，不仅半价优惠收回，100 万 Token 的长上下文还将按标准价格的三倍收费。对于习惯把整套代码库塞进对话窗口的团队，后期扩量时的真实开销必须提前算清。

## 工程题能拿高分，复杂推理还差对手一大截 {#section-3}

![图注：火箭GNC考题得分94.8%](/images/musk-grok-5-half-price-long-context-triple-fee/53aaaecf38b33a31.webp)

脱离自家定价体系，把 Grok 5 拉进第三方考场，成绩单呈现出明显的“偏科”特征。

在 Artificial Analysis 综合能力评测中，Grok 5 从上一代的 34 分跃升至 60 分。这个分数已经紧咬 GPT-6.3 Astra 的 61 分与 Gemini 4 Neon 的 59 分，但距离 Claude Opus 5.6 的 65 分仍有差距。

![图源：爱范儿｜Grok 5](/images/musk-grok-5-half-price-long-context-triple-fee/1d06faf9ea070441.jpg)

真正让竞争对手坐不住的，是它接手具体工程活的能力。在 SWE-Marathon v1.2 编程测试中，Grok 5 拿到 85%，超过 GPT-6.3 Astra 的 81.7%；在 APEX-Agents 评测中也以 84% 压过 Gemini 4 Neon 的 82.9%。

更核心的底牌来自马斯克自家的工厂和发射场。SpaceX 拿出可重复使用火箭的制导、导航与控制（GNC）真实考题，在高推理强度下，Grok 5 拿到**94.8%**的高分，平均输出约 12.2 万个 Token；而上一代 Grok 4.7 仅得 33.1%，输出却高达 19.1 万个 Token。

算下来，新一代模型用更少的输出，解决了更多的真实工程题。这种来自 20 多个专业工程团队的真实训练环境，伴随 xAI 并入 SpaceX，成了外部竞争对手短期买不到的内部教材。

特斯拉也贡献了汽车与机器人嵌入式开发考卷 TeslaBench。模型需要在庞大生产代码库中改写代码，理解机械、电气与物理约束并过实时车辆仿真测试，Grok 5 拿下 85.3%，超过 Claude Opus 5.6 的 82.7% 和 GPT-6.3 Astra 的 82%。

然而一旦离开工程实操，短板立刻暴露。在侧重复杂知识与深度推理的 HLE-Diamond 评测中，Grok 5 只拿到 60.2%，与 Claude Opus 5.6 的 75.9% 仍有明显差距。

官方通稿在关键交付信息上也留了不少空白。3.6 万亿参数模型尚无实测跑分，生物风险与网络安全等高风险领域的独立评估细节要等后续模型卡才披露，第三代 Optimus 的演示也只字未提量产时间、售价与故障率。

## 调动 350 个帮手干活，中小团队眼下该盯紧什么 {#section-4}

![图注：Beta企业申请制，长文本三倍计费](/images/musk-grok-5-half-price-long-context-triple-fee/4bf9a604226c7a7f.webp)

过去看 AI 写代码，演示画面多半是俄罗斯方块或复刻网页。这一次，SpaceX 让 Grok 5 调度超过 350 个智能体，结合城市蓝图、NOAA 海底地形与潮汐数据，以及 1.1 万家商户位置，直接搭出了可游玩的旧金山赛车游戏。

配套落地的还有一套支持 3 大桌面系统的终端工具。在 Linux 测试环境下，该终端 24.5 毫秒就能拉起 Shell，搜索 20 万行历史记录只需 121 毫秒；自家多智能体工具 Grok Bot 的单轮交互速度也提升了 25% 至 40%，首条回复响应速度提升约 60%。

对一线开发者而言，工作流的变化已经很具体：AI 正在从“给一句提示词吐一段代码”，变成“由一个统筹智能体调度上百个子代理持续跑完长任务”，人可以少做些盯梢的监工活。

不过，中小团队和个人开发者眼下切忌盲目切换底座。真要把 Grok 5 拉进生产环境，先得盯紧眼前的接入卡点：目前 Beta 测试实行企业申请制，需要联系客户团队获取权限，没有大客户通道的小团队短期内未必能顺利接入。

就算拿到了测试资格，长文本的真实成本也得用自家业务日志重新核算。如果团队习惯把整个项目代码或长篇技术文档塞进 100 万 Token 窗口，必须按 Beta 结束后三倍计费的标准来测算月度开销，避免被测试期的半价误导。

在模型选型上，按任务拆解分工比一刀切替换更稳妥。涉及嵌入式修改、多智能体流水线和常规代码修复，Grok 5 具备明显的性价比优势；碰到需要严密逻辑推演或跨学科复杂推理的核心模块，Claude Opus 5.6 依然握有明显身位。

## 深圳砖工点评 {#section-5}

![图注：测试期半价只是免费试吃](/images/musk-grok-5-half-price-long-context-triple-fee/1267dfefdfcd5bfa.webp)

前脚借对手练兵，**后脚五折抢代码预算**。SpaceX 把火箭制导和造车代码库直接搬进训练集，省下了外购高质量工程数据的天价成本，再靠自研推理系统把单卡吞吐拉高 5 倍，才敢在测试期把同类任务报价压到竞品三成左右。

眼下接口还卡在企业申请制门外，**100 万 Token 长文本的三倍加价**正等着优惠期结束兑现。复杂推理仍明显落后于 Claude Opus 5.6，3.6 万亿参数的新模型也只跑到 35% 进度。

测试期半价只是免费试吃，**正价后的长窗口才见真刀**。

> 参考来源：[爱范儿](https://www.ifanr.com/1706080)

> 本文内容基于公开资料借助 AI 辅助整理，经作者复核编辑，仅供参考，不构成投资或决策建议。

---

### 关于作者 {#section-6}

**深圳砖工（Brick Worker）**
坐标深圳的技术折腾者，平时写代码做小工具，顺手把热闹新闻里没说透的账算清楚。

*   **微信公众号**：深圳砖工
*   **B 站**：[深圳砖工的 B 站空间](https://space.bilibili.com/1064646720)
*   **知乎**：[深圳砖工](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**：[linhong-cn](https://github.com/linhong-cn)
*   **个人主页**：[linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/musk-grok-5-half-price-long-context-triple-fee/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
