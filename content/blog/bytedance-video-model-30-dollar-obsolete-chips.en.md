---
title: 'ByteDance Video Model Runs on $30 Obsolete Chips'
linkTitle: 'ByteDance Video Model Runs on'
date: 2026-12-16
lastmod: 2026-12-16
description: >-
  ByteDance Video Model Runs on $30 Obsolete Chips
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['ByteDance', 'AI video model', 'compute']
search_keywords: ['ByteDance Video Model Runs on $30 Obsolete Chips']
image: '/images/bytedance-video-model-30-dollar-obsolete-chips/7586c37698f9ef76.webp'
---

![Cover](/images/bytedance-video-model-30-dollar-obsolete-chips/7586c37698f9ef76.webp)

![Brick Worker dynamic signature](/images/bytedance-video-model-30-dollar-obsolete-chips/12d376f8426eb374.gif)

# ByteDance Unveils New Video Model, But Runs It on Chips Retired Five Years Ago for $30

A unit cost of **$30** — and on chips that were retired five years ago.

Integrating and interconnecting these chips to run the newly released Seedance 2.6 video generation model sounds like an odd pairing for hardware and software from the same generation. Normally, when a model iterates to a new version, everyone assumes the server room is filled with newer, more expensive cards. But this time, what Volcano Engine brought to its Shanghai conference was a completely different set of numbers.

## How Retired Chips Ended Up Running a New Model {#section-1}

![Caption: How retired chips ended up running a new model](/images/bytedance-video-model-30-dollar-obsolete-chips/648eb1d60654b735.webp)

At the Volcano Engine FORCE conference in Shanghai on December 16, ByteDance launched the video generation model Seedance 2.6 and the world model Seed-World 1.0 Preview, while also releasing its agent platform, Managed Agents.

While outsiders tend to focus on the latest compute hardware, Liang Rubo revealed a counterintuitive approach at the conference: ByteDance integrated and interconnected chips retired five years ago, specifically for video generation. Video generation has always demanded high VRAM and concurrency, and the willingness to put retired hardware to work is actually underpinned by another ratio.

Liang Rubo also noted that video generation tokens account for only **1.4%** of ByteDance's total inference volume. Once this number came to light, the logic behind the hardware calculation changed — video generation is still just a small fraction of ByteDance's current inference workload, so there's no need to compete with text-based large models for the most sought-after new cards.

Reconnecting old hardware to handle non-core workloads sounds cost-effective, but the prerequisite is that the overall business volume remains within a manageable range.

## Running the Numbers Makes the Scale Clear {#section-2}

![Caption: Running the numbers makes the scale clear](/images/bytedance-video-model-30-dollar-obsolete-chips/24d8c9680a61dbb8.webp)

Let's first get the timeline straight. The conference took place in December 2026, and 2026 minus 5 equals 2021 — meaning these $30-per-unit chips are legacy architecture hardware retired around 2021.

Now let's combine Liang Rubo's percentage with the call volume reported by Tan Dai, President of Volcano Engine, to run a calculation. Tan Dai stated that Doubao's average daily token calls have reached 400 trillion, a sixfold year-over-year increase. If we use this 400 trillion as a reference baseline for total inference volume (the statistical scope of call volume and internal server room inference volume may not perfectly overlap), multiplying by 1.4% puts video generation's daily consumption at roughly 5.6 trillion tokens.

Against a baseline of 400 trillion, 5.6 trillion is indeed not a heavy workload, which also explains why ByteDance is willing to build a dedicated pool of cheap hardware to handle it. Let's also cross-check another set of numbers that are easy to conflate.

Tan Dai mentioned that as of the end of November, ByteDance's large model business ARR (Annual Recurring Revenue, typically estimated by multiplying recent monthly revenue by 12) had already exceeded 50 billion yuan. Meanwhile, "Doubao Work" surpassed 12 million daily active users within four months of launch, and the AI colleague has already been deployed in over 2,000 enterprises.

If you divide the 12 million daily active users directly by 2,000 enterprises, each company would account for an average of 6,000 daily active users — which is hard to reconcile with typical enterprise sizes. So what we can confirm is that the vast majority of the 12 million daily active users are still contributed by individuals or scattered office scenarios, and enterprise clients that have truly deeply integrated the "AI colleague" workflow are still in the early stages, at just over 2,000 companies.

