---
title: 'Hygon Deep Computing No.4 Just Launched, but the Night-Before Announcement Said It''s Still in Sampling'
linkTitle: 'Deep Computing 4 Still Sampling'
date: 2026-12-15
lastmod: 2026-12-15
description: >-
  The night before launching Deep Computing No.4, Hygon's own announcement stated the product is still in customer sampling and ecosystem adaptation, with no large-scale revenue yet.
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['海光信息', '深算四号', 'DCU', 'Chiplet', '国产算力', 'AI芯片']
search_keywords: ['海光深算四号', '海光信息DCU-4G', '深算四号送样', '海光Chiplet芯片', '国产AI芯片', '海光信息公告', '深算四号显存带宽', 'MXFP4 NVFP4']
image: '/images/hygon-deep-computing-4-sampling-stage/dbb9d91148b70a95.webp'
---

![Cover](/images/hygon-deep-computing-4-sampling-stage/8c11dd27bc0a40b8.webp)

*Hygon's DeepRecalc No. 4 has just been announced, yet the filing from the previous night still said it was in the sampling stage*

The launch event hasn't even started, and the listed company's filing has already set the tone for the new product. On the evening of December 14, Hygon Information (688041) spelled out the latest status of DeepRecalc No. 4 in blunt terms: the product has entered the customer sampling and ecosystem adaptation phase, and has not yet generated scaled revenue.

The next day, at the HAIC 2026 conference in Beijing, this new-generation AI computing chip, codenamed DCU-4G, was formally unveiled. The company had barely put the new product on the table the day before, yet the filing from the previous night had already pinned its commercialization progress at the "sampling" stage — a move that isn't all that common in the hardware industry.

## Owning up to the gap on stage beats shouting slogans {#section-1}

<figure><img src="/images/hygon-deep-computing-4-sampling-stage/1ff038741e7dc0d5.webp" alt="A gap at the single-chip level, filled by stitching together multiple dies"><figcaption>Caption: A gap at the single-chip level, filled by stitching together multiple dies</figcaption></figure>

When I'm doing engineering selection, what I dread most is a vendor that hypes its specs into the stratosphere at the launch event and then gets cagey when you privately ask about delivery. Hygon Information laid its cards on the table this time. The filing the previous night made it clear upfront that the product "has not yet generated scaled revenue," and on launch day the chairman, Li Jun, directly acknowledged that a single chip still trails the international state of the art and that the company will make up the difference through multi-chip interconnect.

That kind of candor actually gives solution architects on the front lines a firmer footing. When you're building high-compute chips under the constraints of domestic process nodes, the physical limits of a single die and the yield constraints are simply there. Rather than using vague wording to play footsie with the world's best single accelerator, it's better to admit the gap outright and pour your energy into architectural decomposition and networking workarounds.

To sidestep the manufacturing barrier of a single large chip, DeepRecalc No. 4 adopts a Chiplet architecture, with three versions planned around domestic process nodes. Splitting units that would normally be fabricated on one piece of silicon into multiple smaller dies that get assembled together, then releasing versions to absorb output at different specifications — this is a very pragmatic engineering trade-off.

## Do the memory bandwidth math, then take a closer look at those new formats {#section-2}

<figure><img src="/images/hygon-deep-computing-4-sampling-stage/43d7df2fce775616.webp" alt="A 25x throughput ratio, with native hardware support for 4-bit precision"><figcaption>Caption: A 25x throughput ratio, with native hardware support for 4-bit precision</figcaption></figure>

Let's start with the two core hardware numbers that were released: **288GB** of memory and **7.2TB/s** of bandwidth. Convert the bandwidth into decimal terms to get 7,200GB per second, then divide by the 288GB of memory capacity, and the resulting ratio is 25.

That means under ideal conditions, the chip can move the entire contents of its memory a full 25 times every second. When you're running large-model inference, the thing you fear most is a big memory pool paired with a narrow bandwidth pipe: the parameters get loaded in, but data movement can't keep up and the compute units sit idle waiting. A 25x throughput ratio tells you that capacity and bandwidth are matched — there's no top-heavy imbalance where the card "can hold the model but can't run it."

What deserves an even closer look than memory capacity is the precision formats it supports. DeepRecalc No. 4 natively supports FP16 and FP8, and adds MXFP4 and NVFP4. Put simply, when you push model weights and compute precision down from 16 bits to 8 bits and even 4 bits, memory usage shrinks by multiples, and the volume of data that has to be moved for each computation drops accordingly.

In the past, quite a few domestic accelerators could handle 16-bit and 8-bit workloads, but when it came to 4-bit low-precision inference they often had to rely on software emulation or precision fallback, and compute efficiency would take a big hit. Writing MXFP4 and NVFP4 directly into hardware support this time is meant to align with today's mainstream low-precision deployment ecosystem for large models, so that the same 288GB of memory can hold a bigger model and to reduce format-conversion overhead during later migrations.

