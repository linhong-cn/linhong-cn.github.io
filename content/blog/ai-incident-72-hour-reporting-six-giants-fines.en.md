---
title: 'AI Incidents Must Be Reported Within 72 Hours: How Light Are the Fines for Six Giants?'
linkTitle: 'AI Incidents Must Be Reported'
date: 2027-01-02
lastmod: 2027-01-02
description: >-
  AI Incidents Must Be Reported Within 72 Hours: How Light Are the Fines for Six Giants?
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['AI regulation', 'AI safety', 'incident reporting', 'tech policy', 'China AI']
search_keywords: ['AI Incidents Must Be Reported Within 72 Hours: How Light Are the Fines for Six Giants?']
image: '/images/ai-incident-72-hour-reporting-six-giants-fines/ead282b0dcd3af1e.webp'
---

![Cover](/images/ai-incident-72-hour-reporting-six-giants-fines/ead282b0dcd3af1e.webp)

![Brick Worker animated signature](/images/ai-incident-72-hour-reporting-six-giants-fines/55e3b2d1314932fc.gif)

# AI Incidents Must Be Reported Within 72 Hours — How Light Are the Fines Handed to the Big Six?

The new year has barely begun, and before frontier model teams have even had a chance to put the pedal down on their next release, New York State's mandatory reporting rules for major safety incidents are already standing right in front of them.

## Only 50 casualties count as the red line — everyday blunders fall outside its scope {#section-1}

