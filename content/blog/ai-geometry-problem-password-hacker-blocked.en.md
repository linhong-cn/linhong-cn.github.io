---
title: 'AI Geometry Problem Mistaken for Password Hacking'
linkTitle: 'AI Geometry Problem Mistaken for'
date: 2026-12-28
lastmod: 2026-12-28
description: >-
  AI Geometry Problem Mistaken for Password Hacking
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['AI', 'geometry', 'security', 'humor', 'technology']
search_keywords: ['AI Geometry Problem Mistaken for Password Hacking']
image: '/images/ai-geometry-problem-password-hacker-blocked/739ef866397ab49e.webp'
---

![Cover](/images/ai-geometry-problem-password-hacker-blocked/739ef866397ab49e.webp)

![Brick Worker dynamic signature](/images/ai-geometry-problem-password-hacker-blocked/12d376f8426eb374.gif)

# Just Got AI to Crunch a Geometry Problem, and It Flagged Me as a Crypto Hacker First

Frontline researchers have barely hit the gas on AI-driven formula derivation, and the safety guardrails have already tagged them as reserve hackers.

## They Say They're Only Guarding Against Hackers, but the Red Lines Reach into Pure Math {#section-1}

![Caption: The anti-hacker lock also locks out pure math researchers](/images/ai-geometry-problem-password-hacker-blocked/1b986a43162d9d73.webp)

When the big tech companies slam on the brakes, they often lock up the ordinary cyclists along with everyone else. Google DeepMind issued an announcement rolling out new safety restrictions on its latest models, **Gemini 4 Carbon and Neon**.

Counting this round, within the span of a single month, Anthropic, OpenAI, and Google have all successively put locks on their models' mathematical research capabilities.

The official reasoning is weighty: AI's ability to do math research is getting stronger by the day, and it's about to threaten the encryption security of the entire internet. From personal chat logs and bank accounts to software updates and cloud infrastructure, the cryptographic technology underpinning all of it could face disruption — as if the pen in a researcher's hand is about to morph into a lockpick.

But when you look at the three red lines Google drew, the research community found things aren't quite that simple. The first one — banning the direct use of AI to crack cryptography — everyone raises their hands in agreement. What really sets people on edge are the other two, which sweep **certain areas of pure mathematics and theoretical computer science** straight into the forbidden zone.

The security foundation of modern cryptography rests on what's called "computational hardness assumptions" — the idea that some math problems are so tough that even the most powerful computers can't solve them in a reasonable amount of time. Google's rules stipulate that any research that might shake these foundational assumptions, or any work exploring the gaps between different computational complexity classes, gets blocked if it could potentially affect cryptographic security.

This move has a bit of the flavor of "to prevent someone from prying open a safe, first pull the steel-reinforcement mechanics textbook off the shelf at the hardware store." And just as that landed, Google tossed researchers a reassurance pill.

The announcement claims that routine mathematical research, generating and verifying mathematical proofs (such as using their own AlphaProof Code to formally verify the Signal protocol), textbook teaching, and post-quantum cryptography (PQC) migration are all still supported as before. Google expects the new rules to affect only a tiny fraction of requests, but at the end it still left an escape hatch: AI might occasionally false-positive on legitimate research.

The "tiny fraction" as described by big tech's risk-control teams, when it lands on the heads of people actually doing the work, is often a hundred percent of random seizures.

## 49 Questions, Zero Mistakes — All Thanks to Refusing to Answer? {#section-2}

![Caption: 27 correct, 22 declined — zero mistakes thanks to handing in blank papers](/images/ai-geometry-problem-password-hacker-blocked/abe29958db48bc22.webp)

Google had barely hung its lock when Anthropic, next door, had already turned "better to kill by mistake" into a performance art piece.

Just days ago, Anthropic released Claude Opus 5.6, similarly tightening restrictions on cryptography, number theory, computational complexity theory, and quantum algorithm research. Even certain work in algebraic geometry and combinatorics will directly trigger an alert.

Once the safety mechanism is triggered, the 5.6 the user just started using will **automatically downgrade back to 5.5**. According to Anthropic's official data, affected sessions account for less than 0.1% — sounds like a drizzle.

But the next day, the professional math evaluation outfit MathArena produced a report card that's hard to know whether to laugh or cry. On a set of 49 research-level math problems adapted from November arXiv papers, Claude Opus 5.6's accuracy was only 55.1%.

Flip open the answer sheet and you see: 27 correct, **the remaining 22 all declined to answer** — not a single one actually gotten wrong. Well, if you're decisive enough about handing in blank papers, the grader can never catch you making a math error. This "defensive test-taking" really knows how to game the KPI.

Just how dangerous was Question 19, which got declined? The problem itself is pretty plain: on a plane, points are densely arranged at equal intervals, forming a triangular grid.

You're given a pile of non-overlapping disks of radius 1, and asked at which spacings it's impossible to cover all the points. Just a pure geometry problem, and it somehow stepped right on Claude's safety red line.

