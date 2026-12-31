---
title: 'AI Wrote Code Overnight, Jira Founder Woke Up and Threw It All Away'
linkTitle: 'AI Wrote Code Overnight, Jira'
date: 2027-01-01
lastmod: 2027-01-01
description: >-
  AI Wrote Code Overnight, Jira Founder Woke Up and Threw It All Away
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['AI coding', 'Jira', 'software development', 'AI agents', 'developer productivity']
search_keywords: ['AI Wrote Code Overnight, Jira Founder Woke Up and Threw It All Away']
image: '/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/cb92781cebeb17ef.webp'
---

![Cover](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/cb92781cebeb17ef.webp)

![Brick Worker dynamic signature](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/350a154f44f65d7f.gif)

# AI Wrote Code All Night, but the Jira Cofounder Woke Up and Threw It All Away

He tossed the requirements to AI before bed and let it run code all night, only to wake up to a CTO demanding answers about the thousands of dollars burned overnight — and then having to throw the entire pile of junk code away.

## AI Wrote Nearly 70% of the Code, Yet the Team's Delivery Is Stuck at the Door {#section-1}

![Caption: 69.7% of code drafted by AI, but the CI pipeline has become the bottleneck](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/cd066f7e85937958.webp)

Code generation tools are getting faster and faster, yet the overall progress bar for R&D teams often refuses to budge.

Atlassian's AI SDLC Index (Software Development Lifecycle Index), released in November, shows that across a sample of 227 companies, **AI-written code now accounts for 69.7% of merged code**. With nearly 70% of code drafted by AI, individual output speed has visibly skyrocketed.

But once you look inside the house, this seemingly favorable setup tells a different story. Atlassian has nearly 10,000 developers on staff, and as the volume of code merge requests surged, the CI pipelines that automatically run tests and build packages after submission became the chokepoint.

In the past, writing code was slow and pipelines sat idle waiting for work. Now code floods in like a released floodgate, but the testing and packaging pipes are still just as narrow — everyone can only queue up at the door.

Mike Cannon-Brookes said bluntly in a Latent Space interview that if you ask the CTO of any company with 10,000 engineers, they'll most likely share the same headache: everyone says they're faster, but overall delivery efficiency hasn't risen in tandem.

As for whether AI will turn a programmer who's already 10x more productive into a 100x programmer, Mike used a "wizard's tower" as an analogy. The high-return approaches that top developers figure out can indeed create a gap in the short term, but they'll quickly be copied and simplified by peers. **In the long run, this efficiency gap may not persist indefinitely.**

## The Myth of the Unmanned Software Factory — Why It All Fell Apart by Morning {#section-2}

![Caption: 99% accuracy in a single run, but after 1,000 consecutive runs the errors snowball](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/a5c08471f174f267.webp)

With AI already able to write code, fix bugs, run tests, and submit merge requests on its own, Silicon Valley has begun enthusiastically promoting the concept of the "Dark Factory" — the unmanned software factory. Some even envision a future where human code review can be eliminated entirely.

Jira cofounder and Atlassian CEO Mike Cannon-Brookes tried it himself in a heavy-duty way, and promptly poured cold water on the idea. He repeatedly handed tasks to agents capable of autonomously invoking tools before bed, letting them run overnight — only to wake up to a message from his CTO asking: "What on earth did you do last night?"

Burning thousands of dollars in a single night isn't even the most extreme case. Mike mentioned that across the industry, some people have burned **a hundred thousand dollars** in tokens only to realize the output was a complete disaster.

Money burned, work undone — the root cause is error snowballing. In his postmortem, Mike pointed out two fatal moves: either failing to do sufficient small-scale testing and directly scaling the task up by a thousandfold; or having what looks like 90% or even 99% accuracy in a single run, but after a thousand consecutive runs, tiny errors keep accumulating until all that's left is a pile of junk code that has to be thrown away.

Facing this loss of control, he proposed the opposite approach: **the Living Factory**. Hoping that an unmanned software factory will magically produce all your products is a bad idea. Humans must invest equal or even greater effort to continuously maintain and改造 the factory itself.

As for whether human review is still necessary, his judgment is measured: not all code needs review, but that doesn't mean none of it does. The real challenge is distinguishing which changes can be waved through directly and which ones a human must keep a close eye on.

## Enterprises Are Starting to Calculate ROI Instead of Blindly Burning Tokens {#section-3}

![Caption: Connected to a 250-billion-node knowledge graph](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/705d3a40515bdfc1.webp)

