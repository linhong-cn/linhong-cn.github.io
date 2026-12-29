---
title: 'AI Codes Fast, But Who Signs Off in OS Production?'
linkTitle: 'AI Codes Fast, But Who'
date: 2026-12-29
lastmod: 2026-12-29
description: >-
  AI Codes Fast, But Who Signs Off in OS Production?
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['AI coding', 'operating systems', 'production safety', 'software engineering', 'code review', 'AgenticOS']
search_keywords: ['AI Codes Fast, But Who Signs Off in OS Production?']
image: '/images/ai-code-os-production-who-signs-off/8169251a80c8f5d6.webp'
---

![Cover](/images/ai-code-os-production-who-signs-off/8169251a80c8f5d6.webp)

![Brick Worker dynamic signature](/images/ai-code-os-production-who-signs-off/12d376f8426eb374.gif)

# No Matter How Fast AI Writes Code, Who Dares Sign Off Once It Hits an Operating System in Production?

AI has only just finished smoking the keyboard writing code, but the moment it actually has to be merged into the operating system trunk, front-line architects don't dare sign the release ticket — and every development hour saved gets handed right back to a round-the-clock interrogation by models.

## Install base is no longer the flex; the real contest is who can take the abuse from agents {#section-1}

![Caption: Install base is no longer the flex; the real contest is who can take the abuse from agents](/images/ai-code-os-production-who-signs-off/d0722c73a16fbef0.webp)

At the 2026 OpenAnolis Operating System Conference, Ma Tao, Chairman of the OpenAtom OpenAnolis Community, laid out the new stock behind Anolis's AI-native operating system strategy. The conference unveiled the Anolis Agentic OS ecosystem panorama, and revealed that Anolis technology has now supported **more than 1 billion agent runs** in total.

That panorama places its bets across three dimensions: how the operating system supports agent execution, how agents reshape human-computer interaction, and letting agents take part directly in operating system R&D. The next-generation Anolis operating system, Anolis OS 27, has already begun testing the waters, letting Agents participate in the system's own development work under developer supervision.

The operating system crowd has been hawking its wares for years, and in the past loved nothing more than printing install base on the first slide of the deck. At this conference, however, Zheng Weimin — academician of the Chinese Academy of Engineering and professor at Tsinghua University's Department of Computer Science — cut straight to the point: you can't measure market share and competitiveness by install base alone. **How many agents you can stably host at the same level of compute**, and whether you can get them to finish real tasks, tells the story far better.

Translated into plain language that a data center ops team can understand, it means that instead of competing over who has deployed more servers, the contest is now over who, at the same electricity bill and GPU power draw, can keep a bunch of agents running wild without crashing or stepping on each other's toes — and still get the job done. It sounds impressive, but the "over 1 billion runs" figure is never broken down into the share of single calls versus complex long-running tasks. Reporting only the raw total, with no completion rate and no power-efficiency ratio, makes the starting line look like a bustling scene while the finishers' list never makes it into the announcement.

## Watching over one pile of models with another, the labor you save goes straight back into compute and rules {#section-2}

![Caption: Cross-checking with multiple models plugs single-point blind spots, but the labor savings all get spent](/images/ai-code-os-production-who-signs-off/3b27710bd2a81088.webp)

Writing code really is faster now — but who dares push the extra output straight to production? Zhang Pengcheng, Director of Infrastructure Software Products at Alibaba Cloud, put it plainly in an interview: "Using models to generate code is extremely fast. But speed is only half the story — in a real production environment, how to make AI-generated code run safely, trustworthily and stably is a challenge for the entire software industry."

Anolis's answer, as he summed it up, comes down to a very down-to-earth "fight magic with magic." Since a single model writing code tends to smuggle in hallucinations and hidden vulnerabilities, you **embed intelligent verification into the R&D pipeline** at the critical checkpoints, replacing single-point blind trust with checks and balances from multiple parties.

The implementation breaks down into two layers. At the upstream software selection stage, agents cross-check upstream code and security advisories against each other; at the testing and merge stage, multiple models are brought in to gatekeep layer by layer, specifically to plug the blind spots of any single model. The more crucial step is taking the tacit experience that R&D engineers have accumulated over years of building, reviewing and testing code, and distilling it into reusable skills loaded onto the Agent, so that gatekeeping no longer depends on a handful of senior engineers.

The tone of software engineering changes in an instant. It used to be one programmer writing code and one architect reviewing it; now Model A is responsible for sprinting ahead, while Model B and Model C play "cyber foreman," and human engineers retreat behind the scenes to write the review rules. The headcount at the code-writing step is indeed saved, but multi-model cross-checking means every merge burns several extra rounds of inference compute. And once a veteran's tacit experience can't be written up as rigorous check items, loading it onto an agent amounts to nothing more than auto-stamping the old template on full autopilot.

## Before the Foundation Is Aligned, Don't Rush to Blame the Model {#section-3}

