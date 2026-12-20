---
title: 'ChatGPT新增实时视频对话，免费版到底少了什么'
linkTitle: 'ChatGPT新增实时视频对'
date: 2026-12-21
lastmod: 2026-12-21
description: >-
  OpenAI 推出 GPTLive1.2，将语音对话扩展至全双工视频。但官方同时提示，该模型在实时视频中仍会漏掉快速动作或看错小字，有时还会误判操作步骤；而免费方案默认切换的则是另一版本，未列入实时视频与屏幕共享支持名单
author: '深圳砖工'
categories: ['折腾记录']
tags: ['ChatGPT', 'real-time video', 'free tier', 'GPTLive12', '全双工视频']
search_keywords: ['ChatGPT新增实时视频对话，免费版到底少了什么', 'ChatGPT Adds Real-Time Video Chat: What Free Users Miss']
image: '/images/chatgpt-realtime-video-chat-free-tier-limitations/3c6575fd9a7bf0a5.webp'
---

![封面](/images/chatgpt-realtime-video-chat-free-tier-limitations/3c6575fd9a7bf0a5.webp)

![深圳砖工动态签名](/images/chatgpt-realtime-video-chat-free-tier-limitations/8fc8f497bf312472.gif)

# ChatGPT新增实时视频对话，免费版到底少了什么

OpenAI 推出 GPT-Live-1.2，将语音对话扩展至全双工视频。但官方同时提示，该模型在实时视频中仍会漏掉快速动作或看错小字，有时还会误判操作步骤；而免费方案默认切换的则是另一版本，未列入实时视频与屏幕共享支持名单。

## 从只听只说到边看边聊，操作流程改了哪几步 {#section-1}

![图注：从只听只说到边看边聊，操作流程改了哪几步](/images/chatgpt-realtime-video-chat-free-tier-limitations/b7448c0fb6280e43.webp)

早期的 GPT-Live-1 采用全双工音频架构，只解决同时听和说的问题。GPT-Live-1.2 将这一架构延伸到视频输入，让模型在接收语音的同时连续处理画面帧。

在 ChatGPT 中进行语音对话时，模型会持续读取来自手机摄像头或共享屏幕的视频帧。它一边自行判断何时开口接话，一边把需要更深度推理的任务转交给 OpenAI 的前沿模型处理。

实际启用这项能力不需要复杂的设置。在 iOS 或 Android 版 ChatGPT 应用里发起语音对话后，点击右上角的视频图标即可打开实时视频；如果需要让模型看懂手机页面，则在语音界面打开“+”菜单并选择“共享屏幕”。

打开画面后，对话重点从纯口述转向了即时视觉反馈。用户可以将镜头对准正在组装的家具、漏气的轮胎或出现故障的洗碗机，让模型一步步提示操作；在旅行途中也可以直接对着餐厅菜单、路牌或博物馆说明牌提问，省去先拍照再打字的步骤。

除了实体环境，屏幕共享功能把交互延伸到了手机操作内部。当用户填写车险表格、摸索新应用界面、调整陌生的手机设置，或者滚动浏览菜单寻找素食菜品时，模型都能顺着当前屏幕显示的内容实时给出指引。

伴随新架构上线，OpenAI 还在 ChatGPT 中新增了 15 种语音，覆盖英国、印度、澳大利亚和爱尔兰口音的英语，以及埃及阿拉伯语、普通话、西班牙语（西班牙）和土耳其语。至此，ChatGPT 内置的语音总数达到 11 种语言的 **41 种**，官方称其在多种语言中的口音比此前更加稳定自然。

## 跑分领先和开发参数背后，实测边界在哪里 {#section-2}

![图注：跑分领先和开发参数背后，实测边界在哪里](/images/chatgpt-realtime-video-chat-free-tier-limitations/3e6b2e1ae4565d8c.webp)