## Once the card is actually in the rack, where do engineers get stuck {#section-3}

<figure><img src="/images/hygon-deep-computing-4-sampling-stage/440a9425bdaf10a3.webp" alt="A single card can hold the model; running it fast is the real barrier"><figcaption>Caption: A single card can hold the model; running it fast is the real barrier</figcaption></figure>

Let's ground this in a concrete scenario — say, a compute platform engineer responsible for a large-model inference cluster who is currently maintaining an online inference service and has just received a sampling card of DeepRecalc No. 4.

The first thing he does after getting the card is usually to try to migrate his existing model weights and inference framework onto the new hardware. Seeing 288GB of memory and native FP8 and NVFP4 support, his plan was probably to use the large memory pool to compress a model that would normally have to be split across cards onto a single card, and in the process eliminate cross-card communication latency.

But once he's actually running it in the data center, he's most likely going to hit two hard reality checks: "a gap at the single-chip level" and "ecosystem adaptation phase." The fact that a single card's memory can hold the model doesn't mean a single card can run it fast. Since the chairman has already explicitly acknowledged the single-chip performance gap and said the company will make it up through multi-chip interconnect, that means in high-concurrency, low-latency workloads he still has to network multiple DeepRecalc No. 4 cards together.

The moment you go down the multi-card interconnect path, engineering complexity immediately jumps. Previously, a single card only required you to worry about whether an individual operator would run correctly; now he has to deal with inter-card interconnect bandwidth and communication library scheduling. More realistically, the chip is still in the customer sampling and ecosystem adaptation period — whether the newly added MXFP4 and NVFP4 have ready-made optimized operators in mainstream inference frameworks, or whether his team has to hand-write kernels to fill the gaps, directly determines whether he dares to put these cards into production.

## What to do now, and what signal to wait for before scaling up {#section-4}

<figure><img src="/images/hygon-deep-computing-4-sampling-stage/ada4f40215253850.webp" alt="Get the test pipeline running first; hold off on procurement until volume shipments"><figcaption>Caption: Get the test pipeline running first; hold off on procurement until volume shipments</figcaption></figure>

Back to concrete selection decisions: I'm not going to rush to rewrite next quarter's cluster procurement list just because the datasheet says 288GB of memory and 7.2TB/s of bandwidth. On-paper specs answer the question of "can it theoretically hold the model"; what a production environment demands is "is it stable when running, and how expensive is the migration."

The safest move at this stage is to take advantage of Hygon's current sampling window and run test cards through one of your core models in an isolated validation environment. The focus should be on the accuracy loss and operator availability of MXFP4 and NVFP4 in real inference, and at the same time you should measure cluster scaling efficiency after multi-chip interconnect to see whether it can actually close the single-chip gap.

As for when it's appropriate to scale up procurement, I'll wait for one clear commercialization milestone — a subsequent company filing formally confirming that DeepRecalc No. 4 has moved past the sampling and adaptation phase and has generated scaled revenue. Until then, getting the test pipeline running and understanding how the three versions are positioned is enough. As for large-scale hardware replacement, there's no harm in waiting until volume shipments hit and the software ecosystem matures.

## A Comment from the Shenzhen Brick Worker {#section-5}

<figure><img src="/images/hygon-deep-computing-4-sampling-stage/bcdcdf9aa0fbe154.webp" alt="Between the sampling stage and scaled revenue lies the software stack and networking efficiency"><figcaption>Caption: Between the sampling stage and scaled revenue lies the software stack and networking efficiency</figcaption></figure>

DeepRecalc No. 4 has taken the single-chip performance shortfall that exists under domestic process constraints and shifted it, through Chiplet packaging, a large memory configuration, and a multi-chip interconnect roadmap, onto the side of system integration and software adaptation. Aligning the spec sheet with low-precision formats is only a ticket of admission into the mainstream ecosystem; what determines whether this hardware can actually take over existing compute capacity in the data center is the depth of software stack support for the new formats and the overall system efficiency after multi-card networking. The filing on the eve of the launch had already decoupled commercialization progress from the hardware announcement — what's on stage is the technical roadmap, while what gets tested offstage is the delivery cadence. The most direct thing to watch going forward is when Hygon Information confirms, in a periodic report or new filing, that DeepRecalc No. 4 has exited its sampling cycle and generated scaled revenue.

---

### About the author {#section-6}

**Shenzhen Brick Worker**
Continuously tinkering with AI, databases, hardware benchmarks, and technical visualization, breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: Shenzhen Brick Worker
*   **Bilibili**: [Shenzhen Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Shenzhen Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/hygon-deep-computing-4-sampling-stage/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
