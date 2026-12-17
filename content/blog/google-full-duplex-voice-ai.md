---
title: '谷歌全双工AI能插话反驳，纯语音每分钟0.09美元'
linkTitle: '谷歌全双工语音AI'
date: 2026-12-17
lastmod: 2026-12-17
description: >-
  谷歌推出全双工语音模型Gemini Live Duplex 1，支持插话反驳与实时看图，纯语音API定价每分钟0.09美元。
author: '深圳砖工'
categories: ['折腾记录']
tags: ['Google', 'Gemini Live Duplex 1', '全双工语音', '语音AI', 'API定价', 'Gemini Live 1']
search_keywords: ['谷歌全双工AI', 'Gemini Live Duplex', 'Gemini Live 1', '全双工语音模型', 'Google语音AI定价', '实时语音交互', 'Google AI Studio']
image: '/images/google-full-duplex-voice-ai/0d2af8d45162df13.webp'
---

![封面](/images/google-full-duplex-voice-ai/0d2af8d45162df13.webp)

*谷歌全双工AI能插话反驳，纯语音每分钟0.09美元*

当地时间12月16日，谷歌推出全双工语音模型Gemini Live Duplex 1与主要面向大规模商业应用的Gemini Live 1。此前语音AI大多采用轮流对话，用户随口说一句“嗯”就可能打断回复，而Gemini Live Duplex 1支持边看画面边听边插话。

这组发布直接涉及实时语音交互的体验上限与调用成本。据[凤凰网科技](https://tech.ifeng.com/c/8yv2CvCVUAw)报道，两款模型均已登陆Google AI Studio，且谷歌已公布Gemini Live Duplex 1的API定价。

## 从轮流接话到边看边插嘴，交互到底变了什么 {#section-1}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/e6b5500e58acec40.webp" alt="从轮流接话到边看边插嘴，交互到底变了什么"><figcaption>图注：从轮流接话到边看边插嘴，交互到底变了什么</figcaption></figure>

传统实时语音助手即便响应很快，本质上仍是回合制。谷歌介绍，在这种机制下，当AI正在回答问题时，用户只要随口回一句“嗯”或“知道了”，系统就可能判定为新输入并中断当前回答。

Gemini Live Duplex 1把交互改成了全双工模式。用户在AI讲话期间作出简短回应时，AI不会中断原有表达；反过来，在用户讲话过程中，AI也能发出简短回应或笑声表示自己在倾听。

更关键的变化在于主动介入能力。据谷歌披露，该模型甚至可以在对话中主动插话，指出用户的错误，或在辩论过程中提出反对意见。

在获得用户授权后，它还能在讲话的同时持续观察摄像头或屏幕画面，并根据画面变化实时调整回复。谷歌官网展示的“你画我猜”演示视频里，用户在白板上陆续画出船体、船帆和骷髅图案，模型在交谈过程中同步根据新增线索修正判断，最终认出画的是海盗船。

这段“你画我猜”属于谷歌官方发布的单次演示视频，日常连续对话中的误插话率与画面识别稳定性，仍有待后续实测验证。

## 同场发了两款模型，适用场景却不一样 {#section-2}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/4b642299f8efc0d2.webp" alt="同场发了两款模型，适用场景却不一样"><figcaption>图注：同场发了两款模型，适用场景却不一样</figcaption></figure>

除了主打全双工的Gemini Live Duplex 1，谷歌同一天还推出了Gemini Live 1。两款模型虽然都支持超过2000种预设音色，但适用范围并不相同。

Gemini Live Duplex 1目前**主要针对英语进行优化**，更偏向英文实时多模态交互场景。Gemini Live 1则主要面向大规模商业应用，支持70多种语言，适配跨语种业务的范围更广。

在终端落地节奏上，两款模型也拉开了差距。目前两者都已进入Google AI Studio供开发者调用，但面向普通用户的Gemini移动应用，报道明确提到将陆续推送的是Gemini Live 1。

Gemini Live 1还多了一项后台续跑能力。它支持在语音对话过程中同时处理多项任务，即使用户挂断通话，AI也可以继续完成此前交代的工作。

至于性能排位，谷歌介绍，在第三方AI评测机构Artificial Analysis的语音对话模型综合指数中，Gemini Live Duplex 1位列第一，Gemini Live 1位列第三。这一排名出自谷歌引述，具体评测集构成与语言权重在报道中未展开说明。

## 每分钟0.09美元起，还有一笔账没算进去 {#section-3}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/1efa48edeb98a46d.webp" alt="每分钟0.09美元起，还有一笔账没算进去"><figcaption>图注：每分钟0.09美元起，还有一笔账没算进去</figcaption></figure>

对开发者而言，决定能否上线的核心指标之一是调用成本。根据谷歌官方定价页面，Gemini Live Duplex 1的开发者API提供免费和付费两种使用方式。

在付费版中，**纯语音通话每分钟收费0.09美元**，开启视频后每分钟收费0.105美元。单看每分钟的差价，开启视频比纯语音多出0.015美元（0.105-0.09=0.015）。

按60分钟连续通话换算，纯语音每小时费用为5.4美元（0.09×60），开启视频每小时则为6.3美元（0.105×60）。如果业务场景需要持续开着摄像头或共享屏幕，单位时间的基础通话成本会相应抬高。

更需要算清的是计费说明后半句的附加项。谷歌官方定价页面注明，后台推理及工具调用产生的Token费用另行计算。

这意味着0.09美元或0.105美元只是音视频通道的时长计费，一旦模型在通话中触发后台推理或工具调用，实际账单会高于单纯按分钟乘算的结果。报道中未披露Gemini Live 1的具体API单价，也未说明免费版的使用额度上限。

## 落地前先看清这几个限制条件 {#section-4}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/d8f30d675d8a2986.webp" alt="落地前先看清这几个限制条件"><figcaption>图注：落地前先看清这几个限制条件</figcaption></figure>

如果业务面向中文或多语种场景，支持70多种语言、且能在挂断通话后继续执行任务的Gemini Live 1更贴近常规商业需求，但其具体API费率仍有待官方页面进一步确认。

如果团队想评估全双工插话与实时看图能力，可以先在Google AI Studio测试Gemini Live Duplex 1的免费额度。在进入正式生产前，至少需要验证两个具体条件：非英语语境下的语音识别与插话表现如何，以及叠加后台推理和工具调用Token后的单通对话总成本处于什么水平。

---

### 关于作者 {#section-5}

**深圳砖工（Brick Worker）**
持续折腾 AI、数据库、硬件评测与技术可视化，用工程视角拆解行业动态。

*   **微信公众号**：深圳砖工
*   **B 站**：[深圳砖工的 B 站空间](https://space.bilibili.com/1064646720)
*   **知乎**：[深圳砖工](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**：[linhong-cn](https://github.com/linhong-cn)
*   **个人主页**：[linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/google-full-duplex-voice-ai/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
