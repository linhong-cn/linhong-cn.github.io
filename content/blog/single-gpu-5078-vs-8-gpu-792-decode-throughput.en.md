---
title: 'Why Decode Throughput Drops from 5078 on One GPU to 792 in an 8-GPU Cluster'
linkTitle: 'Why Decode Throughput Drops from'
date: 2026-12-31
lastmod: 2026-12-31
description: >-
  Why Decode Throughput Drops from 5078 on One GPU to 792 in an 8-GPU Cluster
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['LLM inference', 'decode throughput', 'multi-GPU scaling', 'KV cache', 'performance tuning']
search_keywords: ['Why Decode Throughput Drops from 5078 on One GPU to 792 in an 8-GPU Cluster']
image: '/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/2d8016d8cac202c0.webp'
---

![Cover](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/2d8016d8cac202c0.webp)

![Brick Worker animated signature](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/4c472e14a77b2718.gif)

# Single-Card Decoding Hits 5078 — So Why Does It Drop to 792 in an 8-Card Server Room?

A single-card pure decoding throughput of 5078 tokens/s with an average per-token latency of just 8.1 milliseconds — at first glance, that's enough to make you want to shout "impressive." But once the engineering team reads through the test conditions, they'll probably cool down a notch: swap the prefix back to real-world workloads, and how much of that number survives?

## Hitting 5078 Tokens/s — What Hard Problem Is This Solution Tackling? {#section-1}

![Caption: 128K context, single-card pure decoding breaks 5000 tokens/s](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/e95ef70664e8fe0f.webp)

On December 31, Huawei's official computing account published the latest benchmark results for the Atlas 650E with deep integration of the DeepInfer operator library. The model tested was DeepSeek-V4.1-Flash, with a massive **552 billion backbone parameters and 196 billion Engram parameters** — nothing like a typical few-billion-parameter small model.

In the past, whenever a large model's context was stretched to 128K, inference servers would hit a wall on memory bandwidth. The chip's compute capacity wasn't even fully utilized, yet the sheer back-and-forth shuffling of historical conversation records alone could drag performance to a crawl.

![Source: IT Home | Atlas 650E dual-node benchmark throughput comparison chart](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/5d0b8f26bdc37f3f.jpg)

Slow responses, low concurrency — the compute cost per call naturally stays high.

Huawei's latest round of optimization targets long-context decoding head-on. In 128K context benchmarks, the Atlas 650E's single-card pure decoding throughput broke through 5000 tokens/s, with an **average per-token latency as low as 8.1 milliseconds**. When users are waiting at the screen, text flows out almost continuously — no more staring at a blinking cursor in frustration.

Compared to the previous vLLM-Ascend v0.34.0rc release, this optimization — based on the v0.35.0rc POC (proof of concept) version — boosted pure decoding throughput by 61.7% and end-to-end throughput by 44.6% in the 128K scenario.

Switch to a more typical long conversation with 16K input and 1K output, and the gains under the same latency constraints are even larger. Pure decoding throughput and end-to-end throughput improved by 81.4% and 48.0% respectively. Judging purely by this iteration's leap, there's clearly a substantial amount of untapped potential in this software stack.

## Taking Apart the Dual-Node 16-Card Setup — Where Does the Speed Come From? {#section-2}

![Caption: 1P1D dual-node 16-card setup, with prefill and decoding each doing their own job](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/6112b0a02bb3b485.webp)

Getting a model with hundreds of billions of parameters to run at this speed is not realistic on a single card alone. What Huawei is using as its foundation this time is a **dual-node, 16-card, 1P1D architecture**.

