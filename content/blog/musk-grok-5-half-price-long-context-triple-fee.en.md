---
title: 'Musk Offers Grok 5 at Half Price, Triple Fees for Long Context Later'
linkTitle: 'Musk Offers Grok 5 at'
date: 2027-01-01
lastmod: 2027-01-01
description: >-
  Musk Offers Grok 5 at Half Price, Triple Fees for Long Context Later
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['Grok 5', 'Elon Musk', 'AI Pricing', 'Long Context', 'xAI', 'Grok5']
search_keywords: ['Musk Offers Grok 5 at Half Price, Triple Fees for Long Context Later']
image: '/images/musk-grok-5-half-price-long-context-triple-fee/c704bf592bc2ef4a.webp'
---

![Cover](/images/musk-grok-5-half-price-long-context-triple-fee/c704bf592bc2ef4a.webp)

![Brick Worker animated signature](/images/musk-grok-5-half-price-long-context-triple-fee/4c472e14a77b2718.gif)

# Musk Discounts Grok 5 by Half, With Triple Pricing for Long Context Lurking Ahead

The trial period comes with a straight 50% discount, but once the promotion ends, long-context usage will be billed at three times the standard rate — and for now, ordinary teams can't even get past the trial gate.

## Just Cut Off a Rival's Model, and Right at the Start of the Year It Rolls Out a Half-Price New Foundation {#section-1}

![Caption: 1.8 trillion parameters, pre-training completed in 11 days](/images/musk-grok-5-half-price-long-context-triple-fee/201f7f98750d1116.webp)

Right at the start of 2027, Musk's companies have thrown out two big moves in a row. SpaceX officially released Grok 5 Beta, and on the same day, Tesla also put out the latest demo of its third-generation Optimus humanoid robot.

In the demo footage, Optimus can already play soccer on its own, and can also cooperate to carry a sofa. According to Tesla, these actions were accomplished entirely using its own cameras and AI compute, with no human remote control involved.

![Source: ifanr | Musk posts to reveal the training progress of the 3.6T model](/images/musk-grok-5-half-price-long-context-triple-fee/2c561ab5a81ef659.jpg)

More gunpowder than the robot demo was the access dispute that blew up the day before the launch. At the time, media reported that SpaceX engineers had been secretly using Claude to train Grok, which directly triggered an access rights dispute.

Musk then responded publicly, saying that he had personally suspended SpaceX's and Tesla's use of Claude, and that the two sides quickly resolved the dispute. In his view, **the road to first place for Grok is already clearly visible**.

Judging from the officially disclosed parameters, Grok 5 has 1.8 trillion parameters, with training throughput reaching 100 trillion tokens. A token is the smallest unit of computation and billing when a large model splits up text — to feed in this much data, SpaceX deployed 220,000 NVIDIA GPUs and completed the base model's pre-training in just 11 days.

An even more noteworthy signal is hidden in the R&D schedule. Musk revealed that another 3.6-trillion-parameter recurrent model has already reached 35% training progress, and the entire pre-training is expected to take only 18 days, but detailed benchmark results and a specific release date have not been announced.

## Halving the Price Isn't Charity — What It Really Wants to Grab Is the Coding Budget {#section-2}

![Caption: Coding task costs drop by about 73%](/images/musk-grok-5-half-price-long-context-triple-fee/c3e88fe3df9b10db.webp)

After integrating a rocket company, an EV maker, and a large-model team into one, the first blade Musk swings at the market is price. Grok 5's standard API pricing is $2 per million tokens for input, $6 for output, and $0.2 for cache, and during the Beta trial period it's a straight 50% off, with higher usage quotas on top.

Looking at the unit price alone, developers may not get an intuitive feel for it. Placed into real engineering tasks, the cost gap between models opens up immediately: agents repeatedly call tools, trial-and-error and rerun, and every loop burns money.

