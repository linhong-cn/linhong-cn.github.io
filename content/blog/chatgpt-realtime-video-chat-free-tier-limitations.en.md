---
title: 'ChatGPT Adds Real-Time Video Chat: What Free Users Miss'
linkTitle: 'ChatGPT Adds Real-Time Video Chat:'
date: 2026-12-21
lastmod: 2026-12-21
description: >-
  ChatGPT Adds Real-Time Video Chat: What Free Users Miss
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['ChatGPT', 'real-time video', 'free tier', 'GPTLive12']
search_keywords: ['ChatGPT Adds Real-Time Video Chat: What Free Users Miss']
image: '/images/chatgpt-realtime-video-chat-free-tier-limitations/3655a092ac65d2ae.webp'
---

![Cover](/images/chatgpt-realtime-video-chat-free-tier-limitations/3655a092ac65d2ae.webp)

![Brick Worker animated signature](/images/chatgpt-realtime-video-chat-free-tier-limitations/47fbf634b12bef9f.gif)

# ChatGPT Adds Real-Time Video Conversations — So What Are You Missing on the Free Tier?

OpenAI has released GPT-Live-1.2, extending voice conversations to full-duplex video. But the company also cautions that the model can still miss fast movements or misread small text in live video, and occasionally misjudge the steps of a procedure. Meanwhile, the free tier switches by default to a different version that is not on the list of models supporting real-time video and screen sharing.

## From Listening and Speaking Only to Watching and Talking: What Changed in the Workflow {#section-1}

![Caption: From listening and speaking only to watching and talking: what changed in the workflow](/images/chatgpt-realtime-video-chat-free-tier-limitations/8a5f6af90318e189.webp)

The earlier GPT-Live-1 used a full-duplex audio architecture that solved only the problem of listening and speaking at the same time. GPT-Live-1.2 extends that architecture to video input, letting the model process video frames continuously while it receives speech.

During a voice conversation in ChatGPT, the model continuously reads video frames from your phone's camera or from a shared screen. It decides on its own when to jump in and speak, while handing off tasks that require deeper reasoning to OpenAI's frontier models.

Enabling the feature requires no complicated setup. In the iOS or Android ChatGPT app, start a voice conversation and tap the video icon in the upper-right corner to turn on live video; if you want the model to see what's on your phone screen, open the "+" menu in the voice interface and choose "Share screen."

Once the camera is on, the conversation shifts from pure verbal description to immediate visual feedback. You can point the camera at furniture you're assembling, a flat tire, or a malfunctioning dishwasher and get step-by-step guidance; while traveling, you can also ask questions directly about a restaurant menu, a street sign, or a museum placard, skipping the step of taking a photo and typing it out.

Beyond the physical world, screen sharing extends the interaction into your phone's own interface. Whether you're filling out a car insurance form, figuring out a new app's layout, adjusting unfamiliar phone settings, or scrolling through a menu looking for a vegetarian dish, the model can give real-time guidance based on what's currently displayed on your screen.

Alongside the new architecture, OpenAI also added 15 new voices to ChatGPT, covering English accents from the UK, India, Australia, and Ireland, as well as Egyptian Arabic, Mandarin Chinese, Spanish (Spain), and Turkish. That brings ChatGPT's built-in voice total to **41 voices across 11 languages**, which the company says deliver more consistent and natural accents across multiple languages than before.

## Behind the Benchmark Leads and Developer Specs, Where Are the Real-World Limits? {#section-2}

![Caption: Behind the benchmark leads and developer specs, where are the real-world limits?](/images/chatgpt-realtime-video-chat-free-tier-limitations/75269c90521b375f.webp)

On the model's capability gains, OpenAI offers two overall evaluation conclusions. On the video side, GPT-Live-1.2 scored higher than or on par with every other model it evaluated on 4 of 5 video benchmarks; on the speech side, it scored higher than all comparison models on 4 of 5 speech benchmarks.

However, the publicly available announcement excerpt shows only the summary conclusions and evaluation footnotes, without a full score comparison table. From the details disclosed in the footnotes, the video streaming evaluations include ProactiveVideoQA, Charades, and RepCount-A, all following the streaming evaluation protocol described by Thinking Machines Lab; another benchmark, AV-SpeakerBench, synthesizes instructions, questions, and answer options into speech and streams them to the model along with the original audio.

When comparing against competitors, different models' public reporting standards are not consistent. OpenAI evaluated Gemini Live Duplex 1 via the Gemini Live API, using default system instructions with the thinking level set to "medium"; Gemini 4 Live, meanwhile, only published its score on the WEB+EGO subset of ProactiveVideoQA, where GPT-Live-1.2 scored **50.7%**.

The speech evaluations drew on data published by Artificial Analysis and τ-bench, supplemented by OpenAI's own testing. Among these, τ-Entity (pass³) has a fairly strict pass threshold: the model must accurately identify names, email addresses, or other details under all three audio conditions to count the task as completed.

Beyond the consumer-facing ChatGPT, the OpenAI API has also opened up GPT-Live-1.2's full-duplex video capability at the same time, adding 10 new API voices covering Turkish, Mandarin Chinese, Spanish, Korean, Egyptian Arabic, and Indian English, bringing the total number of API voices available to developers to **40**.

To address conversation pacing issues in real-world use cases, the API has added a `speech_eagerness` parameter. Developers can raise this parameter to let the agent respond more quickly, which suits brisk everyday chitchat; lowering it gives language learners enough pause time, so they aren't interrupted before they've finished speaking. In concrete deployment scenarios, developers can use this to build a customer-service agent that guides users through connecting router cables and troubleshooting on-screen errors, or a software assistant that follows along in real time as users modify a design or create a dashboard.

