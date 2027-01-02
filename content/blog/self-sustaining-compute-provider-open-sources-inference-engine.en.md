---
title: 'Profitable Compute Provider Open-Sources Its Inference Engine on New Year''s Day'
linkTitle: 'Profitable Compute Provider Open-Sources Its'
date: 2027-01-02
lastmod: 2027-01-02
description: >-
  Profitable Compute Provider Open-Sources Its Inference Engine on New Year's Day
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['inference-engine', 'open-source', 'AI-compute', 'LLM-inference', 'China-AI']
search_keywords: ['Profitable Compute Provider Open-Sources Its Inference Engine on New Year''s Day']
image: '/images/self-sustaining-compute-provider-open-sources-inference-engine/d36b8f1b6a09ea4e.webp'
---

![Cover](/images/self-sustaining-compute-provider-open-sources-inference-engine/d36b8f1b6a09ea4e.webp)

![Brick Worker dynamic signature](/images/self-sustaining-compute-provider-open-sources-inference-engine/4c472e14a77b2718.gif)

# A Compute Provider That's Still Profitable Just Open-Sourced Its Entire Inference Engine

PCIe GPUs in the server room are burning rent by the second, yet when concurrency spikes, the first token stalls like a slideshow — and yet here's a consistently profitable AI infrastructure provider that open-sourced the very inference engine it uses to squeeze out its own margins.

Shishi Technology, which has been profitable since 2024, announced it is open-sourcing its production-grade inference engine Meta-Infer under the Apache 2.0 license, along with simultaneously publishing 559 production-level patches. This provider — which manages over **20,000P** of compute, operates more than a dozen intelligent computing centers and 2 national-level supercomputing centers — drew attention months ago when it used pure software to boost DeepSeek's input throughput by nearly 7x. Handing over the foundational code that saves itself money looks puzzling from the outside; only by crunching the compute business behind it does it make sense.

## 16 Older GPUs Saving ¥102,500/Month — Which Costs Haven't Been Deducted Yet? {#section-1}

![Caption: 16-GPU cluster nets ¥102,500/month surplus, electricity costs not yet deducted](/images/self-sustaining-compute-provider-open-sources-inference-engine/d574bef9485cdb6f.webp)

The thing compute providers running inference fear most is this: **server rent is deducted rigidly by the second**, while tokens can only be sold one at a time on demand. Whether the GPUs are running models at full load or stuck waiting on inter-card communication, every second of depreciation is burning money.

Shishi Technology disclosed a set of business calculations for a pure PCIe cluster this time. Taking a **16-GPU cluster** running Step-5 as an example, after deducting server hardware rent from monthly inference revenue, the entire cluster yields a surplus of approximately ¥102,500, or about ¥51,000 per server.

![Source: QbitAI | Shishi Technology single-server monthly profit calculation chart](/images/self-sustaining-compute-provider-open-sources-inference-engine/b2c72e0ff1373ba2.jpg)

This surplus looks tempting, but it's still a distance from actual net profit. The calculation only deducts server rent — electricity costs and data center operational overhead haven't been subtracted. How much you actually earn depends on order saturation and customer discounts; the business calculation also estimated a 95% cache hit rate.

The core lever for savings lies in long-turn scenarios like programming agents. When an engineer asks an agent to tweak a dozen lines of code, it has to chew through the entire project file, multiple rounds of conversation history, and tool return values; then when fixing a small bug, all that prior context has to be reprocessed. Meta-Infer caches and reuses unchanged system prompts and prior computation states, freeing GPUs from redundant labor so they can take on new requests.

## Bandwidth Bottlenecked at 40GB/s — How to Push Hardware Back Above the Passing Grade? {#section-2}

![Caption: Inter-card bandwidth locked at 40GB/s, quantization cuts 70% of traffic](/images/self-sustaining-compute-provider-open-sources-inference-engine/3c089abd444c105e.webp)

In pure PCIe clusters without NVLink high-speed interconnects, collective communication bandwidth between multiple cards is hard-capped at **39–40 GB/s**. Once the model is distributed across cards, frequent gradient and activation value exchanges flood the bottleneck.

Meta-Infer's solution is to compress data before communication, cutting cross-card transfer bytes by 50% to 75%, then using scheduling to hide communication latency within computation cycles. In a controlled same-machine comparison with all other configurations unchanged and only communication quantization enabled, the latency savings from communication quantization on Step-5 pulled the median first-token response time from the danger zone into the 4-second commercial passing threshold.

![Source: QbitAI | Shishi Technology DeepSeek inference throughput optimization comparison chart](/images/self-sustaining-compute-provider-open-sources-inference-engine/baaa5c167e770ff8.jpg)

The other chokepoint is GPU memory. Long-context requests with hundreds of thousands of tokens can easily blow out the KV cache (the temporary memory area storing historical context computation results). Meta-Infer preserves key positional encodings with high fidelity, deeply compresses the remaining dimensions, and uses host memory for tiered offloading. In testing, per-token memory overhead dropped by over **43%**, raising the ceiling from 256K long-context overflow to 512K and even 1M.

With quantization applied across all three fronts — weights, memory cache, and inter-card communication — does performance take a hit? The team brought in an unquantized high-precision base model as a teacher model and used quantization-aware distillation to align errors during training. The 4-bit version holds overall performance steady, but results diverge on specific benchmarks: abstract reasoning on ARC-AGI-2 shows notable gains, while the harder comprehensive benchmark GPQA-Diamond dips slightly.

## A 10x Throughput Gap — Benchmarked or Cooked? {#section-3}

![Caption: Failed all 6 SLA items; the 10x throughput figure comes from a padded denominator](/images/self-sustaining-compute-provider-open-sources-inference-engine/093770400cf78d00.webp)