对于模型能力的提升，OpenAI 给出了两项总体评测结论。在视频维度上，GPT-Live-1.2 在 5 项视频基准测试中的 4 项上得分高于或持平其评测的所有其他模型；在语音维度上，它在 5 项语音基准测试中的 4 项上得分高于所有对比模型。

不过，目前公开的公告摘录仅展示了汇总结论与评测脚注，并未列出完整的分数对比表。从脚注披露的细节来看，视频流式评测包括 ProactiveVideoQA、Charades 和 RepCount-A，均遵循 Thinking Machines Lab 所述的流式评测规程；另一项 AV-SpeakerBench 则是将指令、问题与备选答案合成为语音后，连同原始音频一并流式传输给模型。

在对比竞品时，不同模型的公开口径并不一致。OpenAI 通过 Gemini Live API 评测了 Gemini Live Duplex 1，测试条件为默认系统指令并将思考级别设为“中”；而 Gemini 4 Live 仅公布了 ProactiveVideoQA 中 WEB+EGO 子集的成绩，在同一子集上，GPT-Live-1.2 拿到了 **50.7%** 的得分。

语音评测则参考了 Artificial Analysis 和 τ-bench 公布的数据，并由 OpenAI 进行了补充测试。其中 τ-Entity（pass³）的通过门槛较为严格，模型必须在全部三种音频条件下都能准确识别姓名、电子邮件地址或其他细节，才算完成该项任务。

除了面向消费端的 ChatGPT，OpenAI API 也同步开放了 GPT-Live-1.2 的全双工视频能力，并新增 10 种覆盖土耳其语、普通话、西班牙语、韩语、埃及阿拉伯语和印度英语的 API 语音，使开发者可选的 API 语音总数达到 **40 种**。

针对实际业务中的对话节奏问题，API 新增了 `speech_eagerness` 参数。开发者调高该参数，可以让智能体更快接话，适合节奏明快的日常闲聊；调低该参数，则能为语言学习者留出足够的停顿时间，避免话没说完就被打断。在具体落地场景上，开发者可以借此搭建引导用户连接路由器线缆并排查屏幕报错的客服智能体，也可以构建能实时跟进用户修改设计或创建仪表盘的软件助手。

## 摄像头权限怎么管，实时视频又会卡在哪些地方 {#section-3}

![图注：摄像头权限怎么管，实时视频又会卡在哪些地方](/images/chatgpt-realtime-video-chat-free-tier-limitations/a8291539a5c7e96b.webp)

面对实时视频可能带来的隐私顾虑，OpenAI 在说明中划定了明确的触发边界——只有在用户主动开启实时视频、就身边事物提问时，摄像头才会启用，用户始终控制着 ChatGPT 能看到的内容。

硬件权限之外，模型本身的视觉识别准确率存在明确上限。OpenAI 在公告末尾专门提示，使用实时视频时模型仍可能出错，比如漏掉快速的动作、看错较小的文字，甚至误称用户已经完成了某个实际上被跳过的步骤。

这意味着，在更换轮胎、排查家电故障或核对保险单据上的细小条款时，模型给出的“下一步”或“已完成”判断只能作为参考，不能替代用户自己的目视核对。尤其是动作幅度较快、光线复杂或字号偏小的场景，漏检和误判的概率会直接影响指导结果。

在音频抗噪与对话管理方面，GPT-Live-1.2 的改进则相对具体。OpenAI 表示，新模型在嘈杂环境中能够区分不同的说话人，持续追踪谁说了什么，并识别出自己何时被用户叫到，从而减少被周围旁人交谈或背景人声误触发的情况。

安全防护也随着视频输入同步调整。OpenAI 扩充了音频安全评测的范围，覆盖日常对话中的敏感话题以及青少年互动场景；在视频侧则增加了针对视频输入的安全训练，并利用实拍与合成视频素材搭建了新的评测集，由内部红队测试模型应对画面可见风险的能力。

从其公布的对比趋势看，GPT-Live-1.2 在大多数音频安全评测中的表现优于 GPT-Live-1.1，在视频安全评测中优于此前的高级语音模式；而面向免费用户的轻量版本 GPT-Live-1.2 Quip，其安全表现与 GPT-Live-1.1 Quip 大体相当。

