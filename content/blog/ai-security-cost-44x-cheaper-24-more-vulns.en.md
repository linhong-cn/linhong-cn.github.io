---
title: '44x Cheaper and 24 More Vulnerabilities: Who Pays the AI Bill?'
linkTitle: '44x Cheaper and 24 More'
date: 2026-12-30
lastmod: 2026-12-30
description: >-
  44x Cheaper and 24 More Vulnerabilities: Who Pays the AI Bill?
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['AI security', 'vulnerability scanning', 'cost efficiency', 'cybersecurity', 'AI economics']
search_keywords: ['44x Cheaper and 24 More Vulnerabilities: Who Pays the AI Bill?']
image: '/images/ai-security-cost-44x-cheaper-24-more-vulns/265c33322d31b507.webp'
---

![Cover](/images/ai-security-cost-44x-cheaper-24-more-vulns/265c33322d31b507.webp)

![Brick Worker dynamic signature](/images/ai-security-cost-44x-cheaper-24-more-vulns/4c472e14a77b2718.gif)

# 44 Times Cheaper and 24 More Vulnerabilities Found — Who's Really Paying the Bill for This AI Math?

Brick Worker

With the same budget for scanning code vulnerabilities, an open-source model found thirty-four issues in one go while its closed-source rival burned through all its money before finishing the job. Yet when it comes to the moment a team has to sign off on a production release, the model that's 44 times cheaper actually loses on reliable delivery.

## 24 More Vulnerabilities Found, But Did It Lose on Getting It Right Three Times in a Row? {#section-1}

![Caption: 24 more vulnerabilities found, but 11 fewer problems solved correctly all three times](/images/ai-security-cost-44x-cheaper-24-more-vulns/745afdf927d18084.webp)

Recently, Ara Kharazian, Chief Economist at the American fintech company Ramp, posted a set of comparison tests on social media. The team gave OpenAI, Anthropic, and DeepSeek each a $1,000 budget to scan a critical infrastructure codebase at the company.

The results were eye-catching. DeepSeek found 34 potential vulnerabilities, OpenAI's Astra found only 10, and Anthropic's Mythos found 8 — the latter two had exhausted their budgets before finishing the scan.

Ara Kharazian later said in an interview that companies with "deep pockets" can get the results they want from frontier labs, while companies on limited budgets or running frontier experiments are better served by open-source models.

But zoom in to the daily reality of code fixing, and the ledger immediately shows a different face. On December 23, model inference provider Fireworks AI published its test report for the software engineering benchmark DeepSWE v1.1. They put DeepSeek V4.1 Flash 1214 and GPT-6.3 Astra into the same set of 113 problems, each running three rounds.

Looking at cost alone, **$0.16 versus $6.98 — roughly a 44-fold difference**. But when you break down the report card using three different statistical measures, the picture flips:

On average success rate across three runs, DeepSeek scored 80.0% and GPT scored 77.8%. That 2.2-percentage-point gap is so small that even the report itself acknowledges it falls within the range of statistical uncertainty.

Relax the condition to "succeeded at least once out of three tries," and DeepSeek solved 103 problems (91.2%) while GPT managed only 94 (83.2%). The open-source model compressed the "failed all three times" problems from 19 down to 10 — its coverage is genuinely broader.

But tighten the standard to "correct all three times," and the ranking reverses completely. DeepSeek got a stable perfect score on only 71 problems (62.8%), while GPT nailed 82 (72.6%) — an advantage of 11 problems.

In the middle ground where results are "sometimes right, sometimes wrong," DeepSeek accounted for 32 problems while GPT had only 12. **One metric gets you the interview; the other determines whether you can show up to work on time.**

## A 44-Fold Price Gap — It's Not Just About the Unit Price Getting a Discount {#section-2}

