---
title: 'CodeBuddy Renamed WorkBuddy Code 5.0: Adds Sandbox, Removes Step-by-Step Authorization'
linkTitle: 'CodeBuddy Sandbox'
date: 2026-12-15
lastmod: 2026-12-15
description: >-
  CodeBuddy becomes WorkBuddy Code 5.0 with a security sandbox that removes per-step authorization, but skipping confirmations shifts risk to post-run verification.
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['WorkBuddy Code', 'CodeBuddy']
search_keywords: ['WorkBuddy Code', 'CodeBuddy 5.0', 'CodeBuddy sandbox']
image: '/images/codebuddy-sandbox-authorization/d911ebee47f4b6ff.webp'
---

![Cover](/images/codebuddy-sandbox-authorization/d911ebee47f4b6ff.webp)

*CodeBuddy is renamed and version 5.0 adds a sandbox — and now you don't have to approve things one by one*

When you write code with an AI coding assistant, the most annoying thing usually isn't that it's slow — it's that every time it runs a command or edits a file, a dialog pops up on screen asking you to click "Approve."

Your hand stays parked on the confirm button and your rhythm gets broken every few seconds; yet if you switch auto-execution fully on, you worry it'll trash your local environment along the way.

Tencent Cloud has renamed CodeBuddy to WorkBuddy Code and shipped a major version upgrade at the same time — and it pairs "introduce a security sandbox" with "no user approval required for each step." That sounds like adding a layer of isolation, but in practice it takes away one confirmation.

## A new name, plus a sandbox: the confirmations on your hands are saved first {#section-1}

<figure><img src="/images/codebuddy-sandbox-authorization/bc3d48b4ecc6c4c3.webp" alt="Sandboxed, isolated execution — your hand is no longer tied to the confirm button"><figcaption>Sandboxed, isolated execution — your hand is no longer tied to the confirm button</figcaption></figure>

Tencent Cloud announced the change on the afternoon of December 15: the former Tencent AI coding assistant CodeBuddy is officially renamed WorkBuddy Code, shipping alongside a **5.0** major version upgrade. The core change is the introduction of a security sandbox with **no per-step user approval**, and existing CodeBuddy users can upgrade directly.

Put those pieces together and the thing that grabs attention isn't the version number jumping to 5.0, nor the name changing from CodeBuddy to WorkBuddy Code — it's the combination of "security sandbox" and "no per-step approval."

In tools like this, confirmation dialogs exist because the assistant performs real actions on your machine. Editing code, running tests — every step could touch your working directory and system environment.

In the past, the way to avoid mistakes was human supervision: every time the tool wanted to move forward a step, it stopped and waited for you to click Allow. When a task ran long, you were chained to the screen acting as an approver.

The security sandbox carves out a separate space for the tool to work in. Instead of operating directly in your exposed local environment, it locks the execution process inside an isolated space. With that layer of isolation, the tool can drop the old "ask before every step" flow and let itself run a whole chain of actions inside without you.

The "Work" that shows up in the new name actually lines up with this way of running. CodeBuddy sounded more like a partner handing you code on the side; WorkBuddy Code, paired with an environment that can execute tasks continuously, clearly shifts the emphasis toward "taking a whole job off your hands and finishing it."

## What's saved isn't approval — it's that one "one by one" {#section-2}

<figure><img src="/images/codebuddy-sandbox-authorization/57601e933f9dccaa.webp" alt="Fewer than a dozen clicks; more trust in the boundary"><figcaption>Fewer than a dozen clicks; more trust in the boundary</figcaption></figure>

Look at that wording again and there's an easy-to-gloss-over word in it: "one by one."

The announcement says "introduce a security sandbox, no per-step user approval" — not "approval no longer needed at all." Keeping those two words versus dropping them makes a big difference in real use.

Per-step approval means confirmations chopped up by step. Say you ask the assistant to debug an error: it might read logs, then change a config, and every time it switches actions a window pops up — you click confirm a dozen-plus times and all your attention goes into clicking the mouse.

Take "one by one" away and what you save is those dozen-plus mid-task interruptions. But in engineering use, the risk doesn't vanish out of thin air; it just moves from "click confirm at every step" to "trust the boundary of this sandbox."

There's another detail here directly tied to the upgrade path: existing CodeBuddy users can upgrade directly.

That means veteran users don't have to start from scratch and set up a new tool — one click of "upgrade directly" and their existing workflow switches from CodeBuddy to WorkBuddy Code 5.0. The interaction habit shifts too, from "ask at every step" to "put it in the sandbox and let it run."

For people who use it to modify dozens of files a day, the work in their hands really is lighter. But what I care about more is the flip side: once the confirmation dialogs go away, your sense of what it actually touched at each step — and what it left alone — also gets weaker. Clicking confirm used to be annoying, but at least every dialog reminded you what it was about to do; now the sandbox stands in front of you for you, and once you get used to waving things through, it's easy to only look at the final result and skip the process in between.

