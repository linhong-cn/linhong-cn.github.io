---
title: 'Volcano Engine Launches Fully Managed Agent Platform Despite Limited GPU Additions'
linkTitle: 'Volcano Engine Launches Fully Managed'
date: 2026-12-17
lastmod: 2026-12-17
description: >-
  Volcano Engine Launches Fully Managed Agent Platform Despite Limited GPU Additions
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['Volcano Engine', 'AI Agents', 'Cloud Computing', 'ManagedAgents']
search_keywords: ['Volcano Engine Launches Fully Managed Agent Platform Despite Limited GPU Additions']
image: '/images/volcano-engine-managed-agent-platform/bb055fc3533f720f.webp'
---

![Cover](/images/volcano-engine-managed-agent-platform/bb055fc3533f720f.webp)

![Brick Worker dynamic signature](/images/volcano-engine-managed-agent-platform/70fed60e815b8258.gif)

# Volcano Engine Rarely Adds GPUs, but Launches a Fully Managed Agent Platform

A cloud provider announcing that it rarely adds new GPU IaaS business anymore looks unusual in the middle of today's compute race.

Over the past two years, the competition among cloud vendors has been almost entirely about who can get more cards and who can rent out raw compute faster. At the Volcano Engine FORCE conference on December 17, however, Tan Dai put it right on the table: "Volcano Engine rarely adds new GPU IaaS business." The core product launched at the same event was Managed Agents, a fully managed Agent platform.

## Instead of Renting Raw Compute, It Takes Over the Agent Runtime Environment {#section-1}

![Caption: Instead of renting raw compute, it takes over the Agent runtime environment](/images/volcano-engine-managed-agent-platform/c8b51f7e9f0901ab.webp)

Moving from "doing less raw compute" to "fully managed Agents," the key change is which layer the platform takes over.

In the past, when enterprises bought GPU IaaS, all they got was the underlying machines and graphics cards — everything above that, the systems and environments, had to be configured by themselves. Agents are different from traditional short-connection web services: once they start running, they need to maintain context across time, call external tools, and execute scripts and read/write files in isolated environments. According to the information released at the conference, Managed Agents lets enterprise developers host the Agent and its Harness directly, without having to build this runtime environment themselves.

The so-called Harness is the outer scaffolding wrapped around the model that manages task scheduling and state maintenance. When developers used to run long-cycle Agents themselves, what drained the most energy was often not tuning model prompts, but building sandboxes on servers and maintaining storage for intermediate states — worrying that the environment would crash or the state would be lost halfway through a task. This time, Volcano Engine simultaneously rebuilt the sandbox and storage, essentially taking over this most cumbersome layer of the operations foundation.

Seen in the context of ByteDance's bigger picture, the signal becomes even clearer. Liang Rubo attended this conference in person for the first time and directly stated that enterprise services are a core business of ByteDance. This means Volcano Engine is shifting its focus from renting out underlying hardware to moving up the layer closer to enterprise runtime environments.

## 6.5 Billion and 12 Million — You Have to Break Them Apart to See the Confidence {#section-2}

![Caption: 6.5 billion and 12 million — you have to break them apart to see the confidence](/images/volcano-engine-managed-agent-platform/4ccfb1585ddcfcb1.webp)

Volcano Engine dares to take on fewer new GPU IaaS business, backed by two sets of business data that Tan Dai reported at the conference.

First, revenue scale: Tan Dai said that Feishu and Doubao Work combined have enterprise customer ARR that has **exceeded 6.5 billion yuan**. There's a qualifier here that's easy to skim past: "combined." It puts Feishu's enterprise services business, accumulated over many years, and Doubao Work's new business on the same bill. The public figures don't break the two apart, so what we can confirm now is that ByteDance's enterprise services overall has reached scale, but how much Doubao Work contributes on its own can't be directly equated.

Next, user growth: four months after Doubao Work launched, daily active users have already **surpassed 12 million**. Divide 12 million by 4 months, and the average net addition is about 3 million daily active users per month (12 million ÷ 4 = 3 million/month). Reaching this level of activity in 4 months shows that high-frequency usage in front-end work scenarios has taken hold.

Reading these two sets of numbers together, Volcano Engine's calculation becomes clear: ARR represents the continued willingness of enterprise customers to pay, and daily active users surpassing 12 million represents that front-end high-frequency, essential demand has formed. Once the upper-layer applications and workflows have captured both users and payments, ByteDance has switched its entry point for digesting compute from selling raw cards externally to upper-layer enterprise software and Agent runtime platforms.