1P1D means splitting inference into two shifts. One server is dedicated to Prefill (reading through the user's hundreds of thousands of input tokens in one go), while the other is dedicated to Decode (generating the response token by token). The two machines each do their own job without competing for resources.

![Source: IT Home | W4A4 MoE architecture and multi-core collaborative computing diagram](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/2d2cbbfa095d5336.jpg)

The underlying operators are also being slimmed down simultaneously. DeepSeek-V4.1-Flash uses a Mixture of Experts (MoE) architecture, where only a subset of "expert" networks are activated per inference pass — and the constant switching between experts and shuttling data around is the most time-consuming part.

To address this, Huawei's MegaMoE routing experts directly employ native **W4A4 quantization**. Both weights and activations are compressed to 4-bit precision — think of it as breaking large boxes into lightweight parcels — combined with operator fusion to reduce data back-and-forth.

Memory and cache scheduling are equally tight. The 196 billion Engram parameters reside permanently in high-bandwidth memory (HBM), and native FlashMLA jointly processes FP8 local sliding windows and FP4 compressed historical information on-chip, minimizing intermediate data write-backs.

Cross-node transfers are handled by Mooncake V2, which changes KV Cache transfers from batch-level to per-request granularity. Whichever request's cache arrives at the decoding node first gets computed first — no more waiting around for the entire batch to assemble.

When a few popular experts get overwhelmed under high concurrency, a dynamic expert load-balancing mechanism tracks heat in real time and migrates replicas online. The entire combination of techniques serves a single purpose: squeezing every last bit of memory bandwidth and cross-node communication efficiency.

## From 5,078 Down to 792 — Where Do the Preconditions Differ? {#section-3}

![Caption: Under 90% cache reuse](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/bbb60256c8b708a5.webp)

The benchmark numbers look impressive, but once you read the test conditions word by word, the gaps between different hardware configurations immediately show up. The two peaks — 5,237 tokens/s (16K input) and **5,078 tokens/s** (128K input) — both assume that the time per output token (TPOT) stays under 20 milliseconds.

An even more critical precondition is a 100% KV Cache hit rate. That means the historical prefix doesn't need to be recomputed at all, and the chip's compute power goes entirely toward generating new tokens.

Once you relax the conditions to a **90% cache reuse rate** that's closer to everyday workloads, the dual-node 16-card setup in a 128K input / 1K output scenario converges on a different set of numbers. End-to-end throughput comes in at 12.50 requests per second (QPS), per-user output speed exceeds 120 tokens/s, and the average time to first token under full load is 5.90 seconds.

In other words, when concurrency is maxed out, a user who submits a question waits an average of 5.90 seconds before the first token appears.

For small and mid-sized teams that can't afford a dual-node 16-card setup, Huawei also published results for a single-node 8-card configuration. With Engram host-memory offloading and sharing enabled, a single node with 8 cards can indeed fit the full DeepSeek-V4.1-Flash model, supporting up to a 1M (million-token) context window.

But the cost of that "it fits" claim is written directly into the throughput numbers. Under the same 128K input, 1K output, and 90% cache reuse rate, with TPOT held under 20 milliseconds, the single-node 8-card setup achieves an **overall output throughput of just 792 tokens/s**.

Even if you relax the per-token latency to 50 milliseconds, the single-node 8-card throughput only reaches 1,485 tokens/s. What the single-node 8-card configuration solves is "can it run a million-token context at all" — it's a completely different story from the peak concurrency of a dual-node 16-card setup.

Huawei also left one key caveat at the end of the document: while no requests failed during testing, the benchmarks used a **simulated expert load distribution** and a specified speculative decoding acceptance length. In real-world workloads, requests vary widely, and when expert loads are uneven or speculative decoding guesses miss, actual performance will drop accordingly.

## If You're Planning to Migrate or Procure, Check These Real-World Constraints First {#section-4}

![Caption: Between the POC image and the official release, there's still a gap in accuracy and hit rate](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/93ce54bc4bbb8305.webp)

When you put these benchmark results on the procurement table, the first thing to verify is your own workload's cache reuse rate. For scenarios with fixed system prompts, high-frequency knowledge-base Q&A, or other workloads with lots of repeated prefixes, a cache reuse rate above 90% is still achievable.

But if every request involves random analysis of a brand-new long document, both the time to first token and the concurrent throughput will be far worse than the 5.90 seconds and 12.50 QPS reported here.

Next, you need to distinguish between a proof of concept and actual production. The software stack that produced these high scores is the **vLLM-Ascend v0.35.0rc POC-specific image**, and the relevant operator and framework optimizations are still being merged into the upstream mainline — they haven't shipped in an official release yet.

If an engineering team wants to do a real evaluation, it's best to wait for the official version after the merge, and then run a stress test with your own real traffic rather than simulated workloads. At the same time, you have to keep a close eye on accuracy fluctuations from W4A4 quantization on complex reasoning or code generation tasks. Speed can go up, but the answers can't get dumber.

Budget and delivery are the areas with the most white space in the entire press release. The release contains only performance numbers and improvement percentages — no pricing for the Atlas 650E single card or full system, and no mention of the power consumption, rack weight limits, or power supply requirements for a dual-node 16-card setup.

As for procurement lead times, long-term full-load return rates, and independent third-party benchmark comparisons, the press release is equally silent. Whether the compute can actually save enterprises money ultimately comes down to the procurement-plus-electricity cost per million tokens — peak throughput alone doesn't give you an answer.

## Brick Worker's Take {#section-5}

![Benchmarks get updated weekly, but data-center depreciation is a yearly grind](/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/9a41d4c0019e0017.webp)

Peak benchmark scores are a lab's tailwind scenario; **a data center going live has to weather a full year of headwinds**. Objectively, Ascend pushing 1P1D disaggregation, W4A4 quantization, and request-level transfer into the open-source vLLM-Ascend mainline means **the engineering foundation of domestic compute really has gotten a good deal thicker**. Long-context inference on models with hundreds of billions of parameters no longer relies on brute-forcing it with stacks of cards, and single-user response speed has crossed the line into practical usability.

Fast-forward six months on the timeline, and **there's a gap between the POC image and real production in terms of accuracy and hit rate**. How many points 4-bit quantization loses on complex tasks, how high latency spikes once random requests blow through the cache — none of this has been verified by third-party testing yet.

Benchmarks can be updated weekly to match each test version, but **data-center depreciation has to be shouldered year after year**.

> Reference: [IT Home](https://www.ithome.com/1/050/668.htm)

> This article is based on publicly available materials with AI assistance, reviewed and edited by the author. For reference only; it does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. Usually writes code and builds small tools, and takes the opportunity to lay out the math that the hype in trending news doesn't fully explain.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili Space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/single-gpu-5078-vs-8-gpu-792-decode-throughput/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
