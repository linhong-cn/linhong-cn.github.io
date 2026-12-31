---
title: 'Reading One News Article Leaks Your Password: 2,000 Sites Target Old iPhones'
linkTitle: 'Reading One News Article Leaks'
date: 2026-12-31
lastmod: 2026-12-31
description: >-
  Reading One News Article Leaks Your Password: 2,000 Sites Target Old iPhones
author: 'Brick Worker'
categories: ['Tinkering']
tags: ['mobile security', 'iOS', 'password leak', 'privacy', 'cybersecurity']
search_keywords: ['Reading One News Article Leaks Your Password: 2,000 Sites Target Old iPhones']
image: '/images/news-app-password-leak-old-iphone-2000-sites/76f953205e9a57fa.webp'
---

![Cover](/images/news-app-password-leak-old-iphone-2000-sites/76f953205e9a57fa.webp)

![Brick Worker dynamic signature](/images/news-app-password-leak-old-iphone-2000-sites/55e3b2d1314932fc.gif)

# Just Reading the News Can Cost You Your Password — 2,000 Websites Are Watching Old iPhones

Many longtime Apple fans cling to outdated systems from years ago to save battery and avoid lag, never realizing that a free patch has been sitting in their Settings for **over nine months** — while hackers ride along ordinary news pages to siphon off passwords and chat histories.

Tracking results disclosed in succession by multiple security firms at the end of this year show that as long as you stay on an unpatched older version of iOS, **without clicking a link or downloading a file**, simply opening a normal news article may already be enough to get infected.

## The patch was released nine months ago — so why hasn't anyone installed it? {#section-1}

![Caption: Nine months after the patch was released, zero reported iOS 15/16 devices had it](/images/news-app-password-leak-old-iphone-2000-sites/efa00a0c2be2d1b9.webp)

In late December, mobile security firm iVerify published an investigation report. In just the last week of December, researchers tracking network traffic to attackers' servers discovered thousands of infected iPhones across more than 90 countries and regions worldwide.

In terms of system versions, the infected devices were running anything from iOS 13.7 to iOS 17.2.1, with the majority stuck on iOS 15. An even more striking detail: among all reported iOS 15 and iOS 16 devices, **not a single one had upgraded to iOS 15.8.7 or iOS 16.7.15**.

Behind those two version numbers lies a very long time gap. Apple fixed the vulnerabilities exploited by the Coruna attack tool back in iOS 17 and iOS 17.2 as early as 2023. Then on March 11 this year, Apple specifically issued iOS 15.8.7 and iOS 16.7.15 for older models that can't upgrade to newer systems — even the iPhone 6s, released in 2015, received an update.

In other words, the solution was delivered to users' hands **over nine months ago**. Apple's engineers closed the case on the very day the patch was released, but plenty of users kept their phones locked on the stock system for convenience, effectively leaving attackers a ready-made shooting range.

## Only visiting sketchy sites? Legitimate major sites are silently spreading malware too {#section-2}

![Caption: Over 2,000 websites worldwide contain malicious code](/images/news-app-password-leak-old-iphone-2000-sites/7c3d9f0a5ce40a35.webp)

Many people think that as long as they don't visit sketchy websites or click links from unknown text messages, their old system will be fine. On December 30, investigation data published by cybersecurity firm ReconX shattered this sense of security outright.

Over **2,000 websites** worldwide have been found to contain malicious code targeting iPhones, or scripts capable of loading such code. More than 500 of them are not fly-by-night sites, but legitimate banks, government agencies, schools, hospitals, corporations, and news media outlets. The list includes Nigeria's Federal Office of Budget, Thailand's National Archives, a middle school in Lille, France, and the well-known American political news site Roll Call.

The reason legitimate institutional websites fell on such a large scale comes down to the outsourced structure of modern web pages. Beyond the main content, a webpage's ad delivery, traffic analytics, and A/B testing features often come from different third-party scripts (plug-in programs embedded in the page but hosted by external service providers).

In November this year, security researchers discovered that attackers exploited a website testing tool called Optimizely to spread malicious code all the way to **178 institutional websites** including CNN, BBC, HSBC, and IKEA. Once a single upstream third-party provider is compromised, hundreds or thousands of legitimate downstream websites simultaneously become malware delivery channels — visitors have no way to defend themselves.

## Top-Tier Spy Weapons on Sale, Ordinary Users Become the Prime Target for Bargain Exploits {#section-3}

![Caption: The Coruna toolkit contains 23 exploits and 5 complete attack chains](/images/news-app-password-leak-old-iphone-2000-sites/20a3f50dce94f58f.webp)

By the traditional reckoning, "zero-click" attacks that can compromise a phone without any user interaction were extremely expensive and were reserved for targeting a small number of high-value individuals. But in the Roll Call website case tracked by ReconX, attackers simply hid malicious code inside a web page's ad script. To the reader, the screen showed nothing but an ordinary news article, while the browser in the background was already quietly communicating with the attacker's server.

To evade security researchers, the attackers hid the server addresses used to receive stolen data inside the logo images of well-known brands such as Nike, Facebook, and Telegram, then uploaded them to public cloud services. Every time they needed to switch backend servers, they only had to swap out an image, and the already-infected phones would automatically find their way to the new server.

