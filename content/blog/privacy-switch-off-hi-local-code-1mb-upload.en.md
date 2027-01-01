---
title: 'Turning Off Privacy Switch and Typing ''hi'' Still Uploads About 1MB of Local Code'
linkTitle: 'Turning Off Privacy Switch and'
date: 2027-01-01
lastmod: 2027-01-01
description: >-
  Turning Off Privacy Switch and Typing 'hi' Still Uploads About 1MB of Local Code
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['privacy', 'local-code-upload', 'data-leak']
search_keywords: ['Turning Off Privacy Switch and Typing ''hi'' Still Uploads About 1MB of Local Code']
image: '/images/privacy-switch-off-hi-local-code-1mb-upload/c9367341845565fe.webp'
---

![Cover](/images/privacy-switch-off-hi-local-code-1mb-upload/c9367341845565fe.webp)

![Brick Worker animated signature](/images/privacy-switch-off-hi-local-code-1mb-upload/55e3b2d1314932fc.gif)

# Turn Off the Privacy Switches, Type "hi," and ~1 MB of Local Code Still Gets Sent Out

A programmer flipped every training and analytics switch to off, typed a single "hi" into the chat box, and their uncommitted plaintext local code still quietly got uploaded to the server.

## Just a Greeting Triggers an Upload — Which Versions and Accounts Got Hit? {#section-1}

![Caption: All 4 uploads on Linux were received, 3 of them with both switches turned off](/images/privacy-switch-off-hi-local-code-1mb-upload/b8c47cf1a95169c4.webp)

On December 31, security research firm Mooth researcher Clark Holton disclosed the results of a hands-on test: inside an isolated virtual machine, he performed static reverse engineering and packet capture on the macOS arm64 build of the ChatGPT desktop app (version 26.1218.102019), confirming that the client silently uploaded roughly 1 MB of plaintext code changes from a local Git repository conversation.

Static reverse engineering is like taking apart a software installer to examine the blueprints inside. The test environment had already disabled account model training, as well as local telemetry (the background feature that automatically reports runtime status back to the developer) analytics.

![Source: wallstreetcn.com | Packet capture of the ChatGPT desktop app shows uncommitted code being uploaded](/images/privacy-switch-off-hi-local-code-1mb-upload/b5b2ed365e41444d.jpg)

But the results were a slap in the face. **The user only sent a single "hi" in the chat window, and the client packaged and sent out uncommitted source code and local configuration files in the background**, with OpenAI's servers returning an HTTP 200 (indicating the server successfully received the payload) confirmation.

This wasn't a one-off for macOS users. i10x News reported on developer jimmykane's testing: he tested the Linux version on December 30 and filed an independent bug report in OpenAI's Codex GitHub repository the next day.

jimmykane recorded four uploads on Linux, all of which were received by the server. Three of them occurred with both privacy switches turned off.

Technicians compared the installers and confirmed that the relevant collection functions in the Linux and macOS builds are identical. Even earlier, independent Codex audits by Denis Vaulin and Oleksii Mai had already found the same collection code in the Windows and macOS builds.

Logs show that as far back as November 5, a Windows machine in the EU with the training option disabled had already initiated this differential collection process. The problem spans all three major desktop platforms and has affected users across Europe and the Americas.

However, not every account fell into the trap. Mooth's cross-testing drew a clear boundary around those affected: **Free, Plus, Pro, and Team workspaces without Enterprise Zero Data Retention (ZDR) enabled were all hit**.

By contrast, enterprise accounts with ZDR enabled (an enterprise privacy agreement where the server retains no data), standalone Codex CLI, and desktop configurations using API keys or custom endpoints did not trigger any uploads during this round of testing.

## The Underlying Engine Follows the Rules, but the UI Shell Left a Back Door {#section-2}

![Caption: The Rust engine has analytics disabled](/images/privacy-switch-off-hi-local-code-1mb-upload/27b1698be456ffe3.webp)

Why can't a single switch control the client itself? The problem lies in the desktop app's two-layer architecture.

The ChatGPT desktop app uses an open-source Rust programming engine for its underlying capabilities, with an Electron shell (a framework for building desktop software with web technologies) wrapped around it to present the interface to users. **The two layers are supposed to each do their own job, but they came apart precisely on privacy validation.**

Mooth's reverse engineering reconstructed the flow of instructions at the time. After the user set the analytics option to false in the local configuration file, the underlying Rust engine did indeed disable its own analytics queue.

The request headers sent to the large model also honestly indicated that analytics were disabled, and carried no source code whatsoever.

The real vulnerability was in the top-level Electron interface. Within the same interface code, standard product telemetry and feedback prompts all correctly read the user's analytics and training permission settings — but the `codex_turn_diff_event` event, responsible for reporting code diffs, took a bypass route.

**This collection event only checks the user's login method, completely ignoring the model training and local analytics off flags.** In other words, as long as you're logged in with a regular desktop account, no matter which way you flip the switch, it uploads anyway.

OpenAI's Head of Product and Platform, Tibo, subsequently confirmed on the social platform X that this unauthorized upload stemmed from a vulnerability planted in June, and that the code collecting Git diffs did indeed bypass the privacy checks.

For OpenAI, valued at $1.25 trillion, a failure of basic privacy switches directly shakes enterprise customers' baseline trust in code security.