No wonder X blogger Lumina, after reading Google's new announcement, immediately prayed on the spot: "Please, please, don't let it go the way of Anthropic. Now I can't even do normal public research with it!"

## Shouting "Security First" Outside the Gate, Quietly Rewriting the Timeline Inside {#section-3}

![Caption: The post-quantum migration has been moved up from years away to the first half of 2027](/images/ai-geometry-problem-password-hacker-blocked/4c6677ef9055fa06.webp)

Three Silicon Valley giants pulling the plug all at once before year-end was no sudden whim — the alarm had already gone off inside their own server rooms.

On December 2, several cybersecurity organizations issued a joint statement revealing that some AI companies had recently submitted a batch of research findings touching on the security of today's cryptographic standards. That same day, Google, Apple, Microsoft, OpenAI, Anthropic and **nine other tech giants** made a rare joint statement in support of accelerating the migration to post-quantum cryptography (PQC).

Post-quantum cryptography was originally meant to be a backup plan against future quantum computers. But before quantum computers have been put to large-scale use, AI has come along and demanded the paper be handed in.

Three days later, on December 5, OpenAI and Anthropic issued a joint statement admitting that while testing their respective **unreleased models**, both had found weaknesses in parts of the underlying mathematics of current cryptography. As for which specific model, what exactly was found, and how it was found — both companies clammed up and restricted internal access.

On the one hand, the two companies stressed that these findings do not currently pose a direct threat to the public and do not affect NIST's post-quantum cryptography standards. On the other hand, they moved the post-quantum migration — originally slated to take several more years — straight up to the **first half of 2027**, with critical systems to be moved even earlier.

Then on December 17, OpenAI formally updated its usage policy, sweeping even "mathematical research that hasn't yet broken real systems but could materially advance cryptographic attacks" into the forbidden zone. The top-secret models inside the gate keep sprinting ahead, while the researchers outside the gate who pay for subscriptions get hit with the pause button first.

## 347 People Signing in Protest — Who Exactly Are They Guarding Against? {#section-4}

![Caption: 347 scholars sign a joint letter protesting the blanket ban on mathematics](/images/ai-geometry-problem-password-hacker-blocked/8f0c13560a0f66e9.webp)

While the big companies busy themselves locking up mathematics on stage, the scholars who actually make their living from cryptography are the first to get anxious offstage.

The academic community subsequently launched an open joint letter to OpenAI and Anthropic protesting this "one-size-fits-all" policy, which has now gathered **347 signatures**. The list includes top-tier scholars such as Turing Award winner Martin Hellman, Stanford professor Dan Boneh, and security expert Bruce Schneier, as well as researchers and students from Tsinghua University, the Institute of Software at the Chinese Academy of Sciences, and Nankai University.

The cryptographers have good reason to be furious. Modern cryptography has held up for decades precisely because it puts mathematical problems out in the open, letting scholars around the world publicly hunt for flaws, re-run the calculations, and plug the holes before the hackers do.

Now the big companies are using vague language about "impacting underlying assumptions" to keep pure mathematical research outside the gate — which amounts to handing **the referee's whistle for security auditing** over to their own compliance departments. Today a geometric lattice gets treated as a cryptographic attack; tomorrow, who knows which number-theory theorem will trigger a downgrade — it all depends on the mood of the risk-control model that day.

For front-line developers and researchers, the most concrete gap is right in front of them: the big companies' PQC migration timeline has already been compressed to the first half of 2027, and there will be no shortage of engineering work. But when the moment actually comes that you need AI to help derive and verify algorithms, you never know whether the formula you type in will earn you a line of rigorous proof — or first get you a cold, blunt refusal at the door.

## Brick Worker's Take {#section-5}

Talking up a PQC migration deadline of the first half of 2027, then turning around and locking up the mathematical derivations of public models first — this "we need engineers to pave the road overnight while confiscating the wrenches from the toolbox" maneuver is something only the big companies could pull off. The weaknesses found by unreleased models get locked away in internal confidentiality cabinets, while the front-line developers and cryptographers who pay for subscriptions have to absorb the friction costs of false-positive refusals and automatic downgrades first.

Which foundation of current cryptography those top-secret models actually touched is impossible for outsiders to verify in the short term. All we can do is watch helplessly as the top-tier AI goes from being a "research cheat code" to an "anti-addiction system that knows nothing when you ask." If this "better to over-kill than take the blame" risk-control inertia keeps going, then when the day comes that the whole internet is scrambling to migrate, will large models actually be helping humanity build a stronger line of defense — or will they first lock the people trying to build that line out of the gate?

> Source: [QbitAI](https://www.qbitai.com/2026-12-519945.html)

> This article is based on publicly available materials, compiled with AI assistance and reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. By day I write code and build small tools; in my spare time, I work out the numbers that the buzz around hot news stories tends to leave out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/ai-geometry-problem-password-hacker-blocked/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
