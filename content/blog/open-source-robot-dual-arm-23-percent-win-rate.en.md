---
title: 'Open-Source Robots Aren''t Factory-Ready Yet: Dual-Arm Swap Wins Only 23.08%'
linkTitle: 'Open-Source Robots Aren''t Factory-Ready Yet:'
date: 2026-12-29
lastmod: 2026-12-29
description: >-
  Open-Source Robots Aren't Factory-Ready Yet: Dual-Arm Swap Wins Only 23.08%
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['open-source-robotics', 'dual-arm-manipulation', 'embodied-ai', 'robot-deployment', 'benchmark-evaluation']
search_keywords: ['Open-Source Robots Aren''t Factory-Ready Yet: Dual-Arm Swap Wins Only 23.08%']
image: '/images/open-source-robot-dual-arm-23-percent-win-rate/5f194130d4c598c2.webp'
---

![Cover](/images/open-source-robot-dual-arm-23-percent-win-rate/5f194130d4c598c2.webp)

![Brick Worker animated signature](/images/open-source-robot-dual-arm-23-percent-win-rate/47fbf634b12bef9f.gif)

# Open-Source Robots Shouldn't Rush Into Factories — Swap to a Dual-Arm Setup and the Win Rate Drops to Just 23.08%

The folks working on embodied intelligence were just about to pop the champagne over the news that an open-source real-robot win rate had doubled — until they scrolled two lines down to the cross-hardware benchmark table and quietly pushed the cork back in.

## How Did a 5-Billion-Parameter Open-Source Model More Than Double the Win Rate? {#section-1}

![Caption: How did a 5-billion-parameter open-source model more than double the win rate?](/images/open-source-robot-dual-arm-23-percent-win-rate/f8930b25f0096dd8.webp)

On the morning of December 28, the embodied intelligence company Dexmal released and open-sourced its general-purpose robot foundation model, DM1.0-Flash. The model weights and inference code went straight up on GitHub and Hugging Face — anyone can pull them down and give it a run. In a scene where tens of billions or even hundreds of billions of parameters are flying around, 5 billion parameters sounds like a lightweight contender, with a bit of a "small but pretty" vibe.

But once the real-robot report card came out, plenty of heavy-asset models probably had to rewrite their slide decks overnight. According to the zero-shot real-robot evaluation disclosed by Dexmal, the model covered 178 tasks across a total of 534 trials, succeeding 336 times, for an **overall success rate of 62.92%**. Compared to the previous-generation DM0.5's 24.16%, that's a jump of a full 38.76 percentage points — a total upgrade from a pea shooter to a cannon.

A lot of peers' first reaction was probably "was this just brute-forced with more compute?" This time they actually took a different route. From the pretraining stage, DM1.0-Flash folds vision, language instructions, reasoning, and actions into a single unified policy, made up of a vision-language backbone of roughly 4 billion parameters and an action expert of roughly 800 million parameters, supporting "thinking while acting."

For a long time, a lot of robots doing tasks were like a patchwork crew whose departments never talked to each other. The eyes see a cup, the brain understands the instruction, the hands and feet go grab the thing — all stitched together in series, and the moment a frame drops, everything freezes on the spot. Now it can, under a single policy, judge task progress while planning the next step and generating continuous actions — **the brain and the hands are finally plugged into the same network cable**.

## How Much Time Does "Thinking While Acting" Save, and How Much Data Did the Backend Consume? {#section-2}

![Caption: How much time does "thinking while acting" save, and how much data did the backend consume?](/images/open-source-robot-dual-arm-23-percent-win-rate/3d4a2ac9ddca4aac.webp)

To prove that "thinking" isn't just a decorative buzzword from the launch event, Dexmal released a set of on/off comparisons. With the reasoning function enabled, the real-robot success rate was 62.92%; turn reasoning off and the success rate immediately slides to 54.87% — **a gap of 8.05 percentage points**. That drop of more than eight points is the dividing line between a robotic arm that thinks on its feet and one that flails with its eyes closed.

What gives frontline engineers even more of a sigh of relief is that working speed no longer has to be propped up by 2x-speed editing. The evaluation shows that DM1.0-Flash takes an average of **64.25 seconds** to successfully complete a single task. For comparison, Skydive needs 264.71 seconds, and GPT-6.3 Astra goes all the way up to 1028.37 seconds.

Over a thousand seconds just to pick up one object — on a job site the foreman would have already slammed his hard hat on the ground. If you also factor in the time spent retrying failures, DM1.0-Flash **can successfully complete 24.86 tasks per hour**, which is 6.3 times Skydive and 11 times GPT-6.3 Astra. In real-robot testing, you're not afraid of a model occasionally messing up — what you're most afraid of is it messing up and then moving at a snail's pace, turning out two or three jobs an hour when it can't even earn back the electricity bill for the server room.

It looks effortless on the surface, but the compute and data fed in behind the scenes are the real "heavy assets." The pretraining stage consumed over 1 million hours of multi-source robot data, covering first-person videos, UMI manipulation data, multi-embodiment trajectories, and simulation data — all a solid foundation burned through the hard way.

Static feeding alone wasn't enough, so Dexmal also built 1,564 manipulation tasks in MuJoCo and Isaac Sim. Whenever the model stalls or drifts during training, an expert policy immediately takes over to correct it, then the corrective actions and observations are fed back into the model for updates. It's like having a veteran driver in the passenger seat who doesn't take overtime pay — the moment the steering wheel drifts, he yanks it straight and jots it into the mistake notebook. That's what holds up the floor for a 5-billion-parameter model.