According to the cost data published by SpaceX, on the CodeBench 4.1 coding test, Claude Opus 5.6 costs an average of $15.62 to complete a single task. Grok 5 Beta costs only **$4.27**, a cost reduction of about 73%.

Switching to the AA Briefcase benchmark, which examines professional knowledge work, the gap is equally stark. Grok 5 Beta costs $7.93 per task, GPT-6.3 Astra needs $17.58, and Claude Fable 5.2 reaches as high as $59.95.

Even in scenarios where the scores are tied, the price tag still works. On the OfficeQA Pro V2 benchmark, Grok 5 and Gemini 4 Neon both scored 78.9%, but the former's cost per task is $3.13, while the latter's is about $5.

The low price isn't about eating losses and toughing it out, but about a hard overhaul of the underlying compute architecture. Grok 5's 1.8 trillion parameters are actually smaller than the previous-generation Grok 4.7's 2.1 trillion; it switched to a recurrent Transformer architecture, letting some network layers participate in computation repeatedly, trading computational depth for a leaner parameter footprint.

SpaceX also rewrote the training tech stack, the reinforcement learning system, and the inference engine in C++. According to the official introduction, the new inference system increases the number of tokens served per GPU by 5x, increases training data processing speed by 10x, and most supervised fine-tuning experiments can complete full-scale training in under 30 minutes.

**The 50% discount during the trial period is just a door knocker; the real abacus is being counted after scaling up.**

Hidden at the end of the price list is a hard constraint: after the Beta trial ends, not only will the half-price discount be withdrawn, but the 1-million-token long context will also be billed at three times the standard price. For teams used to stuffing an entire codebase into the conversation window, the real cost when scaling up later must be calculated in advance.

## Strong on Engineering Problems, Still a Gap Against Rivals in Complex Reasoning {#section-3}

![Caption: Grok 5 scores 94.8% on the rocket GNC test](/images/musk-grok-5-half-price-long-context-triple-fee/cc0b72d91598943a.webp)

Outside of its own pricing system, Grok 5 was thrown into third-party exam halls, and the report card shows a clear case of "strong in one subject, weak in another."

In Artificial Analysis's comprehensive capability evaluation, Grok 5 leapt from 34 points in the previous generation to 60 points. That score is already nipping at the heels of GPT-6.3 Astra's 61 points and Gemini 4 Neon's 59 points, but there is still a gap to Claude Opus 5.6's 65 points.

![Source: ifanr | Grok 5](/images/musk-grok-5-half-price-long-context-triple-fee/1d06faf9ea070441.jpg)

What truly makes competitors uneasy is its ability to take on concrete engineering work. On the SWE-Marathon v1.2 coding test, Grok 5 scored 85%, beating GPT-6.3 Astra's 81.7%; on the APEX-Agents evaluation it also edged out Gemini 4 Neon's 82.9% with 84%.

The more core trump card comes from Musk's own factories and launch sites. SpaceX brought out real guidance, navigation and control (GNC) test problems from reusable rockets, and under high reasoning intensity Grok 5 scored a high **94.8%**, with an average output of about 122,000 tokens; the previous-generation Grok 4.7 managed only 33.1%, while its output reached as much as 191,000 tokens.

Doing the math, the new-generation model solved more real engineering problems with less output. This real training environment, drawn from more than 20 specialized engineering teams and accompanied by xAI's merger into SpaceX, has become internal teaching material that external competitors cannot buy in the short term.

Tesla also contributed the automotive and robotics embedded-development exam paper, TeslaBench. The model has to rewrite code within a massive production codebase, understand mechanical, electrical and physical constraints, and pass real-time vehicle simulation tests. Grok 5 took 85.3%, beating Claude Opus 5.6's 82.7% and GPT-6.3 Astra's 82%.

However, once it leaves engineering practice, the shortcomings are immediately exposed. On the HLE-Diamond evaluation, which emphasizes complex knowledge and deep reasoning, Grok 5 scored only 60.2%, still clearly behind Claude Opus 5.6's 75.9%.