## Running on an old project right away — where does it get stuck {#section-3}

<figure><img src="/images/codebuddy-sandbox-authorization/13d51f0643e892fe.webp" alt="A dozen confirmations saved, but once the changes spread out you still have to walk through the diff line by line"><figcaption>A dozen confirmations saved, but once the changes spread out you still have to walk through the diff line by line</figcaption></figure>

Drop the perspective onto a backend developer who's using CodeBuddy and you can see exactly where this change snags.

On his laptop sits an old project still being iterated on, and in the workspace there's half-finished business code that hasn't been committed yet, plus local config files. In the afternoon he sees the "direct upgrade available" prompt, upgrades the tool to WorkBuddy Code 5.0, and hands it a cross-module API adjustment.

Under the new version's logic, once the task enters the security sandbox he no longer has to approve each step — the assistant can keep editing files and running local verification on its own. For the first dozen or so minutes it genuinely feels easy; no constant switching back to the terminal to click Allow.

The thing that makes you uneasy is the step where the task finishes and the results have to come back out.

The sandbox isolates the runtime, but the code ultimately has to land in your real working directory to compile and commit. Once the sandbox environment and your local dependencies don't line up exactly, it can pass inside the sandbox and still throw errors when merged back locally; those dozen-plus saved confirmation clicks often turn into walking through the code diff line by line afterward.

With popups at every step, you were checking things before the action happened; now that the sandbox runs a whole stretch continuously, you become the person inspecting the goods after everything is done. Once changes spread across a dozen files, the effort of hunting bugs line by line afterward isn't necessarily less than the few confirmations you used to click.

How deep the sandbox isolation goes, and how file syncing and permission revocation work, isn't spelled out in the few lines of public information so far. So what we can confirm right now is that removing per-step approval solves the annoyance of "being interrupted mid-way" — it doesn't automatically free you from the job of "checking it yourself at the end."

## If You Really Want to Upgrade Directly, Watch This Step Before You Do {#section-4}

<figure><img src="/images/codebuddy-sandbox-authorization/317ff081ccc68ab9.webp" alt="Run a full round on a test branch first, get a handle on the sandbox boundaries before letting go"><figcaption>Caption: Run a full round on a test branch first, get a handle on the sandbox boundaries before letting go</figcaption></figure>

Since existing users can upgrade directly, I see no reason to avoid 5.0 entirely out of concern for the sandbox boundaries. What matters most for the decision is how you handle the very first thing you do after upgrading.

I would install WorkBuddy Code 5.0 first, but on day one I wouldn't drop it straight into my active main branch to run large changes. Instead, I'd cut a separate test branch, or use a standalone temporary directory, and run one full task through it.

That step is about watching one thing only: wait until I can clearly see which directories and commands the security sandbox actually blocks, and only then decide whether to open it up for day-to-day projects and let it run continuously.

As long as the sandbox isolation rules are clear, and any changes written back locally show their diff at a glance, then "no per-operation user approval required" is a genuine reduction in friction and I'll keep it as my main driver. But if I spend a long time and still can't tell what it actually isolated, or merging back locally always requires reworking the environment, then I'd rather fall back to conservative usage — let it make small-scope edits only, and not hand over an entire workflow all at once.

## Brick Worker's Take {#section-5}

<figure><img src="/images/codebuddy-sandbox-authorization/4263212bc71eefbc.webp" alt="The checkpoint moves from during the run to before and after it"><figcaption>Caption: The checkpoint moves from during the run to before and after it</figcaption></figure>

The security sandbox and per-operation approval are often treated as the same line of defense, but in practice they handle two different things: per-operation approval keeps the judgment call on every action in human hands, while the security sandbox shifts risk control from human clicks to isolation in the runtime environment. For dev teams already used to CodeBuddy, upgrading directly to WorkBuddy Code 5.0 moves the friction point in human-machine collaboration from "confirming frequently during the run" to "setting boundaries before the run and reviewing results after it." That shift is a positive step toward automation, but whether it can smoothly take over day-to-day development comes down to one core question: are the sandbox rules transparent and controllable? The specific thing to watch next is whether, after existing users complete the direct upgrade, the interface clearly shows the exact scope of what the sandbox blocks versus allows.

---

### About the Author {#section-6}

**Brick Worker**
Continually tinkering with AI, databases, hardware reviews, and technical visualization, breaking down industry trends from an engineering perspective.

*   **WeChat Official Account**: 深圳砖工
*   **Bilibili**: [Brick Worker's Bilibili Space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [深圳砖工](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal Site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/codebuddy-sandbox-authorization/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece insightful, feel free to **like, share, and repost**, or leave your thoughts in the comments.
