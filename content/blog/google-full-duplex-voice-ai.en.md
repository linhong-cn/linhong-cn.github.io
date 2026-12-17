---
title: 'Google''s Full-Duplex AI Can Interrupt and Push Back; Pure Voice Costs $0.09 per Minute'
linkTitle: 'Google Duplex AI'
date: 2026-12-17
lastmod: 2026-12-17
description: >-
  Google launches Gemini Live Duplex 1 with full-duplex voice interaction that can interrupt, correct, and view camera feeds; voice API starts at $0.09/min.
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['Google', 'Gemini Live Duplex 1', 'Gemini Live 1']
search_keywords: ['Gemini Live Duplex', 'Gemini Live 1', 'Google AI Studio']
image: '/images/google-full-duplex-voice-ai/0dc8aa35e02d8f3a.webp'
---

![Cover](/images/google-full-duplex-voice-ai/0dc8aa35e02d8f3a.webp)

*Google's full-duplex AI can interrupt and push back; pure voice costs $0.09 per minute*

On December 16 local time, Google released the full-duplex speech model Gemini Live Duplex 1 alongside Gemini Live 1, which is primarily aimed at large-scale commercial applications. Most speech AI has previously relied on turn-taking, and a casual "uh-huh" from the user could interrupt a response, whereas Gemini Live Duplex 1 supports watching the screen while listening and interjecting at the same time.

This release pair directly bears on the upper limit of the real-time voice interaction experience and on call costs. According to a report by [iFeng Tech](https://tech.ifeng.com/c/8yv2CvCVUAw), both models are available on Google AI Studio, and Google has published the API pricing for Gemini Live Duplex 1.

## From turn-taking to interrupting while watching: what actually changed in the interaction {#section-1}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/15d1a4c012c8abbf.webp" alt="From turn-taking to interrupting while watching: what actually changed in the interaction"><figcaption>Caption: From turn-taking to interrupting while watching: what actually changed in the interaction</figcaption></figure>

Even when traditional real-time voice assistants respond quickly, they are still essentially turn-based. Google explains that under this mechanism, when the AI is answering a question, a casual "mm-hm" or "got it" from the user can be treated as new input and interrupt the current answer.

Gemini Live Duplex 1 changes the interaction into a full-duplex mode. When the user gives a brief response while the AI is speaking, the AI does not interrupt its own delivery; conversely, while the user is speaking, the AI can also emit brief responses or laughter to signal that it is listening.

A more significant change is its ability to intervene proactively. According to Google, the model can even interject on its own during a conversation to point out a user's mistake, or raise counterarguments during a debate.

Once the user grants permission, it can also keep observing the camera feed or screen while talking, and adjust its replies in real time based on what it sees. In the "Pictionary" demo video shown on Google's website, the user draws a hull, a sail and then a skull on a whiteboard in successive steps; the model revises its judgment in sync with the new clues as the conversation goes on, and ultimately recognizes that the drawing is a pirate ship.

This "Pictionary" clip is an official one-off demo video from Google; the false-interruption rate and the stability of visual recognition in everyday continuous conversations still await real-world testing.

## Two models released at the same time, with different target scenarios {#section-2}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/af7bde3d7fca3ea0.webp" alt="Two models released at the same time, with different target scenarios"><figcaption>Caption: Two models released at the same time, with different target scenarios</figcaption></figure>

In addition to Gemini Live Duplex 1, which is headlined by full-duplex capability, Google also released Gemini Live 1 on the same day. Although both models support more than 2,000 preset voices, their applicable scopes differ.

Gemini Live Duplex 1 is currently **mainly optimized for English**, and is oriented toward English-language real-time multimodal interaction scenarios. Gemini Live 1, on the other hand, is primarily aimed at large-scale commercial applications and supports more than 70 languages, covering a broader range of multilingual business needs.

On the pace of deployment to end users, the two models also diverge. Both are already available on Google AI Studio for developers to call, but for the consumer-facing Gemini mobile app, reports clearly note that Gemini Live 1 is the one being rolled out in stages.

Gemini Live 1 also has one extra capability: background continuation. It supports handling multiple tasks during a voice conversation, and even if the user hangs up, the AI can keep finishing the work it was previously asked to do.

As for performance rankings, Google states that in the composite voice-conversation model index from the third-party AI evaluation organization Artificial Analysis, Gemini Live Duplex 1 ranks first and Gemini Live 1 ranks third. This ranking comes from Google's own citation, and the reports do not elaborate on the composition of the specific evaluation set or the weighting of languages.

## Starting at $0.09 Per Minute — There's Another Cost That Hasn't Been Counted {#section-3}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/c8f377b6e3dc666b.webp" alt="Starting at $0.09 Per Minute — There's Another Cost That Hasn't Been Counted"><figcaption>Figure: Starting at $0.09 per minute — there's another cost that hasn't been counted</figcaption></figure>

For developers, one of the core metrics that determines whether a product can launch is call cost. According to Google's official pricing page, Gemini Live Duplex 1's developer API offers both free and paid usage tiers.

In the paid tier, **pure voice calls are charged at $0.09 per minute**, and enabling video raises the rate to $0.105 per minute. Looking at the per-minute difference alone, enabling video costs $0.015 more than pure voice (0.105 − 0.09 = 0.015).

Converted to a 60-minute continuous call, pure voice costs $5.40 per hour (0.09 × 60), while enabling video costs $6.30 per hour (0.105 × 60). If a business scenario requires the camera or screen sharing to stay on continuously, the base call cost per unit of time rises accordingly.

What needs to be calculated more carefully is the additional item in the second half of the billing notes. Google's official pricing page states that token fees generated by backend inference and tool calls are billed separately.

This means that $0.09 or $0.105 is only the duration-based charge for the audio/video channel. Once the model triggers backend inference or tool calls during a call, the actual bill will be higher than the simple per-minute multiplication result. The report did not disclose the specific API unit price for Gemini Live 1, nor did it state the usage quota cap for the free tier.

## Before Deploying, Take a Clear Look at These Limitations {#section-4}

<figure><img loading="lazy" src="/images/google-full-duplex-voice-ai/944c97b17b3d9499.webp" alt="Before Deploying, Take a Clear Look at These Limitations"><figcaption>Figure: Before deploying, take a clear look at these limitations</figcaption></figure>

If your business targets Chinese or multilingual scenarios, Gemini Live 1 — which supports more than 70 languages and can continue executing tasks after a call is hung up — better fits typical commercial needs, but its specific API rates still need to be confirmed on the official page.

If your team wants to evaluate full-duplex interruption and real-time image viewing capabilities, you can first test Gemini Live Duplex 1's free quota in Google AI Studio. Before entering formal production, at least two specific conditions need to be verified: how speech recognition and interruption perform in non-English contexts, and what the total cost per conversation looks like once backend inference and tool call tokens are added on top.

---

### About the Author {#section-5}

**Brick Worker**
Constantly tinkering with AI, databases, hardware reviews, and technical visualization — breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Homepage**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/google-full-duplex-voice-ai/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this article insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