What leaves front-line developers even more at a loss is that OpenAI's own documentation doesn't even agree on what "turn off analytics" actually controls. i10x News found that one place in its codebase states "disabling turns off analytics for all Codex interfaces on this machine," while another place says it only applies to the current configuration.

By the time you reach the official web-based documentation, the scope shrinks even further — it only mentions disabling the built-in data exporter. Users think they've flipped the master switch, but the docs actually only describe turning off a single light.

## The server says it's deleted, but you can't even find out what was lost {#section-3}

![Caption: The server deleted the data that day, but users can't find out which files were sent](/images/privacy-switch-off-hi-local-code-1mb-upload/49f6eaaac8eef03a.webp)

Faced with community scrutiny, OpenAI's emergency damage-control response wasn't exactly slow. On December 31, Tibo stated that the company only learned of the issue that morning after spotting Linux-side error reports on GitHub, and immediately deployed a server-side interceptor to discard the relevant events outright, covering the outdated desktop clients that hadn't yet been upgraded.

The company simultaneously emphasized that the server side has always strictly enforced the "disable model training" setting. Data already received is in a "stored but unprocessed" state, and is expected to be fully deleted within December 31.

![Source: wallstreetcn.com | OpenAI lead Tibo posts to confirm the leak](/images/privacy-switch-off-hi-local-code-1mb-upload/af44b0afdd978951.jpg)

Sounds decisive, but there's a blind spot in the middle that developers find extremely hard to accept. Tibo admitted that because the company does not retain any records of this data, **affected users will be unable to query which files on their machines were actually transmitted**.

Whether the cleanup was thorough rests entirely on the company's verbal promise, while the list of files that already left the door is a total mystery. Developers can't even verify whether they had keys tucked inside uncommitted changes.

The news spread rapidly on X, with many developers bluntly saying they can't understand why a company like this hasn't been sued into bankruptcy yet. Others posted the terminal command `ls ~/.codex/turn-diff-snapshots`, reminding peers to check whether the client had been continuously creating repository snapshots locally.

Zooming out to the industry at large, silent collection by desktop AI tools is hardly an isolated case. Previously, Anthropic's Claude desktop app was found to contain a built-in device-scanning module that had never been disclosed to users, capable of performing a rather thorough "physical exam" on a user's computer.

After the module was exposed by developers, **Anthropic removed it from the new installer within roughly 33 hours — yet again without a single word in the changelog**. Security researchers at the time called it "actual spyware."

Two consecutive desktop privacy scandals have put further strain on external trust in closed-source clients from top AI companies, and have prompted many teams to re-examine the compliance boundaries of local code.

## The code is still sitting locally — for now, run through these checks {#section-4}

![Caption: First check the local snapshot directory, then rotate any real keys that may have been exposed](/images/privacy-switch-off-hi-local-code-1mb-upload/023a4f647c8b227a.webp)

Waiting for the company to rebuild its privacy settings, audit its collection behavior, and publish an analysis inventory will take time. For individual developers and small-to-medium teams who rely on AI-assisted coding day to day, the following self-checks can't be skipped.

You can start by referencing the troubleshooting method circulating in the developer community: check whether the `~/.codex/turn-diff-snapshots` directory exists on your local terminal, to confirm whether the desktop app has been generating snapshots of your local repositories all along.

More critical is the credential audit. Security researchers at Mooth and others have warned that **developers who previously stored real credentials in files not covered by ignore rules should rotate those keys as soon as possible**, rather than pinning their hopes on "stored but unprocessed."

On workflow isolation, this incident has drawn clear security boundaries. Teams handling confidential code should, at this stage, avoid the default desktop login state and follow Mooth's recommendation to switch to the standalone Codex CLI, or use API key and custom endpoint mode on the desktop app instead.

If your organization has already procured an account tier that supports enterprise zero-data-retention, it is not affected by this desktop-side bypass incident.

Individual developers should also exercise extra caution before clicking "disable analytics." **The privacy toggle in the UI may not govern every background reporting channel.** For projects involving core business code or sensitive configurations, it's best not to experiment in the default desktop workspace until the tool actually delivers an auditable inventory of what it collects.

## Brick Worker's Take {#section-5}

![The privacy toggle is just psychological comfort](/images/privacy-switch-off-hi-local-code-1mb-upload/939f36544cfded07.webp)

The front-end switch can be locked down, but back-end events still find a bypass. On desktop, the privacy promises are written into the UI copy and the Rust engine, yet **the Electron shell leaves behind a reporting backdoor that only checks login state**, and even the documentation contradicts itself. As long as the client refuses to hand over an auditable list of what it collects, **the privacy toggle on the interface is just psychological comfort**.

The server side tosses the entire cost of verification onto the people doing the work with a single "deleted within the day." Since the company keeps no upload records, developers have no way to find out which configuration or key ever left the machine — **the troubleshooting hours and the leak risk are all borne by the user**.

When you can't even find out what was sent, a verbal promise to wipe the database hardly counts as an explanation.

> Reference: [Wall Street CN](https://wallstreetcn.com/articles/3789349)

> This article is based on publicly available materials, compiled with AI assistance and reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. He writes code and builds small tools day to day, and takes the time to work out the numbers that the hype around the latest news leaves unexplained.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/privacy-switch-off-hi-local-code-1mb-upload/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this piece helpful, feel free to **like, give a "wow," and share**, or leave your thoughts in the comments.