![Caption: Unit prices differ by 70x, but the 44x cost gap can't be cleanly decomposed](/images/ai-security-cost-44x-cheaper-24-more-vulns/6beaee5119503c6d.webp)

When many people see a 44-fold price difference, their first reaction is that the open-source model has driven the per-million-token price to rock bottom. That's only half right.

According to publicly available pricing compiled by 21st Century Business Herald, DeepSeek V4.1 Flash's off-peak output price is $0.60 per million tokens. GPT-6.3 Astra on Amazon Bedrock costs $44 per million tokens — a unit price difference of over 70 times.

But Fireworks' report doesn't put the two models' interaction rounds and token consumption in the same table. So this 44-fold gap can't be cleanly decomposed into "what fraction comes from unit price and what fraction from efficiency."

The real accounting clarity comes from two gears that started turning when DeepSeek upgraded from its October version to the 1214 version.

The first gear is price cuts and efficiency gains running in parallel. The 1214 version simultaneously halved the token unit price while raising its completion rate on the DeepSWE benchmark from 69.6% to 80%.

The second gear is taking fewer wrong turns. For the same coding task, the old version could only read 2 source code files per turn, while the new version can read 8 in parallel — cutting interaction rounds from 164 down to 94.

If the token consumption per round stays roughly constant, halving the unit price and multiplying by a 40–50% reduction in rounds means the **total inference cost for the entire workflow drops to 25–30% of the old version** — roughly a 70% saving.

Between the model and the bill sits an entire "agent framework" responsible for tool invocation and progress management. NVIDIA CEO Jensen Huang noted at a November industry event that the same model running on a different orchestration framework will consume different numbers of rounds and dollars.

Fireworks' tests confirmed this. The same 1214 version model, placed into three different coding tool environments — Claude Code, Kimi Code, and Pi — used 40% to 50% fewer rounds per task compared to the October version. The savings come not just from lower pricing, but also from the model taking fewer detours.

But there's a key caveat: what it optimizes is the "average path," not "never making a mistake."

## The Inference Savings Just Got Rerouted Into Manual Review {#section-3}

![Caption: 284 invalid calls, completion rate drops to 21%](/images/ai-security-cost-44x-cheaper-24-more-vulns/e9aca3852bc413c4.webp)

Where exactly did the 11 questions that were "correct all three times" get stuck? The report doesn't tag each question with a failure label, but it describes two very different ways things fall apart.

The first is called "wrong answer." The answer comes out garbled, the automated tests in the repo catch it on the first run, and a cheap model can just rerun a round or two — the cost is still absurdly low.

The second is called "spinning in place," and this is the real money pit. The model never finishes the job, but it keeps calling tools and repeatedly checking itself until it burns through the entire step budget.

In the banking test run by the customer-service software company Sierra, DeepSeek's new version pushed the overall completion rate up by a few percentage points, yet across 43 tests it made 284 calls to tools that didn't even exist — the old version made just 1.

Once it falls into that kind of spinning, the test completion rate drops straight to 21%, versus 52% for the tests that ran to completion normally. The money goes out the door while the work spins in place.

A similar scene played out on the spreadsheet-handling benchmark SheetBench-50. It wrote the correct formula early on, then spent roughly 180 steps repeatedly checking itself, finally hitting the step limit and leaving two cells unfilled.

An agent that can call tools but doesn't know when to stop is **not more reliable, just busier**.

Spread the bill for this batch of questions out and the gap is even more jarring. At a rough per-call average, running 113 questions across three rounds cost DeepSeek about $54 in total inference fees, versus roughly $2,366 for GPT.

To net those extra 11 "correct all three times" questions, on average a team has to pay about $210 for each additional reliably delivered item.

Whether that $210 insurance policy is worth buying depends on who inspects the goods after the work is done.

On the vulnerability-identification benchmark PWNBench, DeepSeek averaged $5.28 across four attempts and identified 42% of known vulnerabilities; Google's Gemini 4 Argon spent $155 and identified 43%.

On the surface, spending nearly 29 times more buys just one extra percentage point — but the report specifically notes that Gemini identified a higher share of high-severity vulnerabilities. For a security team, missing the single most lethal one costs far more than finding ten extra edge-case issues.

Code that runs also doesn't mean code that can be merged into main. On the advanced software-engineering benchmark Senior-SWE Bench, DeepSeek's functional correctness rate was 47.3%, but of that working code, only 37% passed implementation-quality checks.

Look back at Ramp's viral $1,000 vulnerability-scanning test and you can see the fine print. **The 34 were only "potential" vulnerabilities** — verifying which were real, filtering out false positives, assigning severity, and reproducing each one all had to be checked by engineers, one by one.

Ramp's original post also specifically cautioned that the test used a hosted, tool-restricted version on U.S. servers, and that the additional engineering and deployment overhead had to be counted separately.

The cheap model didn't eliminate cost — it just converted the compute bill into a manual-acceptance bill.

## Don't Just Look at the Per-Million-Token Price — Ask Who Signs Off {#section-4}

![Caption: Inference fees saved, verification costs not saved at all](/images/ai-security-cost-44x-cheaper-24-more-vulns/d5b16cf4050760a4.webp)

By this point, put the report's own position into the ledger as well. Fireworks AI sells model inference services — the stronger open-source models perform, the better its revenue looks.

Still, the fact that it laid out the "71 versus 82" all-three-times-correct data that's unfavorable to itself suggests the underlying data can withstand cross-checking. Readers should just be clear that it's ultimately a commercial report, not an independent audit.

Fireworks co-founder and CEO Lin Qiao said in a December 8 conversation with Fortune that training open-source models on proprietary data can cut costs to one-fifth or even one-tenth of the original.

The fine-tuning and training money really is saved, but the pre-launch verification cost doesn't get saved by a single cent.

Deciding whether a team should pick the $0.16 option or the $6.98 one comes down to three things: Can errors be caught immediately by an automated script? If caught, is rerunning expensive? And if one slips through, how much does the business lose?

If the repo has thick unit-test coverage and fixing an ordinary bug means running a script to know pass or fail, then a cheap open-source model that's 44 times cheaper, tried a few extra times, is genuinely saving money.

But if you're doing high-risk security audits or changing core accounting logic, where every output has to be eyeballed by a senior engineer, the few cents saved per call will quickly be paid back — with interest — in labor and rework.

It's time to change the unit of pricing on the procurement invoice from "how much per million tokens" to **"how much per accepted deliverable,"** counting retries, manual review, and fallback costs.

What decides which path to take has never been a model leaderboard ranking — the key is who's willing to sign the delivery slip at the end.

## Brick Worker's Take {#section-5}

![Caption: Open-source models have blown through the inference/trial-and-error price floor, but the engineering delivery price is still sitting right where it was](/images/ai-security-cost-44x-cheaper-24-more-vulns/fe333bc8da366b75.webp)

Open-source models have only **blown through the inference/trial-and-error price floor** — the engineering delivery price is still sitting right where it was. A single off-target run is 44 times cheaper, but getting all three right leaves you eleven steps short of closed-source. Even trickier are the idle loops and latent false positives: **every dollar saved on compute gets handed right back to manual review**.

When your automated tests are thick enough and failed cases can be re-run cheaply, **low-cost multi-round trial and error** really does save money. But for high-risk vulnerability audits or changes to core systems, verification costs dwarf inference fees. Procurement decisions have to be priced against **each accepted deliverable** — without acceptance testing as a backstop, don't push it into production.

> Sources: [Huxiu](https://www.huxiu.com/article/4917169.html), [China News Service (Jingwei)](https://news.qq.com/rain/a/20261230A06ZHU00)

> This article is compiled from public sources with AI assistance, reviewed and edited by the author. For reference only — not investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. Writes code and builds small tools by day, and takes the time to work out the math that the hype around a news story leaves out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/ai-security-cost-44x-cheaper-24-more-vulns/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this useful, feel free to **like, share, and pass it on**, or leave your thoughts in the comments.