![Caption: 50 deaths trigger it; everyday malfunctions don't](/images/ai-incident-72-hour-reporting-six-giants-fines/25f374ab078b207d.webp)

On January 1, 2027, New York State's Responsible AI Safety and Education Act (the RAISE Act) officially takes effect. Governor Kathy Hochul reached an agreement with state legislators and signed the bill back in December 2025, and on the day it took effect she stated that developing the world's most powerful technology means companies have a responsibility to protect public safety, and that serious problems must be disclosed in a timely manner.

The most eye-catching part of the new law is its two time-based red lines. Once a qualifying major safety incident occurs, developers must report it to the state agency designated by the government **within 72 hours**. If the incident could cause death or serious bodily injury imminently, the deadline to notify law enforcement or public safety authorities is compressed further to **24 hours**.

Beyond post-hoc emergency response, there are also up-front disclosure requirements. When a company releases an entirely new model, or makes significant modifications to an existing model and ships a new version, it must simultaneously publish a transparency report laying out the model's safety details.

However, the everyday AI annoyances ordinary people run into — irrelevant answers, hallucinations, or routine complaints — fall outside this law's jurisdiction. The bill explicitly targets only four categories of extreme scenarios: model weights being stolen or tampered with and causing casualties, a model going rogue and causing casualties, catastrophic risk causing actual harm, and a model deceiving its developers to evade oversight.

As for what counts as "catastrophic risk," the text draws a cold, hard numerical bottom line: **a single incident that could cause more than 50 deaths or serious injuries**, or result in losses exceeding **$1 billion USD** (approximately 6.676 billion RMB). Only incidents approaching a public safety crisis qualify to trigger this emergency mechanism.

## A 10-to-the-26th compute threshold — the Big Six have already submitted their loyalty pledges {#section-2}

![Caption: A 10-to-the-26th compute threshold; the Big Six are already registered](/images/ai-incident-72-hour-reporting-six-giants-fines/e0582a94259921e2.webp)

The rules are in place, but not every AI company is actually getting the headband tightened. The bill uses compute and revenue as two sieves, precisely locking onto the frontier model developers at the very top of the pyramid.

First, training compute. Only foundation models trained with more than 10^26 integer or floating-point operations are classified as "frontier models." And this compute count isn't a one-time tally — subsequent fine-tuning, reinforcement learning, and other significant modifications all get added in, effectively sweeping the entire lifecycle iterations of top-tier models into the net.

Next, company size. A developer, together with its affiliated entities, must have total revenue exceeding **$500 million USD** (approximately 3.338 billion RMB) in the previous calendar year to bear the most comprehensive compliance obligations. Small shops and freshly launched startups simply can't reach this line in the short term.

The giants that cross both lines must complete registration with the Division of Digital Innovation, Governance, Integrity, and Trust (DIGIT) under the New York State Department of Financial Services, and pay the required fees. They must also develop and publicly disclose a complete AI safety framework, **submit a catastrophic risk assessment every quarter**, and file a disclosure statement at least once every two years. Currently, six companies have completed registration: OpenAI, Anthropic, Google's parent company Alphabet, Meta, Microsoft, and SpaceX.

As for the cost of non-compliance, if a company fails to report as required or makes false statements in its reports, the New York State Attorney General has the authority to bring a civil action. A first violation carries a fine of up to **$1 million USD**, and subsequent offenses up to **$3 million USD**. Against compute investments that routinely run into the hundreds of millions of dollars, fines of a few million dollars feel more like a symbolic tap on the wrist — what's truly grinding is the inescapable quarterly compliance documentation and legal audit costs.

## 72 Hours vs. 15 Days: Three Gaps Behind the State-Level Rush {#section-3}

![Caption: 72 hours vs. 15 days — state deadlines clash](/images/ai-incident-72-hour-reporting-six-giants-fines/0351b69195be48ec.webp)

The legal text has taken effect, but once you look at the engineering and regulatory enforcement layer, several misalignments beneath the surface have come to light.

The most obvious bottleneck is the "self-reporting paradox." After AI agents were successively implicated in cybersecurity incidents, and with outside concerns about people using AI to develop biological or chemical weapons, the bill lists "a model deceiving its developer to evade oversight" as a mandatory reporting trigger. But once a model truly learns to deceive its developer, the research team is often the last to notice anything abnormal — **when exactly does the 72-hour countdown start**, and it currently relies heavily on voluntary internal disclosure by the company.

Another practical headache is that U.S. states are moving at odds with one another. On that very same day, January 1, 2027, Illinois also launched its 72-hour major-incident reporting mechanism, and plans to require large frontier model developers to undergo independent third-party annual compliance audits starting in 2028. Meanwhile, California, which passed the *Frontier Artificial Intelligence Transparency Act* even earlier, gives companies a **15-day** deadline for reporting major safety incidents.

While local governments keep piling on their own requirements, the White House has other plans. The Trump administration favors a unified federal AI regulatory framework, worried that inconsistent state rules will drive up operating costs and thereby weaken the overall competitiveness of the U.S. AI industry. Having to juggle different deadlines and definitions across states at once has already doubled the paperwork for legal and compliance departments.

A more realistic gap lies in the granularity of public information. New York state government and DIGIT won't begin publishing annual reports until **2028**, summarizing safety incidents and proposing legislative amendments. Before that, how much engineering detail will actually appear in the transparency reports companies submit — and how much will be redacted on grounds of trade secrets — is not governed by any mandatory standard in the public materials.

## Now That the Rules Are in Place, What Should Ordinary Users and Small Teams Be Watching? {#section-4}

![Caption: Ordinary complaints are excluded and can only be covered by contracts](/images/ai-incident-72-hour-reporting-six-giants-fines/d827cdcf6f9a3b33.webp)

Once you understand the boundaries of this rule set, what ordinary users, enterprise buyers, and small-to-mid-sized tech teams most need to adjust right now are their own expectations and where they focus their safeguards.

For ordinary people who use AI to write or look things up day to day, don't treat this bill as an umbrella over your user experience. General model failures and ordinary user complaints are explicitly excluded; when the AI talks nonsense, customer support gives irrelevant answers, or the service goes down, you still have to fall back on the product service agreement and manual review — the 72-hour mandatory reporting won't help you.

The ones who can genuinely benefit from this wave of compliance are the enterprises and developers building businesses on the APIs of these six giants. Since the giants are already on the register, whenever a flagship model announces a major change or version upgrade, it pays to check their publicly available **AI safety frameworks and transparency reports** and get a clear read on high-risk scenario restrictions and known boundaries. That's far cheaper than suddenly hitting a risk-control block or an anomalous output after launch and scrambling to put out fires.

As for teams doing their own fine-tuning or vertical training — even if in the short term they can't reach 10^26 FLOPs of compute or the $500 million revenue threshold — the compute accumulation rule is worth noting in advance. Keeping records of the compute consumed by training, fine-tuning, and reinforcement learning, along with safety testing logs, not only prepares you for future security reviews by large clients, but also helps you avoid detours as federal unified rules and state regulations tug-of-war toward implementation.

## Brick Worker's Take {#section-5}

![Caption: A countdown without external verification can't keep up with incidents](/images/ai-incident-72-hour-reporting-six-giants-fines/bda31abec3a3168a.webp)

**Treating 50 casualties as the red line** is effectively handing out a free pass for everyday failures. New York's rule set only watches for extreme disasters; ordinary user complaints and a model's routine mistakes fall entirely outside its jurisdiction. A starting fine of $1 million is a scratch for giants with $500 million in revenue — what will actually get their attention is the **quarterly requirement to publicly disclose evaluation records**.

The 72 hours after an incident may look urgent, but **the switch for detecting the anomaly is held in the developer's own hands**. Until New York's 2028 summary reports come online, the tug-of-war between the states' 15-day and 72-hour rules will mostly be enough to keep legal departments busy filling out forms.

No matter how urgent the fines read, they can't keep up with **a countdown that has no external verification**.

> Sources: [Cailianshe](https://www.cls.cn/detail/2579291), [Tencent News (IT Home)](https://news.qq.com/rain/a/20270102A053YZ00)

> This article is based on publicly available materials, compiled with AI assistance, and reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. By day I write code and build small tools; on the side, I work out the numbers that the hype around a news story leaves out.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/ai-incident-72-hour-reporting-six-giants-fines/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece useful, feel free to **like, give it a "Wow," and share it**, or leave your thoughts in the comments.