Cranking concurrency to the max to produce a pretty throughput number is easy. What's hard is that commercial customers enforce service level agreements (SLAs — hard commitments on response speed) during acceptance testing. Shishi Tech fed real coding-agent traffic into a pure-PCIe cluster, aligned Meta-Infer with the industry's mainstream framework SGLang (v1.0.1) under the same partitioning strategy, and forced both to clear 6 commercial metrics head-to-head.

Those 6 hurdles include a median (P50) time-to-first-token within **4 seconds**, 99% of requests (P99) responding within 30 seconds, and inter-token latency P99 held under 40 milliseconds. In the Step-5 test, native SGLang failed to pass all 6 metrics simultaneously at every concurrency level.

![Source: QbitAI | Meta-Infer vs. SGLang on a pure-PCIe cluster](/images/self-sustaining-compute-provider-open-sources-inference-engine/343084adb8f9b909.jpg)

That's precisely why the **~10x output-throughput gap** annotated in the comparison chart is actually calculated using SGLang's sub-SLA numbers as the denominator — it cannot be directly equated to a 10x performance improvement under equivalent SLAs. Its real engineering significance is this: aging PCIe machines that couldn't even clear the commercial passing line can now take on production workloads after swapping in the new engine.

Locking concurrency and looking purely at latency reveals another layer of engineering trade-offs. With DeepSeek-V4.1-Flash, throughput surges and per-token generation speeds up, yet P99 time-to-first-token actually ticks slightly upward. This means real-time multi-turn Q&A and high-throughput long-form generation are hard to achieve simultaneously when tuning for deployment.

The **559 production-grade patches** released alongside are all about defusing landmines. Many operators silently fall back to inefficient generic implementations on long-tail cards — no errors, no crashes — simply because SRAM capacity is insufficient. Locating and verifying that a fix doesn't introduce crashes often takes weeks. Meta-Infer is deeply compatible with SGLang and also supports a `--dry-run` startup-graph rehearsal using CPU only, making it easy for teams to cross-reference and troubleshoot directly.

## Open-Sourcing to Win Service Contracts — What Should Small Teams Verify First? {#section-4}

![Caption: Open-sourcing to win contracts; small teams should verify 3 items first](/images/self-sustaining-compute-provider-open-sources-inference-engine/894b6b7156d7c255.webp)

Dumping production-grade code onto GitHub isn't charity — it's a calculated bet on technology iteration cycles. Change the model architecture, switch the chip process node, or shift from single-turn Q&A to multi-turn agents, and a single-version software foundation rarely survives more than a year or so.

Shishi Tech holds a closed loop from compute-pool construction to operations and maintenance. Bottlenecks discovered under real traffic can be rapidly reproduced and fixed across large-scale clusters, and the electricity and depreciation savings at their own intelligent computing centers translate directly into profit. More importantly, open-sourcing first **pulls idle PCIe long-tail cards back above the passing line**, after which deploying heterogeneous models, scaling clusters, and 24/7 on-site maintenance naturally convert into high-value technical service contracts.

This "80/20" playbook is also extending to domestic chips. The team has accumulated 80% of cross-hardware scheduling and resource-allocation modules, with engineers focusing only on the lowest-level 20% — native operators and communication. On the Tiangai 150S, only about 20% of low-level operators needed customization; switching to the 950DT allowed direct reuse of long-context parallelism and quantization work. In Huawei's public CANN Bench evaluation, 2 engineers scored **7,895.32 points** in 25 days, ranking 4th on the 950PR leaderboard. Of course, cases on just 2 domestic chips aren't enough to conclude that all hardware migrations can save 80% of engineering hours.

For small-to-medium compute teams considering a trial run, there are at least 3 items to verify independently before pulling the code into production:
- **Run vertical-domain regression tests first**: GPQA-Diamond benchmark scores already show regression under 4-bit quantization. Don't just look at aggregate scores — you must test accuracy against your own business question sets.
- **Recalculate total cost of ownership**: The ¥102,500 monthly estimate doesn't include electricity or data-center operations costs. Recalculate the payback period using your own electricity rates, rack utilization, and real order discounts.
- **Tune parameters per scenario**: For real-time Q&A, keep a tight eye on P99 time-to-first-token; for long-form batch processing, open up throughput. Don't expect one set of parameters to handle all traffic.

## Brick Worker's Take {#section-5}

![Code can be cloned for free](/images/self-sustaining-compute-provider-open-sources-inference-engine/d40185c57c8c3614.webp)

Giving away the core inference code for free is all about getting unsold legacy cards back into the order book. Small and mid-sized compute providers are sitting on a pile of long-tail PCIe cards, and building an in-house team to rewrite operators simply doesn't pencil out. Free code first helps those old cards clear the passing bar; only then can you charge for **subsequent tuning and on-site maintenance**.

This round of domestic AI infrastructure has delivered genuine cost-performance through engineering resilience. Two people in 25 days charging into the top ranks of CANN Bench, and the reuse of the Tiangai 150S and 950DT has also **forced non-standard hardware to deliver commercial-grade throughput**. The open-source repository is only a static starting point. Away from the real traffic of a 20,000P cluster, external teams still have to chew through the **20% of low-level operators** on their own.

Code can be cloned for free, but **the engineering closed loop of heterogeneous operators** can't be copied.

> References: [QbitAI](https://www.qbitai.com/2027/01/520603.html) · [The Paper](https://www.thepaper.cn/newsDetail_forward_34833599) · [Tencent News](https://news.qq.com/rain/a/20270102A0BYEX00)

> This article is based on publicly available materials with AI assistance, reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen who writes code and builds small tools by day, and takes the opportunity to work out the numbers that the buzz around hot news doesn't fully spell out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/self-sustaining-compute-provider-open-sources-inference-engine/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
