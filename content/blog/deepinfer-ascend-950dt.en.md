---
title: "DeepSeek open-sources DeepInfer, its Ascend inference stack: 950DT earns 117.9 CNY per card-hour"
linkTitle: DeepInfer on Ascend 950DT
date: 2026-12-02
lastmod: 2026-12-02
description: >-
  DeepSeek open-sourced DeepInfer, the production inference framework behind its
  Ascend services, and published real production numbers: Ascend 950DT serving
  DeepSeek-V4.1-Flash earns 117.9 CNY (about $17.6) per card-hour, roughly 37%
  of an NVIDIA B200. User experience now holds up; aggregate throughput still
  trails by 3x, but domestic compute has finally started doing the math.
author: Brick Worker Shenzhen
categories: [AI Watch]
tags: [DeepSeek, Ascend, DeepInfer, inference, China compute]
search_keywords: [DeepSeek, DeepInfer, Ascend 950DT, DeepSeek V4.1 Flash, B200, inference framework]
image: /images/ascend-950dt-cover.png
---

The AI community just got one of the most honest scorecards in a while.

DeepSeek open-sourced **DeepInfer** ([deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)), its production-grade inference framework for Huawei Ascend, and published **real production traffic data**: running **DeepSeek-V4.1-Flash** on **Huawei Ascend 950DT** (950DT-PC16 UBL128), it settled the most uncomfortable question — **how much does one card actually earn per hour?**

The answer: **117.9 CNY (about $17.6)**.

![Ascend 950DT cover](/images/ascend-950dt-cover.png)

## Benchmarks: roughly a third to two-fifths of a B200

The numbers come from the same window, the same real user traffic (average input length **~98K tokens**, cache hit rate **~97.2%**). The unnamed competitor Ascend faced is widely believed to be NVIDIA's latest **B200**.

![DeepInfer decode benchmark (official image)](/images/deepinfer/decode_pareto_ascend.png)

| Core metric (avg. input ~98K tokens) | Ascend 950DT | Competitor (likely B200) | Ascend ratio |
| --- | --- | --- | --- |
| **Prefill throughput / card** | 26.03K tokens/s | 77.74K tokens/s | **~33%** |
| **Decode throughput / card** | 7.409K tokens/s | 17.84K tokens/s | **~42%** |
| **Single-stream output speed** | 137.9 tokens/s | 239 tokens/s | **~58%** |
| **P50 / P90 time-to-first-token** | 277ms / 459ms | — | first-tier latency |
| **Revenue per card-hour (off-peak pricing)** | **117.9 CNY** ($17.6) | **318.1 CNY** ($47.5) | **~37.1%** |

*(Revenue is settled at DeepSeek's off-peak pricing; gross, not net profit.)*

Translation: prefill is how fast the model "reads the question" (raw compute); decode is how fast it "speaks" (memory bandwidth).

On **user experience**, Ascend 950DT has fully crossed the bar: 277ms time-to-first-token and 138 tokens/s — a smooth, first-tier chat experience. On **high-concurrency throughput**, it's realistically 33–42% of a B200.

## Is one-quarter of a B200 "enough"?

Set the emotions aside: pitting a 950DT (144GB, 4TB/s) against a B200 (192GB HBM3e, 8TB/s, kilowatt-class) was never a fair fight.

What actually excites the industry:

1. **From "it runs" to "it's profitable."** Domestic cards were long mocked for benchmark scores that fell apart in production. Earning 118 CNY per card-hour turns domestic compute from a "patriotism problem" into an "arithmetic problem" — as long as procurement and operations cost below 37% of B200 channel pricing, deploying it is a real business.
2. **Ecosystem patch plus networking strength.** The 950DT offers **2TB/s (Lingqu UB2.0)** interconnect bandwidth; Huawei's strength is compensating for per-card gaps with supernode clusters. And with DeepSeek open-sourcing the entire production Ascend inference stack, mid-size players get a drop-in blueprint — deployment barriers collapse.

Keep the cold water coming: 118 CNY is gross revenue (depreciation and electricity excluded), the Ascend test used 8 cards versus 4 for the competitor, and surviving inference says nothing yet about large-scale pretraining.

## The repo: real code, not a demo

DeepInfer is the framework behind DeepSeek's large-scale production services:

- **Model**: DeepSeek-V4.1-Flash; **hardware**: NVIDIA SM100 GPUs and Huawei Ascend 950 NPUs (aarch64 hosts)
- **Core features**: optimized kernel runtime, Attention DP / CP, MoE EP + EPLB, zero-overhead async batching, batch-invariant inference, deterministic sampling, structured outputs
- The README also carries Ascend 950DT prefill/decode benchmark charts (the first image above is from the official repo)

> [!NOTE]
> Framework open-sourcing is not a complete service. The README is explicit: KV cache systems, VE/Prefill/Decode disaggregation, and load balancing are **not included** in this release.

## A personal take: demystification, finally

After years of chip debates swinging between hype and mud, this report is a relief. It admits candidly that a single Ascend card delivers one-third of a B200 — and shows the bottom line: with a tuned software stack, it carries real traffic from frontier models and earns 118 CNY per hour.

In business it was never the fastest chip that wins; it's the one you can buy, run steadily, and justify on ROI. With export controls tightening, having a domestic card with a legible payback matters more than a few extra percent on a slide deck.

The second half of domestic compute is no longer about slogans. It's about who can move "revenue per card-hour" from 118 toward 150, then 200. The road is long — but this time, there's real money coming back.

---

*Reference: the [deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer) repository and its benchmark data.*