The reason these once sky-high-priced attack tools have trickled down into the browsers of ordinary people is a mature **secondhand exploit supply chain**. The Coruna toolkit, disclosed by Google's Threat Intelligence group in March this year, bundles 23 exploits and 5 complete attack chains, covering iOS 13.0 through iOS 17.2.1.

This toolkit was first used in February 2025 by customers of commercial spyware vendors, and a few months later it was used by a suspected Russia-linked cyber-espionage group to attack Ukrainian users. By the end of 2025, it had shown up on a large number of Chinese-language fake financial sites impersonating cryptocurrency exchanges, with a purpose so blunt that nothing but greed for money remained.

The logic is actually quite cold: the moment Apple ships a patch, the commercial value of zero-day exploits (security gaps that vendors themselves have yet to discover or fix) targeting the latest systems plummets. But the marginal cost of copying a piece of software is essentially zero, so reselling outdated tools to cybercrime crews to harvest large numbers of ordinary users who haven't updated their systems in years **becomes an extremely cost-effective deal**.

Half a month after publishing Coruna, Google disclosed the DarkSword toolkit, which can break iOS 18.4 through 18.7 by exploiting 6 different vulnerabilities. By the end of this year, when iVerify was tracking global attack traffic, tools derived from DarkSword had already appeared in the wild.

## If You Actually Get Hit, What Do You Lose, and How Many More Years Can an Old Phone Hold Out? {#section-4}

![Caption: iPhones typically receive 5 to 7 years of major version updates](/images/news-app-password-leak-old-iphone-2000-sites/af531c3db6065104.webp)

In this wave of attacks, iVerify specifically called out a piece of malware called P7. It targets the most valuable data on a phone, capable of stealing saved passwords, cryptocurrency wallet data, and even **WeChat chat records**.

As for how it persists, P7 parasitizes the system process responsible for rendering the iPhone home screen, and only dies when the phone reboots. A single restart can interrupt its current persistence, but as long as the system vulnerability hasn't been patched, opening a poisoned web page next time can still get you infected all over again.

This has made a phone's "security shelf life" a more pressing metric than battery capacity. Looking at the historical record, an iPhone typically receives five, six, or even seven years of major system updates, and after it leaves the main line there's still a chance of receiving security patches.

For example, the iPhone 11, released in September 2019, is running iOS 27, and the 2018 iPhone XS, XS Max, and XR all received security updates on December 21 this year. However, cases like the iPhone 6s still getting fixes ten and a half years after release are exceptions—Apple has never promised a full decade of maintenance for every model.

In recent years, quite a few Android manufacturers have also started writing security maintenance periods into their product descriptions, but there's a common blind spot when buying a phone: **the maintenance period is usually counted from the product's initial launch**. A device promised 5 years of security updates, if you pick up a brand-new sealed unit at a discount two years after launch, actually leaves the owner only 3 years of real security shelf life.

Back to the most practical steps right now—the cost of protection isn't high. Open "General - Software Update" in your iPhone's Settings, install any released official security patches and turn on automatic updates, and you can plug the holes left by this batch of already-patched public vulnerabilities. As for iOS 27.4, which has already entered the testing phase, ordinary users have no need to try it out for the sake of security.

Over the New Year's holiday, when you go home, it's also worth taking a moment to check the old phones in the hands of your elders. Those hand-me-down devices you gave your parents for watching videos and chatting on WeChat often haven't had a system update in years. The hardware performance may still be good enough, but the bank cards and chat records linked to them don't depreciate along with it.

## Brick Worker's Take {#section-5}

![Caption: Old systems save power — really they save black-market devs their R&D costs; end of updates means the replacement countdown begins](/images/news-app-password-leak-old-iphone-2000-sites/fe5e4f3cf653d7ba.webp)

That bit of power an old system saves is really saving black-market developers their R&D costs. Outdated tooling flows into the secondhand black market, where **replication costs almost nothing**, and it goes after users who haven't updated in ages. Users shut free patches out of their settings to save the five minutes of a reboot, and end up **leaving the door lock for the hackers**.

Turning on automatic updates **only works for vulnerabilities that have already been disclosed and patched**; it can't cover unknown zero-days. When buying a discounted older flagship, first subtract the years it's already been on the market. Day to day, install only official stable security updates — don't use beta builds to experiment. Once a model has fully stopped receiving updates and there are no more patches to apply, no matter how smooth the old phone still runs, it's time to **start the replacement countdown**.

> Source: [iFanr](https://www.ifanr.com/1705642)

> This article is based on publicly available materials, compiled with AI assistance, reviewed and edited by the author. It is for reference only and does not constitute investment or decision-making advice.

---

### About the Author {#section-6}

**Brick Worker**
A tech tinkerer based in Shenzhen. Usually writes code and builds small tools, and takes the opportunity to work out the numbers that the hype around a news story leaves unspoken.

*   **WeChat Official Account**: Brick Worker
*   **Bilibili**: [Brick Worker's Bilibili space](https://space.bilibili.com/1064646720)
*   **Zhihu**: [Brick Worker](https://www.zhihu.com/people/szbrickworker)
*   **GitHub**: [linhong-cn](https://github.com/linhong-cn)
*   **Personal site**: [linhong-cn.github.io](https://linhong-cn.github.io)

<img src="/images/news-app-password-leak-old-iphone-2000-sites/c1d8225cfc443550.png" alt="Author QR code" width="200" />

> If you found this useful, feel free to **like, mark as "reading," and share**, or leave your thoughts in the comments.