## What Stumps Developers Is Often the Outdated Documentation in Their Hands {#section-3}

![Caption: What stumps developers is often the outdated documentation in their hands](/images/volcano-engine-managed-agent-platform/d03578d8d77a85e1.webp)

A platform taking over the runtime environment doesn't mean all of an enterprise developer's problems have vanished.

Take a backend engineer responsible for internal ticketing and R&D workflow automation at a company. What he has in his hands isn't just a few snippets of Agent code — it's also historical material scattered across departmental document repositories and legacy systems. When he used to build Agents himself, the front end would get stuck on sandboxes and storage that kept dropping the ball, and the back end would get stuck on cross-departmental data that wouldn't move and permissions that couldn't be sorted out.

To address the back-end headaches, Volcano Engine simultaneously launched veKnow, a knowledge engine designed to break down information silos, along with an AI Trust system that "covers models, Agents, and security operations." In technical terms, this engineer no longer needs to write a data-cleaning pipeline and permission interceptor from scratch — he can simply plug knowledge into veKnow and let AI Trust monitor the invocation boundaries.

But in practice, the hard nuts to crack are still waiting up ahead. Technical tools can connect previously isolated databases, but they can't make the call for an enterprise on "which historical documents the Agent is allowed to read" or "which high-risk actions require manual confirmation." If the company's internal documentation standards haven't been straightened out and permission boundaries were never clearly drawn in the first place, moving Agents and knowledge bases onto the cloud together will only push old problems faster into the face of automated workflows — and because the runtime environment is now platform-hosted, developers may even have to relearn a whole new set of black-box tools when troubleshooting intermediate states.

## Start by Testing Managed Hosting on Edge Workflows, Then Wait for Two Results Before Making a Move {#section-4}

![Caption: Start by testing managed hosting on edge workflows, then wait for two results before making a move](/images/volcano-engine-managed-agent-platform/d93d019fe2f14885.webp)

Facing this new platform, my own choice wouldn't be to switch all core production pipelines over right off the bat.

The most pragmatic move right now is to pick a non-core but long-cycle internal workflow from what's on hand and pilot it — for example, routine inspections or report aggregations that require cross-departmental lookups and multiple rounds of execution before producing results. Run this workflow's Agent and Harness on Managed Agents, and along the way connect a small chunk of documentation whose permissions have already been sorted out into veKnow, to walk through the entire chain of managed sandbox and AI Trust in a real, concrete way.

As for whether to migrate more of the main business workloads up, I'd wait until two things have landed before making a move. The first is the actual bill from long-cycle managed hosting — to see the real cost of the platform's bundled pricing for managed runtime environments and the knowledge engine, now that it's selling less GPU IaaS. The second is veKnow's permission-interception performance in a real-world, mixed-business environment — to confirm that AI Trust won't deadlock normal invocations due to false positives, and won't let unauthorized reads slip through.

Until these two sets of real-world test results are in hand, I'd keep the existing local or self-built runtime environment as a fallback — no rush to tear it down all at once.

## Brick Worker's Take {#section-5}

In the past, enterprises treated cloud usage and AI usage as two separate line items. Cloud vendors only rented out GPU compute and basic storage; what Agents ran on top and who would intercept security incidents was entirely on the hooking enterprise to handle. With this move, Volcano Engine has packaged Managed Agents together with its companion knowledge engine and security system, effectively shifting the delivery boundary of cloud services a big step toward the business side — binding "whether the underlying compute can connect" and "whether the upper-layer Agent can stay stable" into the responsibilities of a single platform. This kind of bundling can save developers the effort of building their own runtime environments, but it also means that an enterprise's dependence on a single cloud platform extends from the compute layer into runtime logic and the knowledge foundation. One specific observation point to watch going forward is whether, after an enterprise hands both its Harness and knowledge base over to platform hosting, the troubleshooting boundaries and responsibility allocation between the platform provider and the enterprise development team can land on clear, well-defined terms once a long-running task encounters deviations or failures in cross-system invocations.

---

### About the Author {#section-6}

**Brick Worker**
Continuously experimenting with AI, databases, hardware reviews, and data visualization — breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili Space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Homepage**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/volcano-engine-managed-agent-platform/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this article insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