## The Real Bottleneck Isn't Cheap Chips When You Actually Put Tasks Into Production {#section-3}

![Caption: The real bottleneck isn't cheap chips when you actually put tasks into production](/images/bytedance-video-model-30-dollar-obsolete-chips/8f628f58a55962be.webp)

Once you switch to the perspective of the people actually paying the bill and using the tools, the math is no longer calculated at $30 per chip.

Imagine an engineering lead responsible for integrating a company's content systems. They have a Volcano Engine API account in hand, plus dozens of product short-video requests that the business units need delivered by next week, and they're getting ready to plug Seedance 2.6 into their internal automation pipeline. During integration testing, what tends to jam things up first is concurrency queuing and the stability of processing times.

"Integrated interconnect" means binding many older, compute-limited chips together over a network with scheduling software so they can work as a unit. For the data center, per-unit procurement and depreciation costs go down, but the per-card memory capacity and inter-card communication latency of older chips are physical limits. Once you hit a weekday-afternoon peak like this, with dozens of video generation tasks landing at the same time, the scheduling overhead and queuing latency of interconnected older chips will show up directly in output times.

And this lead often has even more complex integration needs on their plate. If the team also wants to experiment with the just-released Seed-World 1.0 Preview world model, or use Managed Agents to string together an automated editing workflow, the Preview status of the former means the API and generation stability could change at any moment, while the latter will pass video generation latency straight through to downstream agent nodes. If the upstream video step is stuck in a queue, the entire agent pipeline just sits and waits. The hardware costs saved at the data center don't automatically translate into time savings on the business side.

## If You're Moving Now, Lock Down These Two Steps First {#section-4}

![Caption: If you're moving now, lock down these two steps first](/images/bytedance-video-model-30-dollar-obsolete-chips/aa57fc8f08ae10b2.webp)

Faced with this combination of a new model release and $30 older chips, I wouldn't be in a rush to switch my core production pipeline over for business selection purposes.

The first thing I'd do is put only non-real-time, peripheral tasks into Seedance 2.6's test queue. For example, filler assets generated in overnight batches, or first-draft storyboards where output timing isn't sensitive. Run several rounds of concurrency and specifically log the queuing duration and task timeout rates during peak hours. As for agent platforms like "Doubao Work" and Managed Agents, I'd start by trialing them as standalone tools for an individual or a small team, rather than rushing to force them into the company's main business systems.

I won't expand the scope of integration until Volcano Engine puts two things on the console: the official billing price for Seed-World 1.0 Preview once the Preview label is removed, and a clearly documented SLA (Service Level Agreement—meaning the vendor's committed uptime and response-time floor) for the video generation API. Until those two things land, the story about $30 chips is just something to listen to. Real money and core business timelines still depend on measured response times.

## Brick Worker's Take {#section-5}

Putting a five-year-old chip that cost $30 apiece back when it was current, alongside an ARR exceeding 50 billion yuan, at the same launch event signals that cloud vendors are starting to manage hardware lifespans across different generations and different types of compute consumption as separate line items. The market has historically been in the habit of bundling new model capabilities with the latest-process chips to calculate a single total cost, but the 1.4% inference share gives ByteDance room to shift video generation workloads from expensive new-card pools to already-depreciated older-chip pools—expanding the product line without crowding out compute for text-based large models. That said, the cost savings from hardware procurement are only a book-level result on the data center side. The hidden overhead of older chips in terms of data center power consumption and multi-card coordination latency after being integrated is actually a different matter from the $30-per-chip hardware cost. Going forward, to judge whether this low-cost approach actually works, you don't need to look at the chip unit price announced at the conference. You just need to watch whether the concurrency caps and price reductions for the video generation API on Volcano Engine's public pricing sheet are delivered in tandem.

---

### About the Author {#section-6}

**Brick Worker**
Continuously tinkering with AI, databases, hardware reviews, and data visualization — breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili Space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Homepage**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/bytedance-video-model-30-dollar-obsolete-chips/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this article insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