Once the frenzy of unchecked spending subsides, enterprise buyers have started hitting the brakes and running the numbers.

Atlassian's AI SDLC Index aggregates data from more than 500 engineering organizations and over 340,000 engineers. Mike revealed that the data shows **AI-related spending is declining**, as enterprises begin to seriously account for input versus output.

Beyond the money going out, engineering teams are now watching a new metric: Code Survivorship. In the past, AI-generated code was often merged and shipped as-is; now teams are far more cautious, repeatedly checking which code actually survives and which gets torn down and rewritten within days. He did clarify, however, that a single month's data is not enough to establish a long-term trend.

To keep Agents from costing too much, Atlassian is pulling out its deep engineering reserves. They spent eight years building the Teamwork Graph (connecting projects, documents, and people into an underlying enterprise collaboration network), which now has over **250 billion objects and connections**.

In some real-world cases, after connecting to this graph, the Token consumption for completing the same tasks dropped by 20%, 30%, or even over 40%. The team also distills Agent sessions into memory feedback for future queries, and testing has shown that using command-line tools saves more Tokens than connecting via MCP (Model Context Protocol).

When it comes to human-AI collaboration, they no longer blindly trust fully autonomous black boxes. In October this year, Atlassian launched AMP (Agent Multi-Persona Protocol), which breaks human-Agent collaboration into four modes: pair writing, delegated meetings, back-and-forth questioning, and looped autonomous execution—bringing collaboration back to everyday product interfaces like Jira and Trello, rather than locking everyone in front of a terminal.

## The Brickyard Is Piled with Bricks, but Who Pays the Maintenance Bill for Houses That Can't Be Built {#section-4}

![Caption: Pulling headcount without measuring code survivorship—saving hours at the cost of stability](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/93848175b334f303.webp)

As code generation gets cheaper, the genuinely hard parts of software engineering are finally surfacing.

First, there's the problem of building things nobody uses. Mike used a brickyard as an analogy: producing more and more bricks without actually building any houses—new features keep getting written, only to sit on the shelf untouched.

To address this, Atlassian built Story Factory internally. It can read native client code and replicate interfaces at the pixel level, supporting language switching, themes, and dark mode, and can **generate 20 complete 4K demo videos in one batch**, helping product teams tell their story clearly first.

Second, there's the not-yet-visible backend maintenance cost. To ease CI pipeline congestion, Atlassian is experimenting with reducing the number of tests run on each merge and instead running full test suites periodically. But Mike frankly noted that as code and components balloon, the cost of dependency updates and development environment maintenance could continue to rise—though no specific quantified figures were given during the interview.

For small and medium teams and frontline developers, three practical trade-offs are more urgent than chasing full autonomy:

- Start by correlating code survivorship with CI queue times. Don't just watch individual coding speed—see how much of the merged code actually survives and where things get stuck.
- Before running long-loop Agents, do small-step validation and set hard budget caps. A 99% accuracy rate per step can't hold up through a thousand unsupervised iterations.
- Team tool upgrades need transition steps. Mike described the transformation of 30,000 employees worldwide as "you can't go from riding a horse straight into a spaceship"—from prompts and short scripts to loop factories, it has to be done step by step at a pace teams can actually absorb.

## Brick Worker's Take {#section-5}

![Code can be auto-generated at midnight](/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/d3803e58e6c6ed3a.webp)

Open the floodgates on code generation, but **the testing funnel is still only the width of a needle's eye**. Those selling unmanned software factories only count individual coding speed, never mentioning CI gridlock or thousand-round error avalanches. Behind it all lurks a graph foundation propped up by 250 billion nodes — the faster you write, **the higher the cost of destroying and reworking dead code**.

For small and mid-sized teams without eight years of graph accumulation, **Token bills and environment maintenance costs** will get stuck right there in the backend, and a single month's spending pullback is not enough to prove the industry has reached a steady state. Rushing to cut headcount without even measuring code retention rate — you save on keyboard-hours but lose the stability of the entire pipeline.

Code can be auto-generated at midnight, **but production incidents sure as hell won't take the blame automatically**.

> Reference: [InfoQ Chinese](https://www.infoq.cn/article/dvlBk8Ef92u5bF5A4eAR)

> This article is based on publicly available information, compiled with AI assistance, reviewed and edited by the author. For reference only; it does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. Writes code and builds small tools on the side, and takes the time to crunch the numbers that the hype never quite spells out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili Space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/ai-wrote-code-overnight-jira-founder-threw-it-all-away/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or drop your thoughts in the comments.