![Caption: Before the foundation is aligned, don't rush to blame the model](/images/ai-code-os-production-who-signs-off/5aac8d76f8639c2d.webp)

No matter how well models perform at the application layer, the underlying ledger of open-source governance and hardware adaptation still has plenty of unpaid entries. In June this year, the OpenAnolis community was donated to the OpenAtom Foundation, entering a new phase of public-interest incubation and open governance.

The support list put together by Xie Shaofeng, chairman of the OpenAtom Foundation, leads with the hard nuts to crack: **license compliance**, intellectual property management, and compatibility testing. Chen Zhaohui, deputy director of the Beijing Municipal Bureau of Economy and Information Technology, also noted that around open-source ecosystem development and supply chain security, multiple parties are pushing to evolve from isolated breakthroughs toward systematic collaboration, providing support for advancing new-type industrialization. Zhou Minghui, professor and vice dean at Peking University's School of Computer Science, pointed out that the community is rallying industry, academia, and research forces through the "Dragon Plan 4.0" to pursue the opportunity of jointly defining the global ecosystem.

What's truly choking front-line delivery is the fragmentation of the computing foundation. The Anolis Intelligent Computing Alliance has upgraded to 2.0 and released the Anolis Intelligent Computing Open Ecosystem Co-Building Platform (Agentic AI Infra Hub). Its core move is to push chips, multiple OSes, and open-source AI software stacks to **conduct joint verification and mutual compatibility certification before product launch**, building on mainstream GPU adaptation.

Why insist on pulling all parties into the same testing ground before products hit the market? Because there's no such thing as a standard configuration in a real data center. Swap out an accelerator card or change a kernel version on the same agent toolchain, and you can get an instant "gods fighting" showdown. By moving mutual compatibility certification upstream, the alliance is essentially defusing mines for downstream customers in advance—but it also shows that the current underlying software and hardware stack is far from being plug-and-play.

## The Ecosystem Panorama Looks Great, but Adoption and Acceptance Still Face Three Hurdles {#section-4}

![Caption: The ecosystem panorama looks great, but adoption and acceptance still face three hurdles](/images/ai-code-os-production-who-signs-off/db8d8bd6a29399a1.webp)

Once the conference hype dries up, what front-line R&D teams and procurement decision-makers should watch most closely are three practical constraints that the press releases didn't elaborate on. First, maturity: Anolis OS 27 is still at the stage of "exploring how to let Agents participate in development under developer oversight," which is still a considerable distance from stable delivery in large-scale production environments.

The computing cost ledger and the schedule ledger are equally unavoidable. While multi-model cross-validation can avoid blind spots of a single model, the conference did not disclose the false positive rate, false negative rate, or additional inference overhead introduced by cross-validation. If every code merge requires multiple rounds of interrogation by successive models, small and medium teams facing budget constraints and release deadlines will most likely be silently disabling a few checkpoints on the eve of launch.

The hidden labor hours for rule maintenance also need to be accounted for. Distilling engineers' experience into skills packages sounds like it could free up senior personnel. But once an upstream component's architecture or the security threat model changes, old rules quickly become invalid, and ultimately real people still have to handle version iteration and correction of those skills packages.

The Anolis Agentic SDLC approach draws a pragmatic bottom line for infrastructure software teams currently adopting AI-assisted coding: never let a single model's output flow directly into production. Incorporating security advisory cross-referencing, multi-model cross-validation, and codified experience rules into the pipeline is the right direction. But expecting to plug into an ecosystem platform today and have senior engineers completely hands-off by tomorrow is still premature for now.

## Brick Worker's Take {#section-5}

![Caption: Sign-off authority and rollback fallback must stay in the developer's hands](/images/ai-code-os-production-who-signs-off/956831afd8edf8fb.webp)

Breaking R&D experience into skills mounted across multiple models for cross-validation sidesteps single-model blind spots and senior personnel bottlenecks, but it also converts what was originally a one-time manual review into continuously burning inference compute and rule-maintenance labor hours. Against the backdrop of undisclosed concurrency overhead at equivalent compute levels, multi-model validation false positive rates, and the statistical basis behind the "over 1 billion calls" figure, total call volume and ecosystem panorama dimensions alone still can't produce a complete bill for production-grade cost reduction and efficiency gains.

This Agentic SDLC architecture has already established a clear engineering path for security advisory cross-referencing and routine compliance screening, offering direct reference value for teams with existing standardized CI/CD pipelines and heterogeneous GPU clusters. But until Anolis OS 27 emerges from its exploration phase and pre-launch mutual compatibility certification produces a publicly available stable baseline, final merge sign-off authority and rollback fallback must remain in the developer's hands.

> Reference: [CNRS (Tencent News)](https://news.qq.com/rain/a/20261229A0HYLG00)

> This article is based on publicly available materials with AI-assisted compilation, reviewed and edited by the author, for reference only, and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. By day I write code and build small tools; in my spare time, I work out the numbers that the buzz around hot news stories tends to leave out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/ai-code-os-production-who-signs-off/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