## 免费版与付费版拆成两套模型，不同用户该怎么选 {#section-4}

![图注：免费版与付费版拆成两套模型，不同用户该怎么选](/images/chatgpt-realtime-video-chat-free-tier-limitations/a1da11f8dff6cf6f.webp)

虽然这次更新覆盖了全线账号，但不同订阅层级拿到手的并不是同一套能力。Plus、Pro、Business 和 Enterprise 用户的默认语音模型已切换为 GPT-Live-1.2，覆盖 ChatGPT、Codex 以及与 dot 的语音通话，同时在 iOS 和 Android 版 ChatGPT 应用中完整解锁了实时视频与屏幕共享。

Free 和 Go 用户在 ChatGPT 和 Codex 中默认的则是另一款模型：GPT-Live-1.2 Quip。OpenAI 说明，Quip 在智能程度、音频感知和指令遵循方面优于上一代的 GPT-Live-1.1，但在列出实时视频和屏幕共享的可用范围时，名单里只出现了 Plus、Pro、Business 和 Enterprise 四个付费层级。

从公开资料来看，Free 和 Go 用户无法在手机端直接开启实时视频与屏幕共享，公告也未说明 Quip 与完整版在具体响应延迟、配额限制或复杂推理转交频率上的量化差异。对免费用户而言，这次更新带来的主要变化是语音交互更连贯、口音和抗噪更自然，还达不到“边看边聊”的程度。

对于正在评估是否升级或接入的用户，使用场景直接决定了选择路径。如果日常需求停留在纯语音问答、外语口语练习或听写记录，免费账号自动升级后的 GPT-Live-1.2 Quip 已经覆盖了基础音频改进；如果经常需要边看实物边排查故障、出国看菜单路牌，或者需要共享手机屏幕协助处理表单和软件设置，则必须使用付费订阅账号。

至于开发者和企业团队，API 端已经完整开放了全双工视频与 `speech_eagerness` 控制参数，适合用来搭建路由器安装指导、软件新手引导等需要结合画面与语音的客服智能体，但上线前仍需针对小字识别和步骤跳跃风险设计人工确认或容错机制。

## 深圳砖工点评 {#section-5}

GPT-Live-1.2 把原本依赖“拍照上传再语音追问”的多模态交互，压缩进了连续的音视频流中。对 Plus 及以上订阅用户而言，这一变化在户外翻译路牌、对着设备排查故障或共享屏幕填表时，确实省去了反复截图和口述上下文的操作步骤；对开发者来说，全双工视频与 `speech_eagerness` 参数也为控制语音智能体的插话时机、引导硬件安装与屏幕排错提供了现成能力。但从仅公布的 **50.7%** 子集得分，以及官方明确承认的漏动作、看错小字和误判步骤来看，这项能力目前更适合做即时辅助，涉及表单金额、零件装配或代码核对等高风险环节，仍需人工把关。

> 参考来源：[OpenAI 英文公告](https://openai.com/index/introducing-gpt-live-1-2) / [OpenAI 中文公告](https://openai.com/zh-Hans-CN/index/introducing-gpt-live-1-2/)

---

### 关于作者 {#section-6}

**深圳砖工（Brick Worker）**
持续折腾 AI、数据库、硬件评测与技术可视化，用工程视角拆解行业动态。

*   **微信公众号**：深圳砖工
*   **B 站**：[深圳砖工的 B 站空间](https://space.bilibili.com/1064646720)
*   **知乎**：[深圳砖工](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**：[linhong-cn](https://github.com/linhong-cn)
*   **个人主页**：[linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/chatgpt-realtime-video-chat-free-tier-limitations/c1d8225cfc443550.png" alt="作者二维码" width="200" />

> 如果觉得这篇有启发，欢迎 **点赞、在看、转发**，或者在评论区留下你的看法。