## How Far from Being an "All-Purpose Worker"? Swap the Hardware and the Cracks Show {#section-3}

![Caption: How Far from Being an "All-Purpose Worker"? Swap the Hardware and the Cracks Show](/images/open-source-robot-dual-arm-23-percent-win-rate/b2896d50deba3f01.webp)

Looking purely at fine-grained manipulation, DM1.0-Flash does cure quite a few of the previous generation's chronic problems. Of the 18 operation categories covered by the 178 tasks, 17 saw success rates higher than DM0.5. Stacking tasks jumped from 15.8% to **64.9%**, and dual-arm handover shot up from 9.5% to **57.1%** — finally, handing something over doesn't look like a slapstick comedy routine of thrown balls.

But the moment the stage moves from "familiar faces" to unfamiliar hardware, reality dumps a bucket of cold water without warning. In a zero-shot transfer evaluation across 8 robot configurations and 78 tasks, without any model-specific fine-tuning, DOS W1 reaches 88.46%, Franka gets 69.23%, and YAM sits at 60.26%. These common configurations perform respectably — the sort of thing that can show up and get to work with the bag still on its shoulder.

But when it runs into the SO-101 and NexArm heterogeneous dual-arm combination it never saw during training, **the success rate plummets straight to 23.08%**. Fewer than three successes out of ten attempts — if you took this to an intern's full-time conversion review, HR wouldn't even bother taking the evaluation form. This is also a wake-up call for teams hoping to "freeload" the open-source code: a general model is no master key, and it still gets bad reactions to the local conditions when it meets hardware pieced together from different brands.

More realistically, although the weights and inference code have been put up on an open-source repository, the million-hour data foundation and the thousands of simulation correction environments that underpin this performance are not part of the free gift package. Small and mid-sized teams that take the code home only save the trial-and-error period of building an architecture from scratch — on-device compute deployment, sensor calibration, and data fine-tuning for specific configurations are all unavoidable. As for the difficulty distribution of the 178 evaluation tasks and the commercial boundaries of the open-source license, the public disclosures haven't yet provided complete details.

## Passing Sixty Percent in the Lab — What Bill Do You Have to Run to Get onto the Factory Floor? {#section-4}

![Caption: Passing Sixty Percent in the Lab — What Bill Do You Have to Run to Get onto the Factory Floor?](/images/open-source-robot-dual-arm-23-percent-win-rate/7bad6d8d8df38ed9.webp)

Translate the real-robot test sheet into a commercial ledger, and a 62.92% pass rate with 24.86 effective outputs per hour absolutely counts as first-tier combat power in today's embodied intelligence circle. At the very least, it proves that "thinking while doing" is acceptable in terms of on-device latency, and that this is no longer a self-indulgent toy that can only produce edited highlight reels in the lab.

But the passing line in a paper and the KPIs on a factory floor are simply not the same scoring standard. An overall success rate just over sixty percent, flipped around, means **nearly four out of ten attempts still crash and burn**. Put that on a real production line, and this error rate means there has to be a dedicated person standing right beside it, ready to clean up the mess at any moment — the labor costs you saved get poured straight back into after-sales service and maintenance.

So the first ones to get fed by this wave of open-source dividends are actually university labs and algorithm teams that already hold data on specific configurations. They essentially get a free off-the-shelf chassis that has been pre-warmed on a million hours of data with inference and action fully integrated; they take it home, fine-tune it for their own robot arms, and save a mountain of GPU bills for training models.

As for the bosses who expect to "pull the open-source code today and put the robot arm on the production line tomorrow to replace the veteran workers," they'd better put their abacus away early. The technology has indeed taken a giant leap forward, but between "the real robot can move" and "reliably makes money," what still stands in the way is expensive data engineering and the countless edge cases of the physical world.

## Brick Worker's Take {#section-5}

The open-source weights had barely been uploaded to the code repository when Moments was already setting off fireworks in advance for embodied intelligence — but the production-line bosses actually writing the checks can't smile at all when they see the 23.08% win rate on heterogeneous dual arms. Algorithm teams rode this wave of open source to save the GPU bills of million-hour pretraining and rack up plenty of industry buzz, and the ones who end up picking up the tab for sensor calibration and configuration-specific fine-tuning are still the front-line integrators who bought the code only to find the robot arm still "blinding its way around an elephant" on the table.

A 62.92% pass rate in the lab is indeed far more respectable than the previous generation, but on a piece-rate factory floor, nobody claps for a forty-percent failure rate — you can't exactly station a foreman next to every robot arm whose sole job is to shout "start over." Until the commercial boundaries of the open-source license and the real timeline for real-robot fine-tuning are figured out, anyone who truly believes the fairy tale of "download and use right away" will end up, at best, paying out of pocket to run a free stress test for the open-source community — is this really cost reduction and efficiency gains, or is it paying money to hire an electronic grandpa who needs to be waited on by hand?

> Sources: [Sina Tech](https://finance.sina.com.cn/tech/shenji/2026-12-28/doc-inkfshhn6141991.shtml), Science and Technology Daily

> This article is based on publicly available materials, compiled with AI assistance, and reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. By day I write code and build small tools; in my spare time, I work out the numbers that the buzz around the latest headlines leaves unexplained.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/open-source-robot-dual-arm-23-percent-win-rate/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece helpful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