The official press release also left quite a few blanks on key delivery information. The 3.6-trillion-parameter model has no measured benchmark scores yet, details of independent evaluations in high-risk areas such as bio-risk and cybersecurity will only be disclosed in a later model card, and the demonstration of the third-generation Optimus said nothing at all about mass-production timing, price, or failure rate.

## Mobilizing 350 Helpers to Get Work Done: What Small and Mid-Size Teams Should Be Watching Closely Right Now {#section-4}

![Caption: Beta testing is by enterprise application, with long-context billed at triple the rate](/images/musk-grok-5-half-price-long-context-triple-fee/694cd655cf56561f.webp)

In the past, watching AI write code usually meant demos of Tetris or a replicated webpage. This time, SpaceX had Grok 5 coordinate more than 350 agents, combining city blueprints, NOAA seafloor terrain and tidal data, and the locations of 11,000 businesses, to directly build a playable San Francisco racing game.

Also shipped alongside it is a terminal tool supporting 3 major desktop systems. In a Linux test environment, the terminal spins up a Shell in 24.5 milliseconds, and searching 200,000 lines of history takes only 121 milliseconds; the single-turn interaction speed of the company's own multi-agent tool, Grok Bot, also improved by 25% to 40%, and the response speed of the first reply improved by about 60%.

For front-line developers, the change in workflow is already concrete: AI is shifting from "give it a prompt, get a chunk of code" to "have one orchestrating agent coordinate hundreds of sub-agents to keep running long tasks to completion," so people can do less of the babysitting supervisor work.

That said, small and mid-size teams and individual developers should absolutely avoid blindly switching their base model right now. To actually pull Grok 5 into a production environment, you first have to watch the access bottlenecks in front of you: Beta testing currently operates on an enterprise application basis, requiring you to contact the customer team to obtain access, and small teams without a large-account channel may not be able to get in smoothly in the short term.

Even if you do get testing access, the real cost of long context has to be recalculated using your own business logs. If a team is in the habit of stuffing an entire project's code or lengthy technical documents into the 1-million-token window, it must calculate monthly expenses based on the triple-billing standard that applies after the Beta ends, to avoid being misled by the half-price during the testing period.

On model selection, breaking down tasks and dividing the work is safer than a one-size-fits-all replacement. For embedded modifications, multi-agent pipelines, and routine code fixes, Grok 5 has a clear cost-performance advantage; when it comes to core modules requiring rigorous logical deduction or complex cross-disciplinary reasoning, Claude Opus 5.6 still holds a clear lead.

## Brick Worker's Take {#section-5}

![The half-price testing period is just a free sample](/images/musk-grok-5-half-price-long-context-triple-fee/f2cfd2a2344cb8c2.webp)

First they borrowed a rival's troops to drill, **then they grabbed code budgets at half price**. SpaceX moved its rocket guidance and car-making codebases straight into the training set, saving the sky-high cost of buying high-quality engineering data on the open market. Then it used its own in-house inference system to push single-card throughput up 5x — which is the only reason it dares to quote roughly 30% of competitors' prices for comparable tasks during the testing period.

For now the API is still stuck outside the enterprise-application gate, and **the 3x markup on 1-million-token long-context** is waiting to be collected once the discount window closes. Complex reasoning still lags clearly behind Claude Opus 5.6, and the new 3.6-trillion-parameter model is only 35% of the way through training.

The half-price testing period is just a free sample; **the real blade only shows once full pricing kicks in for long-context windows**.

> Source: [ifanr](https://www.ifanr.com/1706080)

> This article is based on publicly available materials, compiled with AI assistance and reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. Writes code and builds small tools day to day, and takes the time to work out the numbers that the hype around the news doesn't quite spell out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/musk-grok-5-half-price-long-context-triple-fee/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this useful, feel free to **like, "Wow," and share**, or leave your thoughts in the comments.