## How is camera permission managed, and where does real-time video get stuck? {#section-3}

![Caption: How is camera permission managed, and where does real-time video get stuck?](/images/chatgpt-realtime-video-chat-free-tier-limitations/bbcac44eb312d185.webp)

Facing the privacy concerns that real-time video may raise, OpenAI drew clear trigger boundaries in its explanation — the camera is only enabled when the user actively turns on real-time video and asks a question about something in their surroundings, and users always control what ChatGPT can see.

Beyond hardware permissions, the model's own visual recognition accuracy has a clear ceiling. At the end of its announcement, OpenAI specifically noted that when using real-time video the model can still make mistakes — for example, missing fast movements, misreading small text, or even claiming the user has completed a step that was actually skipped.

This means that when changing a tire, troubleshooting an appliance, or checking the fine print on an insurance document, the model's "next step" or "done" judgments can only serve as a reference and cannot replace the user's own visual verification. Especially in scenarios with fast movements, complex lighting, or small typefaces, the probability of missed detections and misjudgments directly affects the guidance provided.

On audio noise resistance and conversation management, GPT-Live-1.2's improvements are relatively concrete. OpenAI said the new model can distinguish between different speakers in noisy environments, keep track of who said what, and recognize when it is being addressed by the user, thereby reducing false triggers from nearby conversations or background voices.

Safety protections were also adjusted in step with video input. OpenAI expanded the scope of its audio safety evaluations to cover sensitive topics in everyday conversation as well as teen interaction scenarios; on the video side, it added safety training for video input and built a new evaluation set using real and synthetic video footage, with an internal red team testing the model's ability to handle visible on-screen risks.

Judging from the comparison trends it published, GPT-Live-1.2 outperforms GPT-Live-1.1 on most audio safety evaluations and outperforms the previous advanced voice mode on video safety evaluations; meanwhile, the lightweight version for free users, GPT-Live-1.2 Quip, has safety performance roughly on par with GPT-Live-1.1 Quip.

## Free and paid tiers split into two model sets — how should different users choose? {#section-4}

![Caption: Free and paid tiers split into two model sets — how should different users choose?](/images/chatgpt-realtime-video-chat-free-tier-limitations/7f8171be7facb1b2.webp)

Although this update covers all account types, different subscription tiers don't get the same set of capabilities. Plus, Pro, Business, and Enterprise users have had their default voice model switched to GPT-Live-1.2, covering ChatGPT, Codex, and voice calls with dot, while real-time video and screen sharing are fully unlocked in the iOS and Android ChatGPT apps.

Free and Go users get a different model by default in ChatGPT and Codex: GPT-Live-1.2 Quip. OpenAI explained that Quip outperforms the previous-generation GPT-Live-1.1 in intelligence, audio perception, and instruction following, but when listing the availability of real-time video and screen sharing, only the four paid tiers — Plus, Pro, Business, and Enterprise — appear on the list.

Based on publicly available information, Free and Go users cannot enable real-time video and screen sharing directly on mobile, and the announcement does not specify quantitative differences between Quip and the full version in terms of specific response latency, quota limits, or how often complex reasoning is handed off. For free users, the main change brought by this update is more coherent voice interaction and more natural handling of accents and noise resistance — it doesn't yet reach the level of "see it and talk about it."

For users evaluating whether to upgrade or integrate, the use case directly determines the choice. If daily needs stay at pure voice Q&A, foreign-language speaking practice, or dictation and note-taking, the GPT-Live-1.2 Quip that free accounts are automatically upgraded to already covers the basic audio improvements; if you frequently need to troubleshoot a physical object while looking at it, read menus or street signs while abroad, or share your phone screen for help with forms and software settings, you must use a paid subscription account.

As for developers and enterprise teams, the API side has fully opened up full-duplex video and the `speech_eagerness` control parameter, making it suitable for building customer-service agents that combine visuals and voice, such as router installation guidance or software onboarding — but before launch, you still need to design human confirmation or error-tolerance mechanisms to address small-text recognition and step-skipping risks.

## Brick Worker's Take {#section-5}

GPT-Live-1.2 compresses multimodal interaction — which previously relied on "snap a photo, upload it, then follow up with voice" — into a continuous audio-video stream. For Plus and higher-tier subscribers, this genuinely removes the back-and-forth of repeated screenshots and dictated context when translating a sign outdoors, troubleshooting hardware, or sharing a screen to fill out a form. For developers, full-duplex video and the `speech_eagerness` parameter provide ready-made capabilities for controlling when a voice agent interjects, guiding hardware installation, or walking through on-screen debugging. But judging from the **50.7%** subset score that has been disclosed alone, and the officially acknowledged misses — dropped actions, misread small text, and incorrect step judgments — this capability is currently better suited to real-time assistance. For high-stakes tasks like form amounts, parts assembly, or code review, human oversight is still required.

> References: [OpenAI English announcement](https://openai.com/index/introducing-gpt-live-1-2) / [OpenAI Chinese announcement](https://openai.com/zh-Hans-CN/index/introducing-gpt-live-1-2/)

---

### About the Author {#section-6}

**Brick Worker**
Constantly tinkering with AI, databases, hardware reviews, and technical visualization — breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili Space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/chatgpt-realtime-video-chat-free-tier-limitations/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this article insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
